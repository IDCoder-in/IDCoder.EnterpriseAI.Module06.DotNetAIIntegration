# Lab 02 – Integrating OpenAI and Groq with ASP.NET Core

## 1. Context

A console application is useful for a first call. A warehouse portal needs an HTTP API. ASP.NET Core can host `IChatClient` and expose `POST /api/chat`.

Groq is OpenAI-compatible, so the same controller can call Groq or OpenAI. The API reads the key from configuration or the environment and never stores it in source code.

This lab accepts a prompt and returns a model reply about Northwind Retail orders.

## 2. Goal

Create a .NET 10 Web API named `HostedChatApi`.

When the API is running and `GROQ_API_KEY` or `OPENAI_API_KEY` is set:

- `POST /api/chat` with a prompt returns HTTP 200 and a non-empty `reply`
- The JSON includes the provider name `Groq` or `OpenAI`

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key or an OpenAI API key
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
$env:OPENAI_API_KEY = "<your-openai-key>"
```

Never commit a key. This lab is self-contained.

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

if (!string.IsNullOrWhiteSpace(groqKey))
{
    ChatClient groq = new(
        model: "openai/gpt-oss-20b",
        credential: new ApiKeyCredential(groqKey),
        options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
    builder.Services.AddSingleton(groq.AsIChatClient());
    builder.Services.AddSingleton(new ProviderName("Groq"));
}
else if (!string.IsNullOrWhiteSpace(openAiKey))
{
    builder.Services.AddSingleton(new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient());
    builder.Services.AddSingleton(new ProviderName("OpenAI"));
}
else
{
    throw new InvalidOperationException("GROQ_API_KEY or OPENAI_API_KEY is required.");
}

var app = builder.Build();
app.MapControllers();
app.Run();

public sealed record ProviderName(string Value);
```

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

In a second terminal, create `chat.json`:

```json
{
  "prompt": "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence."
}
```

Then call the API:

```powershell
curl.exe -i -X POST http://localhost:5301/api/chat -H "Content-Type: application/json" --data-binary "@chat.json"
```

## 6. Expected Output

The reply text varies. The response must look similar to:

```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"provider":"Groq","reply":"Order ORD-1001 for Northwind Retail totals 32.08."}
```

## 7. Verification

1. Confirm `POST /api/chat` returns 200 and a non-empty reply.
2. Confirm the provider is `Groq` or `OpenAI`.
3. Send an empty prompt and confirm HTTP 400.
4. Confirm the key is not stored in source files.
