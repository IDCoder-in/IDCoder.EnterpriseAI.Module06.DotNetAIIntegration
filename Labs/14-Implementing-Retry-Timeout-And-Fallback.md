# Lab 14 – Implementing Retry, Timeout and Fallback

## 1. Context

A hosted model can time out or return a transient error. The application should:

1. Wait only a limited time.
2. Retry a small number of times.
3. Fall back to another provider if the first provider still fails.

This lab tries Groq or OpenAI first, then falls back to Ollama. Each attempt uses a timeout.

## 2. Goal

Create a .NET 10 console application named `ResilientChat`.

The application must print:

- The provider that produced the reply
- A non-empty reply about `ORD-1001`

If the primary hosted provider is unavailable, the application must fall back to Ollama when Ollama is running.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key or an OpenAI API key
- Ollama with `llama3.2:1b`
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
mkdir C:\LearnPath\Module06\Lab14
cd C:\LearnPath\Module06\Lab14
dotnet new console -n ResilientChat -f net10.0
cd ResilientChat
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

string prompt = "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.";
List<(string Name, IChatClient Client)> providers = [];

string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
if (!string.IsNullOrWhiteSpace(groqKey))
{
    providers.Add(("Groq", new ChatClient(
        model: "openai/gpt-oss-20b",
        credential: new ApiKeyCredential(groqKey),
        options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") }).AsIChatClient()));
}

string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
if (!string.IsNullOrWhiteSpace(openAiKey))
{
    providers.Add(("OpenAI", new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient()));
}

providers.Add(("Ollama", new ChatClient(
    model: "llama3.2:1b",
    credential: new ApiKeyCredential("ollama"),
    options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") }).AsIChatClient()));

foreach ((string name, IChatClient client) in providers)
{
    for (int attempt = 1; attempt <= 2; attempt++)
    {
        try
        {
            using CancellationTokenSource timeout = new(TimeSpan.FromSeconds(45));
            ChatResponse response = await client.GetResponseAsync(prompt, cancellationToken: timeout.Token);
            Console.WriteLine($"Provider: {name}");
            Console.WriteLine($"Attempt: {attempt}");
            Console.WriteLine(response.Text);
            return;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"{name} attempt {attempt} failed: {ex.GetType().Name}");
        }
    }
}

throw new InvalidOperationException("All providers failed.");
```

The application retries each provider twice, then moves to the next provider. Ollama is last so a hosted outage can still produce a local reply.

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
Attempt: 1
Order ORD-1001 for Northwind Retail totals 32.08.
```

If a provider fails, you will also see a failure line before the successful provider.

## 7. Verification

1. Confirm a provider name and a non-empty reply are printed.
2. Set `GROQ_API_KEY` to `invalid` and keep Ollama running. The application must fall back and still print a reply.
3. Restore the valid Groq key.
4. Confirm each attempt uses a timeout.
