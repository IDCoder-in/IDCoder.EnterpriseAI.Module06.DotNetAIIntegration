# Lab 09 – Implementing Streaming AI Responses

## 1. Context

A full chat reply can take several seconds. **Streaming** sends tokens as they are generated so a user sees the first words quickly.

`IChatClient.GetStreamingResponseAsync` returns `ChatResponseUpdate` values. ASP.NET Core can write those updates as `text/plain` while the model is still generating.

This lab streams packing notes for `ORD-1001` and `ORD-1002`, then rejects an empty prompt with HTTP 400.

## 2. Goal

Create a .NET 10 Web API named `StreamingChatApi`.

When the API is running:

- `POST /api/chat/stream` for `ORD-1001` returns HTTP 200 and a non-empty streamed body
- `POST /api/chat/stream` for `ORD-1002` returns HTTP 200 and a non-empty streamed body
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
```

If the Ollama container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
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
        Console.WriteLine("Provider: Groq");
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        Console.WriteLine("Provider: OpenAI");
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    Console.WriteLine("Provider: Ollama");
    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

HTTP is enough for this lab. Do not add HTTPS redirection.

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
        if (string.IsNullOrWhiteSpace(request.Prompt))
        {
            Response.StatusCode = StatusCodes.Status400BadRequest;
            Response.ContentType = "application/json; charset=utf-8";
            await Response.WriteAsync("""{"message":"Prompt is required."}""", cancellationToken);
            return;
        }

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

In a second terminal:

```powershell
Set-Content -Path stream-ord1001.json -Value '{"prompt":"Write two short sentences about packing order ORD-1001 for Northwind Retail. The total is 32.08. SKU-TEA is 12.50 and SKU-MUG is 7.08."}'
Set-Content -Path stream-ord1002.json -Value '{"prompt":"Write two short sentences about packing order ORD-1002 for Contoso Cafe."}'
Set-Content -Path stream-empty.json -Value '{"prompt":"   "}'

curl.exe -N -i -X POST http://localhost:5308/api/chat/stream -H "Content-Type: application/json" --data-binary "@stream-ord1001.json"
curl.exe -N -i -X POST http://localhost:5308/api/chat/stream -H "Content-Type: application/json" --data-binary "@stream-ord1002.json"
curl.exe -i -X POST http://localhost:5308/api/chat/stream -H "Content-Type: application/json" --data-binary "@stream-empty.json"
```

## 6. Expected Output

The streamed text varies. Both successful bodies must be non-empty and should mention the order or packing. The content type for a successful stream is `text/plain`.

The empty prompt must return:

```text
HTTP/1.1 400 Bad Request

{"message":"Prompt is required."}
```

## 7. Verification

1. Confirm the `ORD-1001` streamed body is not empty.
2. Confirm the `ORD-1002` streamed body is not empty.
3. Confirm the successful response content type is `text/plain`.
4. Confirm `GetStreamingResponseAsync` is used.
5. Confirm the empty prompt returns HTTP 400.
