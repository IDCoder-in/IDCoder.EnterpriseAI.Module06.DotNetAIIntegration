# Lab 04 – Integrating Local LLMs Using Ollama

## 1. Context

Warehouse notes can stay on the local network. Ollama exposes an OpenAI-compatible endpoint at `http://localhost:11434/v1`, so ASP.NET Core can call a local model with the same `ChatClient` and `IChatClient` used for Groq.

This lab hosts the local `llama3.2:1b` model behind `POST /api/chat`. No hosted API key is required.

## 2. Goal

Create a .NET 10 Web API named `OllamaChatApi`.

When Ollama is running and the API is started, `POST /api/chat` must return HTTP 200, provider `Ollama`, and a non-empty reply.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- Ollama with `llama3.2:1b` at `localhost:11434`
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

If the container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module06\Lab04
cd C:\LearnPath\Module06\Lab04
dotnet new webapi -n OllamaChatApi -f net10.0 --use-controllers
cd OllamaChatApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OllamaChatApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the models

Create `Models\ChatRequest.cs`:

```csharp
namespace OllamaChatApi.Models;

public sealed record ChatRequest(string Prompt);
```

Create `Models\ChatReply.cs`:

```csharp
namespace OllamaChatApi.Models;

public sealed record ChatReply(string Provider, string Reply);
```

### Step 3 – Register the local chat client

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

ChatClient ollama = new(
    model: "llama3.2:1b",
    credential: new ApiKeyCredential("ollama"),
    options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") });
builder.Services.AddSingleton(ollama.AsIChatClient());

var app = builder.Build();
app.MapControllers();
app.Run();
```

Ollama accepts any non-empty key on the local OpenAI-compatible endpoint. The value `ollama` is a placeholder, not a secret.

### Step 4 – Create ChatController

Create `Controllers\ChatController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using OllamaChatApi.Models;

namespace OllamaChatApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ChatController(IChatClient chatClient) : ControllerBase
{
    [HttpPost]
    public async Task<ActionResult<ChatReply>> Post(ChatRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Prompt))
        {
            return BadRequest(new { message = "Prompt is required." });
        }

        ChatResponse response = await chatClient.GetResponseAsync(request.Prompt, cancellationToken: cancellationToken);
        return Ok(new ChatReply("Ollama", response.Text ?? string.Empty));
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5303
```

Create `chat.json`:

```json
{
  "prompt": "Reply with one sentence about order ORD-1001. The total is 32.08."
}
```

```powershell
curl.exe -i -X POST http://localhost:5303/api/chat -H "Content-Type: application/json" --data-binary "@chat.json"
```

## 6. Expected Output

The reply text varies. The response must look similar to:

```text
HTTP/1.1 200 OK

{"provider":"Ollama","reply":"ORD-1001 is a Northwind Retail order totaling 32.08."}
```

## 7. Verification

1. Confirm `POST /api/chat` returns 200 and a non-empty reply.
2. Confirm the provider is `Ollama`.
3. Stop Ollama and call the endpoint again. The request must fail.
4. Start Ollama again.
