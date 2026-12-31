# Lab 01 – Creating Your First AI Application Using .NET

## 1. Context

An AI application is an ordinary C# program with one unusual step: it sends text to a model and gets text back.

```text
input ─▶ your C# code builds a prompt ─▶ model ─▶ your C# code uses the reply
```

> **Concept – what is different from a normal method call?**
>
> | A normal method | A model call |
> |---|---|
> | Same input, same output | The wording can change |
> | Takes microseconds | Takes seconds, so use `async`/`await` |
> | Free | Costs tokens |
> | Fails with an exception | Can also "fail" with a wrong but polite answer |

> **Concept – `IChatClient`.** This is Microsoft's common interface for chat models, from the package `Microsoft.Extensions.AI`. You write your code against the interface, and one line decides which provider is behind it. Lab 05 looks at it in detail.

## 2. Goal

- Make your first model call in a few lines.
- Turn one model into several features by changing only the prompt.
- Give the model your data, and compare the answer with and without it.
- Protect the application from empty input.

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
mkdir C:\LearnPath\Module06\Lab01
cd C:\LearnPath\Module06\Lab01
dotnet new console -n FirstAiApp -f net10.0
cd FirstAiApp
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

### Step 2 – The smallest AI application

A model call needs three things: an **address**, a **key** and a **model name**.

**Create:** `HelloModel.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class HelloModel
{
    public static IChatClient CreateClient()
    {
        string? groq = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        string? openAi = Environment.GetEnvironmentVariable("OPENAI_API_KEY");

        (string address, string key, string model) =
            !string.IsNullOrWhiteSpace(groq) ? ("https://api.groq.com/openai/v1", groq, "openai/gpt-oss-20b")
            : !string.IsNullOrWhiteSpace(openAi) ? ("https://api.openai.com/v1", openAi, "gpt-4.1-mini")
            : ("http://localhost:11434/v1", "ollama", "qwen2.5:3b");      // local, no real key needed

        OpenAIClientOptions options = new() { Endpoint = new Uri(address), NetworkTimeout = TimeSpan.FromMinutes(3) };
        return new OpenAIClient(new ApiKeyCredential(key), options)
            .GetChatClient(model)      // the provider's own class
            .AsIChatClient();          // seen through the common interface
    }

    public static async Task RunAsync()
    {
        IChatClient client = CreateClient();                                             // 1. connect
        ChatResponse response = await client.GetResponseAsync("Say hello to a new .NET developer in one sentence."); // 2. ask
        Console.WriteLine(response.Text);                                                // 3. use the reply
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await HelloModel.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Hello, fellow .NET developer! It's great to have you on board and excited to see the exciting projects you'll be working on.
```

Run it a second time. The wording may change, because we did not set a temperature.

### Step 3 – One model, many features

> **Concept.** In a normal program each feature needs its own algorithm. Here the **prompt** is the feature. The C# code below is the same for all four.

**Create:** `ManyFeatures.cs`

```csharp
using Microsoft.Extensions.AI;

public static class ManyFeatures
{
    public static async Task RunAsync()
    {
        IChatClient client = HelloModel.CreateClient();
        const string note = "The delivery arrived on Friday. Two mugs were broken, so the customer wants new ones by Monday.";

        Dictionary<string, string> features = new()
        {
            ["Summarize"] = "Summarize this text in at most 8 words.",
            ["Translate"] = "Translate this text to Spanish. Reply with the translation only.",
            ["Extract"]   = "Which day does the customer need the new mugs? Reply with one word.",
            ["Classify"]  = "Is this text a Complaint or a Compliment? Reply with one word."
        };

        foreach (var (name, instruction) in features)
        {
            ChatResponse r = await client.GetResponseAsync($"{instruction}\n\nText: {note}", new ChatOptions { Temperature = 0 });
            Console.WriteLine($"{name,-9}: {r.Text.Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await ManyFeatures.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Summarize: Delivery arrived, two mugs broken; new ones needed by Monday.
Translate: El envío llegó el viernes. Dos tazas estaban rotas, por lo que el cliente quiere nuevas por lunes.
Extract  : Monday
Classify : Complaint
```

### Step 4 – Without your data and with your data

> **Concept.** The model was trained on public text. It knows nothing about your orders. Your application must **look up** the facts and put them in the prompt.

**Create:** `YourData.cs`

```csharp
using Microsoft.Extensions.AI;

public static class YourData
{
    // Stands in for a database, so that the lab needs no server.
    private static readonly Dictionary<string, string> Orders = new()
    {
        ["ORD-1001"] = "status: shipped, total: 32.08, arrives: Friday",
        ["ORD-1002"] = "status: waiting for payment, total: 12.50"
    };

    public static async Task RunAsync()
    {
        IChatClient client = HelloModel.CreateClient();
        ChatOptions options = new() { Temperature = 0 };

        ChatResponse without = await client.GetResponseAsync("When does order ORD-1001 arrive? Answer in one short sentence.", options);
        Console.WriteLine($"WITHOUT data : {without.Text.Trim()}\n");

        foreach (string id in new[] { "ORD-1001", "ORD-1002", "ORD-9999" })
        {
            if (!Orders.TryGetValue(id, out string? facts))
            {
                Console.WriteLine($"{id}: not found, so the model is not called");
                continue;
            }
            ChatResponse with = await client.GetResponseAsync(
                $"Tell the customer in one short sentence how their order is doing. Use only these facts.\nOrder {id}: {facts}", options);
            Console.WriteLine($"{id}: {with.Text.Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await YourData.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
WITHOUT data : I don't have real-time information, so I can't tell when order ORD-1001 arrives. Check with your account for the latest update.

ORD-1001: Your order ORD-1001 has been shipped and is expected to arrive by Friday.
ORD-1002: Your order ORD-1002 is waiting for payment and the total amount is 12.50.
ORD-9999: not found, so the model is not called
```

**What changed?** Without data, the model cannot know the arrival day. With data, each answer matches its order. For `ORD-9999`, normal C# code gives the answer: if there are no facts, do not ask a model to write about them.

### Step 5 – Bad input

**Create:** `SafeInput.cs`

```csharp
using Microsoft.Extensions.AI;

public static class SafeInput
{
    private static async Task<string> AskAsync(IChatClient client, string? question)
    {
        if (string.IsNullOrWhiteSpace(question)) return "Please type a question.";
        if (question.Length > 500) return $"Your question has {question.Length} characters. The limit is 500.";
        try
        {
            ChatResponse r = await client.GetResponseAsync(question, new ChatOptions { Temperature = 0, MaxOutputTokens = 1000 });
            return r.Text.Trim();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"  (log for the developer: {ex.GetType().Name})");
            return "The assistant is not available. Please try again later.";
        }
    }

    public static async Task RunAsync()
    {
        IChatClient client = HelloModel.CreateClient();
        Console.WriteLine("normal   : " + await AskAsync(client, "What is 2 + 3? Reply with the number only."));
        Console.WriteLine("empty    : " + await AskAsync(client, "   "));
        Console.WriteLine("too long : " + await AskAsync(client, new string('x', 2000)));

        IChatClient broken = new OpenAI.OpenAIClient(new System.ClientModel.ApiKeyCredential("x"),
            new OpenAI.OpenAIClientOptions { Endpoint = new Uri("http://localhost:9/v1") }).GetChatClient("x").AsIChatClient();
        Console.WriteLine("no server: " + await AskAsync(broken, "Hello?"));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await SafeInput.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
normal   : 5
empty    : Please type a question.
too long : Your question has 2000 characters. The limit is 500.
  (log for the developer: AggregateException)
no server: The assistant is not available. Please try again later.
```

Checks in C# are free. Only the first question used tokens. The user sees a friendly sentence, and the technical detail goes to the log.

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

if (only is "all" or "1") await HelloModel.RunAsync();
if (only is "all" or "2") await ManyFeatures.RunAsync();
if (only is "all" or "3") await YourData.RunAsync();
if (only is "all" or "4") await SafeInput.RunAsync();
```

## 6. Expected Output

| Part | The idea |
|---|---|
| 1 | Connect, ask, use the reply |
| 2 | The prompt is the feature |
| 3 | No data in the prompt means no real answer |
| 4 | Check the input before the call, and catch errors after it |

## 7. Verification

1. Part 2 prints four different kinds of results from the same text.
2. Part 3 mentions Friday for `ORD-1001` only when the facts are supplied.
3. Part 4 calls the model once for four inputs.
4. **Try it.** Add a fifth feature to part 2: "Write a polite reply". How many lines of C# did you change?
5. **Try it.** Add order `ORD-1003` with your own facts.

**Key takeaways**

- An AI application is normal C# plus a model call.
- You bring the facts and the checks. The model brings the language.

Next: [Lab 02 – Integrating OpenAI with ASP.NET Core](02-Integrating-OpenAI-With-ASPNETCore.md)
