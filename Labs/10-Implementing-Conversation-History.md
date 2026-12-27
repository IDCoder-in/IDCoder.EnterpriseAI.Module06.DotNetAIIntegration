# Lab 10 – Implementing Conversation History

## 1. Context

A support chat must remember earlier turns. If the user first asks about `ORD-1001` and later says "What is the total?", the model needs the previous messages.

This lab stores conversation history in memory, keyed by conversation ID, and sends the full message list to `IChatClient`. The documented run uses two turns for conversation `C-100`, rejects an empty message, and returns 404 for unknown conversation `C-MISSING`.

## 2. Goal

Create a .NET 10 Web API named `ConversationApi`.

When the API is running:

- The first `POST /api/conversations/C-100/messages` stores a user turn about `ORD-1001` and returns a reply.
- The second turn asks for the total. The reply must be non-empty.
- `GET /api/conversations/C-100` returns at least four messages: two user turns and two assistant turns.
- An empty message returns HTTP 400.
- `GET /api/conversations/C-MISSING` returns HTTP 404.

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
mkdir C:\LearnPath\Module06\Lab10
cd C:\LearnPath\Module06\Lab10
dotnet new webapi -n ConversationApi -f net10.0 --use-controllers
cd ConversationApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\ConversationApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the conversation store

Create `Services\ConversationStore.cs`:

```csharp
using System.Collections.Concurrent;
using Microsoft.Extensions.AI;

namespace ConversationApi.Services;

public sealed class ConversationStore
{
    private readonly ConcurrentDictionary<string, List<ChatMessage>> _conversations = new(StringComparer.OrdinalIgnoreCase);

    public bool TryGet(string conversationId, out List<ChatMessage> history) =>
        _conversations.TryGetValue(conversationId, out history!);

    public List<ChatMessage> GetOrCreate(string conversationId) =>
        _conversations.GetOrAdd(conversationId, _ =>
        [
            new ChatMessage(ChatRole.System, "You are a Northwind Retail assistant. Order ORD-1001 totals 32.08. SKU-TEA is 12.50. SKU-MUG is 7.08. Order ORD-1002 is for Contoso Cafe. Keep answers short.")
        ]);
}
```

### Step 3 – Register services

Replace `Program.cs`:

```csharp
using System.ClientModel;
using ConversationApi.Services;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<ConversationStore>();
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

### Step 4 – Create the controller

Create `Models\MessageRequest.cs`:

```csharp
namespace ConversationApi.Models;

public sealed record MessageRequest(string Text);
```

Create `Controllers\ConversationsController.cs`:

```csharp
using ConversationApi.Models;
using ConversationApi.Services;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace ConversationApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ConversationsController(ConversationStore store, IChatClient chatClient) : ControllerBase
{
    [HttpPost("{conversationId}/messages")]
    public async Task<IActionResult> Post(string conversationId, MessageRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Text))
        {
            return BadRequest(new { message = "Message is required." });
        }

        List<ChatMessage> history = store.GetOrCreate(conversationId);
        history.Add(new ChatMessage(ChatRole.User, request.Text));
        ChatResponse response = await chatClient.GetResponseAsync(history, cancellationToken: cancellationToken);
        history.Add(new ChatMessage(ChatRole.Assistant, response.Text ?? string.Empty));
        return Ok(new { conversationId, reply = response.Text, messageCount = history.Count });
    }

    [HttpGet("{conversationId}")]
    public IActionResult Get(string conversationId)
    {
        if (!store.TryGet(conversationId, out List<ChatMessage> history))
        {
            return NotFound(new { message = $"Conversation {conversationId} was not found." });
        }

        return Ok(history.Select(message => new { role = message.Role.Value, text = message.Text }));
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5309
```

In a second terminal:

```powershell
Set-Content -Path turn1.json -Value '{"text":"I need help with order ORD-1001."}'
Set-Content -Path turn2.json -Value '{"text":"What is the total?"}'
Set-Content -Path turn-empty.json -Value '{"text":"   "}'

curl.exe -s -X POST http://localhost:5309/api/conversations/C-100/messages -H "Content-Type: application/json" --data-binary "@turn1.json"
curl.exe -s -X POST http://localhost:5309/api/conversations/C-100/messages -H "Content-Type: application/json" --data-binary "@turn2.json"
curl.exe -s http://localhost:5309/api/conversations/C-100
curl.exe -i -X POST http://localhost:5309/api/conversations/C-100/messages -H "Content-Type: application/json" --data-binary "@turn-empty.json"
curl.exe -i http://localhost:5309/api/conversations/C-MISSING
```

## 6. Expected Output

Each POST returns a non-empty `reply`. The GET response includes the system message plus the user and assistant turns. `messageCount` after the second turn must be `5`.

The empty message must return:

```text
HTTP/1.1 400 Bad Request

{"message":"Message is required."}
```

The unknown conversation must return:

```text
HTTP/1.1 404 Not Found

{"message":"Conversation C-MISSING was not found."}
```

## 7. Verification

1. Confirm both replies are not empty.
2. Confirm `GET /api/conversations/C-100` returns the earlier user text about `ORD-1001`.
3. Confirm the history contains assistant messages.
4. Confirm the empty message returns HTTP 400.
5. Confirm `GET /api/conversations/C-MISSING` returns HTTP 404.
6. Restart the API and confirm the in-memory history is empty again.
