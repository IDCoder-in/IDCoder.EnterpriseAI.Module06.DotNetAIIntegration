# Lab 15 – Monitoring Token Consumption and AI Costs

## 1. Context

Hosted models bill by tokens. After a chat call, `ChatResponse.Usage` can report input and output token counts. A simple cost estimate multiplies those counts by a published price per million tokens.

This lab prints token usage for an `ORD-1001` summary and estimates cost with sample Groq and OpenAI rates. The rates are teaching values, not a billing contract.

## 2. Goal

Create a .NET 10 console application named `TokenCostMonitor`.

The application must print:

- The provider
- Input token count
- Output token count
- Total token count
- An estimated cost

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
mkdir C:\LearnPath\Module06\Lab15
cd C:\LearnPath\Module06\Lab15
dotnet new console -n TokenCostMonitor -f net10.0
cd TokenCostMonitor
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
ChatResponse response = await client.GetResponseAsync(
    "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.");

long inputTokens = response.Usage?.InputTokenCount ?? 0;
long outputTokens = response.Usage?.OutputTokenCount ?? 0;
long totalTokens = response.Usage?.TotalTokenCount ?? (inputTokens + outputTokens);
decimal estimatedCost = EstimateCost(provider, inputTokens, outputTokens);

Console.WriteLine($"Provider: {provider}");
Console.WriteLine($"Reply: {response.Text}");
Console.WriteLine($"Input tokens: {inputTokens}");
Console.WriteLine($"Output tokens: {outputTokens}");
Console.WriteLine($"Total tokens: {totalTokens}");
Console.WriteLine($"Estimated cost: {estimatedCost:0.000000}");

static (string Provider, IChatClient Client) CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return ("Groq", new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") }).AsIChatClient());
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return ("OpenAI", new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient());
    }

    return ("Ollama", new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") }).AsIChatClient());
}

static decimal EstimateCost(string provider, long inputTokens, long outputTokens)
{
    (decimal inputPerMillion, decimal outputPerMillion) = provider switch
    {
        "Groq" => (0.15m, 0.60m),
        "OpenAI" => (0.40m, 1.60m),
        _ => (0m, 0m)
    };

    return (inputTokens / 1_000_000m) * inputPerMillion
        + (outputTokens / 1_000_000m) * outputPerMillion;
}
```

Ollama runs locally, so the estimated hosted cost is `0`. If a provider omits usage, the counts print as `0` and the reply must still be present.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The token counts vary. The output must look similar to:

```text
Provider: Groq
Reply: Order ORD-1001 for Northwind Retail totals 32.08.
Input tokens: 42
Output tokens: 18
Total tokens: 60
Estimated cost: 0.000017
```

## 7. Verification

1. Confirm the reply is not empty.
2. Confirm input, output, and total token lines are printed.
3. Confirm an estimated cost is printed.
4. If the provider returns usage, confirm total tokens is greater than 0.
