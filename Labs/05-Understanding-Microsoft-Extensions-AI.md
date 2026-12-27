# Lab 05 – Understanding Microsoft.Extensions.AI

## 1. Context

Each provider has its own SDK types. If Northwind Retail later moves from Groq to OpenAI, every call site would change. **Microsoft.Extensions.AI** defines shared abstractions:

- `IChatClient` sends chat messages and returns a `ChatResponse`.
- `ChatMessage` and `ChatRole` represent conversation turns.
- Middleware such as logging or function invocation can wrap any `IChatClient`.

This lab prints the abstraction types, then asks the same `IChatClient` about `ORD-1001` and `ORD-1002`. An empty prompt is rejected before the model is called.

## 2. Goal

Create a .NET 10 console application named `ExtensionsAiIntro`.

The application must print:

- `Abstraction: IChatClient`
- The selected provider
- A non-empty model reply about `ORD-1001`
- A non-empty model reply about `ORD-1002`
- `Prompt '': rejected`

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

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

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab05
cd C:\LearnPath\Module06\Lab05
dotnet new console -n ExtensionsAiIntro -f net10.0
cd ExtensionsAiIntro
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using ChatMessage = Microsoft.Extensions.AI.ChatMessage;

Console.WriteLine($"Abstraction: {nameof(IChatClient)}");
Console.WriteLine($"Message type: {nameof(ChatMessage)}");
Console.WriteLine($"Response type: {nameof(ChatResponse)}");

(string provider, IChatClient client) = CreateChatClient();
Console.WriteLine($"Provider: {provider}");

await AskAsync(client, "ORD-1001", "What is the total for order ORD-1001? The total is 32.08. SKU-TEA is 12.50 and SKU-MUG is 7.08.");
await AskAsync(client, "ORD-1002", "What customer placed order ORD-1002? The customer is Contoso Cafe.");
await AskAsync(client, "empty", "   ");

static async Task AskAsync(IChatClient client, string label, string question)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Prompt '': rejected");
        return;
    }

    List<ChatMessage> messages =
    [
        new(ChatRole.System, "You are a Northwind Retail assistant. Answer in one sentence."),
        new(ChatRole.User, question)
    ];

    ChatResponse response = await client.GetResponseAsync(messages);
    Console.WriteLine($"{label}: {response.Text}");
}

static (string Provider, IChatClient Client) CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        ChatClient groq = new(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
        return ("Groq", groq.AsIChatClient());
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return ("OpenAI", new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient());
    }

    ChatClient ollama = new(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") });
    return ("Ollama", ollama.AsIChatClient());
}
```

The application code talks only to `IChatClient`. Provider choice stays in `CreateChatClient`.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The reply text varies. The output must look similar to:

```text
Abstraction: IChatClient
Message type: ChatMessage
Response type: ChatResponse
Provider: Groq
ORD-1001: The total for ORD-1001 is 32.08.
ORD-1002: Contoso Cafe placed order ORD-1002.
Prompt '': rejected
```

## 7. Verification

1. Confirm the three abstraction names are printed.
2. Confirm the provider matches the configured key or Ollama.
3. Confirm both order replies are not empty.
4. Confirm the empty prompt is rejected.
5. Confirm `Program.cs` calls `GetResponseAsync` on `IChatClient`.
