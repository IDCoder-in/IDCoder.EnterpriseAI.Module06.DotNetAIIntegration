# Lab 15 – Monitoring Token Consumption and AI Costs

## 1. Context

Hosted models bill by tokens. After a chat call, `ChatResponse.Usage` can report input and output token counts. A simple cost estimate multiplies those counts by a published price per million tokens.

This lab prints token usage for a short `ORD-1001` summary and a longer `ORD-1002` packing note, then estimates cost with sample Groq and OpenAI rates. The rates are teaching values, not a billing contract. If a provider omits usage, the counts print as `0` and the reply must still be present. The lab also prints a missing-usage case so you can see that path.

## 2. Goal

Create a .NET 10 console application named `TokenCostMonitor`.

The application must print, for two calls with different prompt sizes:

- The provider
- Input token count
- Output token count
- Total token count
- An estimated cost

It must also print missing usage as `0`.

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
Console.WriteLine($"Provider: {provider}");

await MeasureAsync(client, provider, "short", "Summarize ORD-1001. Total 32.08.");
await MeasureAsync(
    client,
    provider,
    "long",
    "Write a packing note for order ORD-1002 for Contoso Cafe. Include SKU-TEA at 12.50 and SKU-MUG at 7.08. Mention that ORD-1001 for Northwind Retail totals 32.08. Keep the note to three sentences.");

PrintUsage("missing", provider, usage: null, reply: "usage omitted");

static async Task MeasureAsync(IChatClient client, string provider, string label, string prompt)
{
    ChatResponse response = await client.GetResponseAsync(prompt);
    PrintUsage(label, provider, response.Usage, response.Text ?? string.Empty);
}

static void PrintUsage(string label, string provider, UsageDetails? usage, string reply)
{
    long inputTokens = usage?.InputTokenCount ?? 0;
    long outputTokens = usage?.OutputTokenCount ?? 0;
    long totalTokens = usage?.TotalTokenCount ?? (inputTokens + outputTokens);
    decimal estimatedCost = EstimateCost(provider, inputTokens, outputTokens);

    Console.WriteLine($"Call: {label}");
    Console.WriteLine($"Reply: {reply}");
    Console.WriteLine($"Input tokens: {inputTokens}");
    Console.WriteLine($"Output tokens: {outputTokens}");
    Console.WriteLine($"Total tokens: {totalTokens}");
    Console.WriteLine($"Estimated cost: {estimatedCost:0.000000}");
}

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

The token counts vary. The longer prompt should usually report a larger input token count than the short prompt when the provider returns usage. The output must look similar to:

```text
Provider: Groq
Call: short
Reply: Order ORD-1001 for Northwind Retail totals 32.08.
Input tokens: 18
Output tokens: 16
Total tokens: 34
Estimated cost: 0.000012
Call: long
Reply: Pack SKU-TEA and SKU-MUG for Contoso Cafe order ORD-1002.
Input tokens: 72
Output tokens: 28
Total tokens: 100
Estimated cost: 0.000028
Call: missing
Reply: usage omitted
Input tokens: 0
Output tokens: 0
Total tokens: 0
Estimated cost: 0.000000
```

## 7. Verification

1. Confirm both replies are not empty.
2. Confirm input, output, and total token lines are printed for the short and long calls.
3. Confirm an estimated cost is printed for each call.
4. Confirm the missing-usage case prints `0` for the token counts.
5. If the provider returns usage, confirm total tokens is greater than 0 for the live calls.
