# Lab 09 – Implementing Streaming AI Responses

## 1. Context

A full chat reply can take several seconds. **Streaming** sends tokens as they are generated so a user sees the first words quickly.

`IChatClient.GetStreamingResponseAsync` returns `ChatResponseUpdate` values. ASP.NET Core can write those updates as `text/plain` while the model is still generating.

This lab streams a packing note for `ORD-1001`.

## 2. Goal

Create a .NET 10 Web API named `StreamingChatApi`.

When the API is running, `POST /api/chat/stream` must return HTTP 200 and a non-empty streamed body.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module06\Lab09
cd C:\LearnPath\Module06\Lab09
dotnet new webapi -n StreamingChatApi -f net10.0 --use-controllers
cd StreamingChatApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\StreamingChatApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Register IChatClient

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
app.MapControllers();
app.Run();

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

### Step 3 – Create the request model and controller

Create `Models\ChatRequest.cs`:

```csharp
namespace StreamingChatApi.Models;

public sealed record ChatRequest(string Prompt);
```

Create `Controllers\ChatController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using StreamingChatApi.Models;

namespace StreamingChatApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ChatController(IChatClient chatClient) : ControllerBase
{
    [HttpPost("stream")]
    public async Task Stream(ChatRequest request, CancellationToken cancellationToken)
    {
        Response.ContentType = "text/plain; charset=utf-8";
        await foreach (ChatResponseUpdate update in chatClient.GetStreamingResponseAsync(
            request.Prompt,
            cancellationToken: cancellationToken))
        {
            if (!string.IsNullOrEmpty(update.Text))
            {
                await Response.WriteAsync(update.Text, cancellationToken);
                await Response.Body.FlushAsync(cancellationToken);
            }
        }
    }
}
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5308
```

Create `chat.json`:

```json
{
  "prompt": "Write two short sentences about packing order ORD-1001 for Northwind Retail. The total is 32.08."
}
```

```powershell
curl.exe -N -X POST http://localhost:5308/api/chat/stream -H "Content-Type: application/json" --data-binary "@chat.json"
```

## 6. Expected Output

The streamed text varies. The body must be non-empty and should mention the order or packing.

## 7. Verification

1. Confirm the streamed body is not empty.
2. Confirm the response content type is `text/plain`.
3. Confirm `GetStreamingResponseAsync` is used.
4. Send the same prompt twice and confirm both streams complete.
