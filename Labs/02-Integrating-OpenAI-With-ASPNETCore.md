# Lab 02 – Integrating OpenAI with ASP.NET Core

## 1. Context

A console application is useful for a first call. A warehouse portal needs an HTTP API. ASP.NET Core can host `IChatClient` and expose `POST /api/chat`.

Groq is OpenAI-compatible, so the same controller can call Groq or OpenAI. When neither hosted key is set, the API falls back to Ollama `llama3.2:1b` so the lab can still run on a laptop. The API reads the key from configuration or the environment and never stores it in source code. Startup prints the selected provider.

This lab accepts a prompt and returns a model reply about Northwind Retail orders `ORD-1001` and Contoso Cafe order `ORD-1002`.

## 2. Goal

Create a .NET 10 Web API named `HostedChatApi`.

When the API is running:

- Startup prints `Provider: Groq`, `Provider: OpenAI`, or `Provider: Ollama`
- `POST /api/chat` with a prompt returns HTTP 200 and a non-empty `reply`
- The JSON includes the provider name
- An empty prompt returns HTTP 400

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
$env:GROQ_API_KEY = "<your-groq-key>"
$env:OPENAI_API_KEY = "<your-openai-key>"
```

If the Ollama container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

Never commit a key. Leave hosted keys unset to use the local Ollama path. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module06\Lab02
cd C:\LearnPath\Module06\Lab02
dotnet new webapi -n HostedChatApi -f net10.0 --use-controllers
cd HostedChatApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\HostedChatApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the request and response models

Create `Models\ChatRequest.cs`:

```csharp
namespace HostedChatApi.Models;

public sealed record ChatRequest(string Prompt);
```

Create `Models\ChatReply.cs`:

```csharp
namespace HostedChatApi.Models;

public sealed record ChatReply(string Provider, string Reply);
```

### Step 3 – Register IChatClient

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

string? groqKey = builder.Configuration["GROQ_API_KEY"] ?? Environment.GetEnvironmentVariable("GROQ_API_KEY");
string? openAiKey = builder.Configuration["OPENAI_API_KEY"] ?? Environment.GetEnvironmentVariable("OPENAI_API_KEY");

string provider;
IChatClient chatClient;
if (!string.IsNullOrWhiteSpace(groqKey))
{
    ChatClient groq = new(
        model: "openai/gpt-oss-20b",
        credential: new ApiKeyCredential(groqKey),
        options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
    provider = "Groq";
    chatClient = groq.AsIChatClient();
}
else if (!string.IsNullOrWhiteSpace(openAiKey))
{
    provider = "OpenAI";
    chatClient = new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
}
else
{
    ChatClient ollama = new(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") });
    provider = "Ollama";
    chatClient = ollama.AsIChatClient();
}

builder.Services.AddSingleton(chatClient);
builder.Services.AddSingleton(new ProviderName(provider));
Console.WriteLine($"Provider: {provider}");

var app = builder.Build();
app.MapControllers();
app.Run();

public sealed record ProviderName(string Value);
```

The API prefers Groq, then OpenAI, then Ollama. HTTP is enough for this lab. Do not add HTTPS redirection.

### Step 4 – Create ChatController

Create `Controllers\ChatController.cs`:

```csharp
using HostedChatApi.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace HostedChatApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ChatController(IChatClient chatClient, ProviderName provider) : ControllerBase
{
    [HttpPost]
    public async Task<ActionResult<ChatReply>> Post(ChatRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Prompt))
        {
            return BadRequest(new { message = "Prompt is required." });
        }

        ChatResponse response = await chatClient.GetResponseAsync(request.Prompt, cancellationToken: cancellationToken);
        return Ok(new ChatReply(provider.Value, response.Text ?? string.Empty));
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

Start the API:

```powershell
dotnet run --urls http://localhost:5301
```

Confirm the console prints the selected provider. In a second terminal, save the request bodies and call the API:

```powershell
Set-Content -Path chat-ord1001.json -Value '{"prompt":"Summarize order ORD-1001 for Northwind Retail. The total is 32.08. SKU-TEA is 12.50 and SKU-MUG is 7.08. Reply in one sentence."}'
Set-Content -Path chat-ord1002.json -Value '{"prompt":"Summarize order ORD-1002 for Contoso Cafe. Reply in one sentence."}'
Set-Content -Path chat-empty.json -Value '{"prompt":"   "}'

curl.exe -i -X POST http://localhost:5301/api/chat -H "Content-Type: application/json" --data-binary "@chat-ord1001.json"
curl.exe -i -X POST http://localhost:5301/api/chat -H "Content-Type: application/json" --data-binary "@chat-ord1002.json"
curl.exe -i -X POST http://localhost:5301/api/chat -H "Content-Type: application/json" --data-binary "@chat-empty.json"
```

## 6. Expected Output

The API console prints the selected provider, for example:

```text
Provider: Groq
```

The reply text varies. The first two responses must look similar to:

```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"provider":"Groq","reply":"Order ORD-1001 for Northwind Retail totals 32.08."}
```

```text
HTTP/1.1 200 OK

{"provider":"Groq","reply":"Order ORD-1002 is a Contoso Cafe restock."}
```

The empty prompt must return:

```text
HTTP/1.1 400 Bad Request

{"message":"Prompt is required."}
```

If hosted keys are unset, the provider is `Ollama`.

## 7. Verification

1. Confirm startup prints `Provider: Groq`, `Provider: OpenAI`, or `Provider: Ollama`.
2. Confirm `POST /api/chat` for `ORD-1001` returns 200 and a non-empty reply.
3. Confirm `POST /api/chat` for `ORD-1002` returns 200 and a non-empty reply.
4. Send an empty prompt and confirm HTTP 400.
5. Confirm the key is not stored in source files.
6. Clear hosted keys, restart the API, and confirm the provider is `Ollama`.
