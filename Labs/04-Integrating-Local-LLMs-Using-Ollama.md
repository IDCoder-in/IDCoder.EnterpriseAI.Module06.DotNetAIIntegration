# Lab 04 – Integrating Local LLMs Using Ollama

## 1. Context

Warehouse notes can stay on the local network. Ollama exposes an OpenAI-compatible endpoint at `http://localhost:11434/v1`, so ASP.NET Core can call a local model with the same `ChatClient` and `IChatClient` used for Groq.

This lab hosts the local `llama3.2:1b` model behind `POST /api/chat`. No hosted API key is required. The documented run asks about `ORD-1001` and `ORD-1002`, then rejects an empty prompt.

## 2. Goal

Create a .NET 10 Web API named `OllamaChatApi`.

When Ollama is running and the API is started:

- `POST /api/chat` for `ORD-1001` returns HTTP 200, provider `Ollama`, and a non-empty reply
- `POST /api/chat` for `ORD-1002` returns HTTP 200 and a non-empty reply
- An empty prompt returns HTTP 400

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
docker exec learnpath-ollama ollama pull llama3.2:1b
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
Console.WriteLine("Provider: Ollama");

var app = builder.Build();
app.MapControllers();
app.Run();
```

Ollama accepts any non-empty key on the local OpenAI-compatible endpoint. The value `ollama` is a placeholder, not a secret. HTTP is enough for this lab. Do not add HTTPS redirection.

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

In a second terminal:

```powershell
Set-Content -Path chat-ord1001.json -Value '{"prompt":"Reply with one sentence about order ORD-1001. The total is 32.08. SKU-TEA is 12.50 and SKU-MUG is 7.08."}'
Set-Content -Path chat-ord1002.json -Value '{"prompt":"Reply with one sentence about order ORD-1002 for Contoso Cafe."}'
Set-Content -Path chat-empty.json -Value '{"prompt":" "}'

curl.exe -i -X POST http://localhost:5303/api/chat -H "Content-Type: application/json" --data-binary "@chat-ord1001.json"
curl.exe -i -X POST http://localhost:5303/api/chat -H "Content-Type: application/json" --data-binary "@chat-ord1002.json"
curl.exe -i -X POST http://localhost:5303/api/chat -H "Content-Type: application/json" --data-binary "@chat-empty.json"
```

## 6. Expected Output

The API console prints:

```text
Provider: Ollama
```

The reply text varies. The first two responses must look similar to:

```text
HTTP/1.1 200 OK

{"provider":"Ollama","reply":"ORD-1001 is a Northwind Retail order totaling 32.08."}
```

```text
HTTP/1.1 200 OK

{"provider":"Ollama","reply":"ORD-1002 is a Contoso Cafe order."}
```

The empty prompt must return:

```text
HTTP/1.1 400 Bad Request

{"message":"Prompt is required."}
```

## 7. Verification

1. Confirm `POST /api/chat` for `ORD-1001` returns 200 and a non-empty reply.
2. Confirm `POST /api/chat` for `ORD-1002` returns 200 and a non-empty reply.
3. Confirm the provider is `Ollama`.
4. Confirm the empty prompt returns HTTP 400.
5. Stop Ollama and call the endpoint again. The request must fail.
6. Start Ollama again.
