# Lab 01 – Creating Your First AI Application Using .NET

## 1. Context

Northwind Retail wants a small C# program that asks a language model about order `ORD-1001`. The first AI application does three things:

1. Read a provider key from the environment.
2. Send a prompt to a chat model.
3. Print the model reply.

This lab uses `Microsoft.Extensions.AI` so the same `IChatClient` call works with Groq, OpenAI, or a local Ollama model.

## 2. Goal

Create a .NET 10 console application named `FirstAiApp`.

When a Groq key, an OpenAI key, or Ollama is available, the application must print:

- The selected provider name
- A non-empty reply about `ORD-1001`

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
$env:OPENAI_API_KEY = "<your-openai-key>"
docker start learnpath-ollama
```

Never commit a key. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab01
cd C:\LearnPath\Module06\Lab01
dotnet new console -n FirstAiApp -f net10.0
cd FirstAiApp
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

(string provider, IChatClient client) = CreateChatClient();
Console.WriteLine($"Provider: {provider}");

ChatResponse response = await client.GetResponseAsync(
    "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.");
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

The application prefers Groq, then OpenAI, then Ollama. `AsIChatClient()` hides the provider SDK behind `IChatClient`.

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
Provider: Groq
Order ORD-1001 for Northwind Retail totals 32.08.
```

## 7. Verification

1. Confirm the provider line matches the key or local model you configured.
2. Confirm the reply is not empty.
3. Confirm the key is read from the environment, not from `Program.cs`.
4. Clear hosted keys and rerun with Ollama started. The provider must be `Ollama`.
