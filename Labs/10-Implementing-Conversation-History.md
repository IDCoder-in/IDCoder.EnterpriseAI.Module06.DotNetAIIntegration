# Lab 10 – Implementing Conversation History

## 1. Context

A support chat must remember earlier turns. If the user first asks about `ORD-1001` and later says "What is the total?", the model needs the previous messages.

This lab stores conversation history in memory, keyed by conversation ID, and sends the full message list to `IChatClient`.

## 2. Goal

Create a .NET 10 Web API named `ConversationApi`.

When the API is running:

- The first `POST /api/conversations/C-100/messages` stores a user turn about `ORD-1001` and returns a reply.
- The second turn asks for the total. The reply must be non-empty.
- `GET /api/conversations/C-100` returns at least four messages: two user turns and two assistant turns.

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

    public List<ChatMessage> GetOrCreate(string conversationId) =>
        _conversations.GetOrAdd(conversationId, _ =>
        [
            new ChatMessage(ChatRole.System, "You are a Northwind Retail assistant. Order ORD-1001 totals 32.08. Keep answers short.")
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
        List<ChatMessage> history = store.GetOrCreate(conversationId);
        history.Add(new ChatMessage(ChatRole.User, request.Text));
        ChatResponse response = await chatClient.GetResponseAsync(history, cancellationToken: cancellationToken);
        history.Add(new ChatMessage(ChatRole.Assistant, response.Text ?? string.Empty));
        return Ok(new { conversationId, reply = response.Text, messageCount = history.Count });
    }

    [HttpGet("{conversationId}")]
    public IActionResult Get(string conversationId)
    {
        List<ChatMessage> history = store.GetOrCreate(conversationId);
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

Create `turn1.json`:

```json
{ "text": "I need help with order ORD-1001." }
```

Create `turn2.json`:

```json
{ "text": "What is the total?" }
```

```powershell
curl.exe -s -X POST http://localhost:5309/api/conversations/C-100/messages -H "Content-Type: application/json" --data-binary "@turn1.json"
curl.exe -s -X POST http://localhost:5309/api/conversations/C-100/messages -H "Content-Type: application/json" --data-binary "@turn2.json"
curl.exe -s http://localhost:5309/api/conversations/C-100
```

## 6. Expected Output

Each POST returns a non-empty `reply`. The GET response includes the system message plus the user and assistant turns. `messageCount` after the second turn must be `5`.

## 7. Verification

1. Confirm both replies are not empty.
2. Confirm `GET /api/conversations/C-100` returns the earlier user text about `ORD-1001`.
3. Confirm the history contains assistant messages.
4. Restart the API and confirm the in-memory history is empty again.
