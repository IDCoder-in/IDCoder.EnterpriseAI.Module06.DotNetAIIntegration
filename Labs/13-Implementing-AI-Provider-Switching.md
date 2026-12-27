# Lab 13 – Implementing AI Provider Switching

## 1. Context

Northwind Retail may send warehouse questions to Ollama and customer questions to Groq or OpenAI. **Provider switching** chooses the implementation at runtime from configuration or a request value.

This lab reads `AI_PROVIDER` and also accepts `?provider=` on the request. Supported values are `Groq`, `OpenAI`, and `Ollama`. The documented run uses the default provider, then explicit Ollama, then an unknown provider, then an empty prompt.

## 2. Goal

Create a .NET 10 Web API named `ProviderSwitchApi`.

When the API is running:

- `GET /api/chat/provider` returns the active provider
- `POST /api/chat` returns a non-empty reply from that provider
- `POST /api/chat?provider=Ollama` uses the local model when Ollama is running
- An unknown provider returns an error
- An empty prompt returns HTTP 400

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key or an OpenAI API key for hosted providers
- Ollama with `llama3.2:1b` for the local provider
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
$env:GROQ_API_KEY = "<your-groq-key>"
$env:AI_PROVIDER = "Groq"
```

If the Ollama container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

If `GROQ_API_KEY` is unset, leave `AI_PROVIDER` unset so the default can fall through to OpenAI or Ollama. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module06\Lab13
cd C:\LearnPath\Module06\Lab13
dotnet new webapi -n ProviderSwitchApi -f net10.0 --use-controllers
cd ProviderSwitchApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\ProviderSwitchApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the provider factory

Create `Services\ChatClientFactory.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

namespace ProviderSwitchApi.Services;

public sealed class ChatClientFactory
{
    public (string Provider, IChatClient Client) Create(string? requestedProvider)
    {
        string provider = string.IsNullOrWhiteSpace(requestedProvider)
            ? Environment.GetEnvironmentVariable("AI_PROVIDER") ?? DefaultProvider()
            : requestedProvider;

        return provider.Trim().ToLowerInvariant() switch
        {
            "groq" => ("Groq", CreateGroq()),
            "openai" => ("OpenAI", CreateOpenAi()),
            "ollama" => ("Ollama", CreateOllama()),
            _ => throw new InvalidOperationException($"Unknown provider '{provider}'. Use Groq, OpenAI, or Ollama.")
        };
    }

    private static string DefaultProvider()
    {
        if (!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("GROQ_API_KEY")))
        {
            return "Groq";
        }

        if (!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("OPENAI_API_KEY")))
        {
            return "OpenAI";
        }

        return "Ollama";
    }

    private static IChatClient CreateGroq()
    {
        string key = Environment.GetEnvironmentVariable("GROQ_API_KEY")
            ?? throw new InvalidOperationException("GROQ_API_KEY is required.");
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(key),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    private static IChatClient CreateOpenAi()
    {
        string key = Environment.GetEnvironmentVariable("OPENAI_API_KEY")
            ?? throw new InvalidOperationException("OPENAI_API_KEY is required.");
        return new ChatClient("gpt-4.1-mini", key).AsIChatClient();
    }

    private static IChatClient CreateOllama() =>
        new ChatClient(
            model: "llama3.2:1b",
            credential: new ApiKeyCredential("ollama"),
            options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
            .AsIChatClient();
}
```

### Step 3 – Register the factory

Replace `Program.cs`:

```csharp
using ProviderSwitchApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<ChatClientFactory>();

var app = builder.Build();
app.MapControllers();
app.Run();
```

HTTP is enough for this lab. Do not add HTTPS redirection.

### Step 4 – Create the controller

Create `Models\ChatRequest.cs`:

```csharp
namespace ProviderSwitchApi.Models;

public sealed record ChatRequest(string Prompt);
```

Create `Controllers\ChatController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using ProviderSwitchApi.Models;
using ProviderSwitchApi.Services;

namespace ProviderSwitchApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ChatController(ChatClientFactory factory) : ControllerBase
{
    [HttpGet("provider")]
    public IActionResult GetProvider([FromQuery] string? provider)
    {
        try
        {
            (string selected, _) = factory.Create(provider);
            return Ok(new { provider = selected });
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(new { message = ex.Message });
        }
    }

    [HttpPost]
    public async Task<IActionResult> Post([FromQuery] string? provider, ChatRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Prompt))
        {
            return BadRequest(new { message = "Prompt is required." });
        }

        try
        {
            (string selected, IChatClient client) = factory.Create(provider);
            ChatResponse response = await client.GetResponseAsync(request.Prompt, cancellationToken: cancellationToken);
            return Ok(new { provider = selected, reply = response.Text });
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(new { message = ex.Message });
        }
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5312
```

In a second terminal:

```powershell
Set-Content -Path chat-ord1001.json -Value '{"prompt":"Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence."}'
Set-Content -Path chat-ord1002.json -Value '{"prompt":"Summarize order ORD-1002 for Contoso Cafe. Reply in one sentence."}'
Set-Content -Path chat-empty.json -Value '{"prompt":""}'

curl.exe -s http://localhost:5312/api/chat/provider
curl.exe -s -X POST http://localhost:5312/api/chat -H "Content-Type: application/json" --data-binary "@chat-ord1001.json"
curl.exe -s -X POST "http://localhost:5312/api/chat?provider=Ollama" -H "Content-Type: application/json" --data-binary "@chat-ord1002.json"
curl.exe -i -X POST "http://localhost:5312/api/chat?provider=Claude" -H "Content-Type: application/json" --data-binary "@chat-ord1001.json"
curl.exe -i -X POST http://localhost:5312/api/chat -H "Content-Type: application/json" --data-binary "@chat-empty.json"
```

## 6. Expected Output

The first GET returns the default provider, such as:

```json
{"provider":"Groq"}
```

The default POST returns that provider name and a non-empty reply about `ORD-1001`.

The Ollama POST returns:

```json
{"provider":"Ollama","reply":"Order ORD-1002 is a Contoso Cafe restock."}
```

The unknown provider must return HTTP 400 with a message that names `Claude`.

The empty prompt must return:

```text
HTTP/1.1 400 Bad Request

{"message":"Prompt is required."}
```

## 7. Verification

1. Confirm the default provider matches `AI_PROVIDER` or the available key.
2. Confirm the default POST returns a non-empty reply.
3. Confirm `?provider=Ollama` returns provider `Ollama` and a non-empty reply.
4. Confirm an unknown provider returns an error.
5. Confirm the empty prompt returns HTTP 400.
6. Confirm hosted keys are not stored in source files.
