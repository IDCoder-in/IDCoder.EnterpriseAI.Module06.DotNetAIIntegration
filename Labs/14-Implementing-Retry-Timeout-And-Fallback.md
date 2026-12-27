# Lab 14 – Implementing Retry, Timeout and Fallback

## 1. Context

A hosted model can time out or return a transient error. The application should:

1. Wait only a limited time.
2. Retry a small number of times.
3. Fall back to another provider if the first provider still fails.

This lab tries Groq or OpenAI first, then falls back to Ollama. Each attempt uses a timeout. The documented run summarizes `ORD-1001`, rejects an empty prompt, and then forces an invalid hosted key so the application falls back to Ollama.

## 2. Goal

Create a .NET 10 console application named `ResilientChat`.

The application must print:

- `Prompt '': rejected`
- The provider that produced the reply
- A non-empty reply about `ORD-1001`
- A fallback reply from Ollama after an invalid hosted key

If the primary hosted provider is unavailable, the application must fall back to Ollama when Ollama is running.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key or an OpenAI API key
- Ollama with `llama3.2:1b`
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

await RunAsync("   ", CreateConfiguredProviders());
await RunAsync(
    "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. SKU-TEA is 12.50 and SKU-MUG is 7.08. Reply in one sentence.",
    CreateConfiguredProviders());
await RunAsync(
    "Summarize order ORD-1002 for Contoso Cafe. Reply in one sentence.",
    CreateFallbackDemoProviders());

static async Task RunAsync(string prompt, List<(string Name, IChatClient Client)> providers)
{
    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Prompt '': rejected");
        return;
    }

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
}

static List<(string Name, IChatClient Client)> CreateConfiguredProviders()
{
    List<(string Name, IChatClient Client)> providers = [];

    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        providers.Add(("Groq", CreateGroq(groqKey)));
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        providers.Add(("OpenAI", new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient()));
    }

    providers.Add(("Ollama", CreateOllama()));
    return providers;
}

static List<(string Name, IChatClient Client)> CreateFallbackDemoProviders() =>
[
    ("Groq", CreateGroq("invalid")),
    ("Ollama", CreateOllama())
];

static IChatClient CreateGroq(string key) =>
    new ChatClient(
        model: "openai/gpt-oss-20b",
        credential: new ApiKeyCredential(key),
        options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
        .AsIChatClient();

static IChatClient CreateOllama() =>
    new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
```

The application retries each provider twice, then moves to the next provider. Ollama is last so a hosted outage can still produce a local reply. The fallback demo uses the invalid key `invalid` and does not read a real secret from source.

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
Prompt '': rejected
Provider: Groq
Attempt: 1
Order ORD-1001 for Northwind Retail totals 32.08.
Groq attempt 1 failed: ClientResultException
Groq attempt 2 failed: ClientResultException
Provider: Ollama
Attempt: 1
Order ORD-1002 is a Contoso Cafe restock.
```

If a configured provider fails on the first order, you will also see a failure line before the successful provider. The invalid hosted key must fail and then print `Provider: Ollama`.

## 7. Verification

1. Confirm the empty prompt is rejected.
2. Confirm a provider name and a non-empty reply are printed for `ORD-1001`.
3. Confirm the invalid hosted key falls back to Ollama and still prints a reply.
4. Confirm each attempt uses a timeout.
5. Confirm the source file does not contain a real API key.
