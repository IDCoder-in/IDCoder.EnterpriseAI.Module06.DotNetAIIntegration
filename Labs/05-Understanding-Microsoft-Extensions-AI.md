# Lab 05 – Understanding Microsoft.Extensions.AI

## 1. Context

Each provider has its own SDK types. If Northwind Retail later moves from Groq to OpenAI, every call site would change. **Microsoft.Extensions.AI** defines shared abstractions:

- `IChatClient` sends chat messages and returns a `ChatResponse`.
- `ChatMessage` and `ChatRole` represent conversation turns.
- Middleware such as logging or function invocation can wrap any `IChatClient`.

This lab prints the abstraction types and then calls one chat client created from Groq, OpenAI, or Ollama.

## 2. Goal

Create a .NET 10 console application named `ExtensionsAiIntro`.

The application must print:

- `Abstraction: IChatClient`
- The selected provider
- A non-empty model reply about `ORD-1001`

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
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

List<ChatMessage> messages =
[
    new(ChatRole.System, "You are a Northwind Retail assistant. Answer in one sentence."),
    new(ChatRole.User, "What is the total for order ORD-1001? The total is 32.08.")
];

ChatResponse response = await client.GetResponseAsync(messages);
Console.WriteLine(response.Text);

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
The total for ORD-1001 is 32.08.
```

## 7. Verification

1. Confirm the three abstraction names are printed.
2. Confirm the provider matches the configured key or Ollama.
3. Confirm the reply is not empty.
4. Confirm `Program.cs` calls `GetResponseAsync` on `IChatClient`.
