# Lab 15 – Monitoring Token Consumption and AI Costs

## 1. Context

Hosted models are paid by the **token** (a piece of a word). You pay for two things, at different prices:

- **Input tokens**: everything you send (instructions, history, documents, question)
- **Output tokens**: everything the model writes, usually **several times more expensive**

```text
cost = input tokens  / 1,000,000 × input price
     + output tokens / 1,000,000 × output price
```

> **Concept – a taxi meter.** One trip is cheap. But if nobody looks at the meter and 10,000 customers take a taxi each day, the bill is a surprise. In this lab you install the meter.

A local model has no price per token. Counting is still useful, because more tokens also mean more waiting time.

> **About the prices.** The prices in this lab are **examples**. Real prices change often. Before you calculate for a real project, copy the current numbers from your provider's price page.

## 2. Goal

- Read the token usage of a call.
- Calculate the cost, and compare models.
- Find out what makes a call expensive.
- Measure automatically with middleware, and stop at a budget.
- Estimate a monthly bill.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab15
cd C:\LearnPath\Module06\Lab15
dotnet new console -n TokenCosts -f net10.0
cd TokenCosts
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.AskAsync(prompt)`, which sends one prompt and returns the text. Temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

### Step 2 – Read the meter

**Create:** `ReadUsage.cs`

```csharp
using Microsoft.Extensions.AI;

public static class ReadUsage
{
    public static async Task RunAsync()
    {
        Console.WriteLine($"{"call",-22} {"input",6} {"output",6}");
        foreach (var (label, prompt, max) in new[]
        {
            ("short question", "What is oolong? Answer in 5 words.", 100),
            ("long answer", "What is oolong? Explain in detail.", 150),
            ("long document", string.Concat(Enumerable.Repeat("Oolong is a tea from China. ", 60)) + "\nWhere is oolong from? One word.", 100)
        })
        {
            ChatResponse r = await Ai.Chat.GetResponseAsync(prompt, Ai.Options(maxTokens: max));
            Console.WriteLine($"{label,-22} {r.Usage?.InputTokenCount,6} {r.Usage?.OutputTokenCount,6}");
        }
        ChatResponse noUsage = new(new ChatMessage(ChatRole.Assistant, "Hello"));
        Console.WriteLine($"{"usage not reported",-22} {noUsage.Usage?.InputTokenCount?.ToString() ?? "unknown",6}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await ReadUsage.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
call                    input output
short question             41     10
long answer                39    150
long document             580      2
usage not reported     unknown
```

The three calls are expensive in different places: a long **answer** or a long **document**. The last line shows a provider that reports nothing. Write "unknown" and not `0`, because `0` looks like "free".

### Step 3 – From tokens to money

**Create:** `Prices.cs`

```csharp
public sealed record Price(decimal InputPerMillion, decimal OutputPerMillion)
{
    public decimal Cost(long input, long output) =>
        input / 1_000_000m * InputPerMillion + output / 1_000_000m * OutputPerMillion;
}

public static class Prices
{
    // EXAMPLE prices for learning. Look up the real ones.
    public static readonly Dictionary<string, Price> Table = new()
    {
        ["small hosted model"] = new(0.40m, 1.60m),
        ["large hosted model"] = new(3.00m, 15.00m),
        ["local model"] = new(0m, 0m)
    };

    public static Task RunAsync()
    {
        const int calls = 10_000;
        Console.WriteLine($"Cost of {calls:N0} calls            short answer   long answer   long document");
        Console.WriteLine($"{"(input / output tokens)",-28} {"100 / 50",13} {"100 / 800",13} {"8000 / 50",15}");
        foreach (var (name, price) in Table)
            Console.WriteLine($"{name,-28} {price.Cost(100, 50) * calls,13:0.00} {price.Cost(100, 800) * calls,13:0.00} {price.Cost(8000, 50) * calls,15:0.00}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Prices.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Cost of 10,000 calls            short answer   long answer   long document
(input / output tokens)           100 / 50     100 / 800       8000 / 50
small hosted model                    1.20         13.20           32.80
large hosted model                   10.50        123.00          247.50
local model                           0.00          0.00            0.00
```

**Read the output.** Compare the columns first. The same model and the same number of calls can cost many times more, only because of longer texts. Then compare the rows. Choosing the right model is the second big lever.

### Step 4 – Make a call cheaper

> **Concept.** Before you change the model, remove waste. Three simple ideas: send only the relevant part of a document, ask for a short answer, and do not repeat instructions.

**Create:** `Savings.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Savings
{
    public static async Task RunAsync()
    {
        string[] manual = Enumerable.Range(1, 40).Select(i => $"Chapter {i}: general information about tea number {i} and its garden.").ToArray();
        manual[24] = "Chapter 25: returns are possible within 14 days.";
        const string question = "Within how many days are returns possible?";
        Price price = Prices.Table["large hosted model"];

        string everything = $"{string.Join("\n", manual)}\n\n{question} Explain your answer in detail.";
        string relevant = $"{string.Join("\n", manual.Where(c => c.Contains("returns")))}\n\n{question} Reply with the number only.";

        foreach (var (label, prompt) in new[] { ("everything, long answer", everything), ("relevant part, short answer", relevant) })
        {
            ChatResponse r = await Ai.Chat.GetResponseAsync(prompt, Ai.Options(maxTokens: 120));
            long input = r.Usage?.InputTokenCount ?? 0, output = r.Usage?.OutputTokenCount ?? 0;
            Console.WriteLine($"{label}: {input} in, {output} out, {price.Cost(input, output) * 1000:0.00} per 1,000 calls");
            Console.WriteLine($"   {r.Text.Trim().ReplaceLineEndings(" ")}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Savings.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
everything, long answer: 702 in, 120 out, 3.91 per 1,000 calls
   Based on the information provided in Chapter 15, the statement "returns are possible within 14 days" is clearly stated. Therefore, returns are possible within 14 days.  To explain this in detail: - The text "returns are possible within 14 days" is a standalone statement that appears in Chapter 15. - This statement is likely referring to the return policy for the products described in the chapters preceding Chapter 15. - The chapter number (15) suggests that this information is provided after a certain number of chapters have been covered, which is consistent with

relevant part, short answer: 57 in, 3 out, 0.22 per 1,000 calls
   14
```

Both answers contain the correct number, 14. The second call is far cheaper. In our run, the long answer also contained a mistake: it named chapter 15, but the rule is in chapter 25. More text means more cost **and** more chances for errors. Finding the relevant part automatically is the idea of RAG (Module 09).

### Step 5 – Measure everything, stop at a budget

> **Concept.** If each developer must remember to count, somebody forgets. A **middleware** around the client sees every call.

**Create:** `Budget.cs`

```csharp
using System.Collections.Concurrent;
using Microsoft.Extensions.AI;

public sealed class CostMeter(IChatClient inner, Price price, decimal budget) : DelegatingChatClient(inner)
{
    public ConcurrentDictionary<string, decimal> PerFeature { get; } = new();
    public decimal Spent => PerFeature.Values.Sum();

    public override async Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
    {
        if (Spent >= budget) throw new InvalidOperationException($"Budget of {budget} is used up.");
        ChatResponse r = await base.GetResponseAsync(messages, options, cancellationToken);
        string feature = options?.AdditionalProperties?["feature"]?.ToString() ?? "unknown";
        decimal cost = price.Cost(r.Usage?.InputTokenCount ?? 0, r.Usage?.OutputTokenCount ?? 0);
        PerFeature.AddOrUpdate(feature, cost, (_, old) => old + cost);
        return r;
    }
}

public static class Budget
{
    // A client without a model: it always reports 1000 input and 500 output tokens.
    private sealed class FakeClient(IChatClient inner) : DelegatingChatClient(inner)
    {
        public override Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default) =>
            Task.FromResult(new ChatResponse(new ChatMessage(ChatRole.Assistant, "ok"))
            { Usage = new UsageDetails { InputTokenCount = 1000, OutputTokenCount = 500 } });
    }

    public static async Task RunAsync()
    {
        CostMeter meter = new(new FakeClient(Ai.Chat), Prices.Table["large hosted model"], budget: 0.04m);
        foreach (string feature in new[] { "chat", "summary", "chat", "chat", "email" })
        {
            try
            {
                await meter.GetResponseAsync("Hi", new ChatOptions { AdditionalProperties = new() { ["feature"] = feature } });
                Console.WriteLine($"{feature,-8} ok, spent so far: {meter.Spent:0.0000}");
            }
            catch (InvalidOperationException ex) { Console.WriteLine($"{feature,-8} refused: {ex.Message}"); }
        }
        Console.WriteLine("Report: " + string.Join(", ", meter.PerFeature.OrderByDescending(p => p.Value).Select(p => $"{p.Key} {p.Value:0.0000}")));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Budget.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
chat     ok, spent so far: 0.0105
summary  ok, spent so far: 0.0210
chat     ok, spent so far: 0.0315
chat     ok, spent so far: 0.0420
email    refused: Budget of 0.04 is used up.
Report: chat 0.0315, summary 0.0105
```

**Read the output.** The report shows *which feature* spends the money, and that is what you need to decide where to save. The fourth call went slightly over the budget: the cost is known only **after** a call. Set the limit a little lower than your real maximum. This lab counts normal calls only. For streaming, override `GetStreamingResponseAsync` too.

### Step 6 – Estimate the monthly bill

**Create:** `Monthly.cs`

```csharp
public static class Monthly
{
    public static Task RunAsync()
    {
        System.Globalization.CultureInfo.CurrentCulture = System.Globalization.CultureInfo.InvariantCulture;   // same number format everywhere
        foreach (var (plan, users, questions, input, output) in new[]
        {
            ("pilot group", 20, 5, 800, 200),
            ("whole company", 2_000, 5, 800, 200),
            ("whole company, documents added", 2_000, 5, 6_000, 200)
        })
        {
            long calls = (long)users * questions * 22;           // working days
            Console.WriteLine($"{plan} ({calls:N0} calls)");
            foreach (string model in new[] { "small hosted model", "large hosted model" })
                Console.WriteLine($"   {model}: {Prices.Table[model].Cost(input, output) * calls,10:N2} per month");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Monthly.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
pilot group (2,200 calls)
   small hosted model:       1.41 per month
   large hosted model:      11.88 per month
whole company (220,000 calls)
   small hosted model:     140.80 per month
   large hosted model:   1,188.00 per month
whole company, documents added (220,000 calls)
   small hosted model:     598.40 per month
   large hosted model:   4,620.00 per month
```

A pilot group says little about the final bill. Make this calculation **before** you build a feature.

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await ReadUsage.RunAsync();
if (only is "all" or "2") await Prices.RunAsync();
if (only is "all" or "3") await Savings.RunAsync();
if (only is "all" or "4") await Budget.RunAsync();
if (only is "all" or "5") await Monthly.RunAsync();
```

## 6. Expected Output

Parts 2, 4 and 5 are exact. In parts 1 and 3 the numbers depend on the model, because each model counts tokens in its own way.

| To save money | Effect |
|---|---|
| Send only the relevant text | Often the largest |
| Ask for short answers, set max tokens | Large, because output is expensive |
| Use a smaller model for easy tasks | Large |
| Cache identical questions (Lab 05) | Depends on repetition |

## 7. Verification

1. Part 1: the long document has the most input, the long answer the most output.
2. Part 3: both answers contain 14.
3. Part 4: the last feature is refused.
4. **Try it.** Replace the example prices with the current ones of your provider.
5. **Try it.** Calculate the monthly cost of an idea you have. Which number has the largest effect?

**Key takeaways**

- You pay for input *and* output, and output costs more.
- Measure each feature automatically.
- Estimate before you build, and set a budget.

You have finished Module 06. In Module 07 you use these building blocks for typical business tasks.
