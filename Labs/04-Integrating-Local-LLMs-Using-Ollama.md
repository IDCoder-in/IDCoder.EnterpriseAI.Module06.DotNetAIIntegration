# Lab 04 – Integrating Local LLMs Using Ollama

## 1. Context

**Ollama** runs open models on your own computer. In .NET you can connect to it in two ways, and both give you an `IChatClient`:

| | OpenAI SDK with a local address | `OllamaSharp` package |
|---|---|---|
| Talks to | Ollama's OpenAI-compatible API | Ollama's native API |
| Good for | Code that must also run on OpenAI or Groq | Applications made for local models |
| List, download and check models | No | Yes |
| Ollama-only settings such as `num_ctx` | No | Yes |

> **Concept – `num_ctx`.** This is the size of the context window that Ollama reserves in memory. It can be much **smaller** than what the model supports. If your prompt is longer, Ollama does **not** report an error. It silently drops text, and the answer is wrong. You will see this happen.

## 2. Goal

- Connect in both ways and get the same interface.
- Check at startup that the server and the model are ready.
- See how a context window that is too small produces wrong answers.
- Use different local models for different tasks.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
docker exec learnpath-ollama ollama pull llama3.2:1b
```

This lab stands alone and needs no API key.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab04
cd C:\LearnPath\Module06\Lab04
dotnet new console -n OllamaInDotNet -f net10.0
cd OllamaInDotNet
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package OllamaSharp --version 5.5.7
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

### Step 2 – Two ways to connect

**Create:** `TwoWays.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OllamaSharp;
using OpenAI;

public static class TwoWays
{
    public static IChatClient ViaOpenAiSdk(string model) => new OpenAIClient(
            new ApiKeyCredential("ollama"),      // required by the SDK, ignored by Ollama
            new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1"), NetworkTimeout = TimeSpan.FromMinutes(3) })
        .GetChatClient(model).AsIChatClient();

    public static IChatClient ViaOllamaSharp(string model) => new OllamaApiClient(
        new HttpClient { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(3) }, model);

    public static async Task RunAsync()
    {
        foreach (var (name, client) in new[]
        {
            ("OpenAI SDK ", ViaOpenAiSdk("qwen2.5:3b")),
            ("OllamaSharp", ViaOllamaSharp("qwen2.5:3b"))
        })
        {
            ChatResponse r = await client.GetResponseAsync(
                "Name one kind of tea. Reply with the name only.", new ChatOptions { Temperature = 0 });
            Console.WriteLine($"{name}: {r.Text.Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await TwoWays.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
OpenAI SDK : Green Tea
OllamaSharp: Green Tea
```

After the client is created, the code is identical. Both are an `IChatClient`.

### Step 3 – Check before you start

> **Concept – health check.** A local model has two extra problems that a hosted model does not have: the server may be stopped, and the model may not be downloaded. Check both once, and tell the user what to do.

**Create:** `ReadyCheck.cs`

```csharp
using OllamaSharp;

public static class ReadyCheck
{
    public static async Task<string> CheckAsync(string address, string model)
    {
        try
        {
            using HttpClient http = new() { BaseAddress = new Uri(address), Timeout = TimeSpan.FromSeconds(5) };
            OllamaApiClient ollama = new(http, model);
            var models = await ollama.ListLocalModelsAsync();
            return models.Any(m => m.Name == model)
                ? "READY"
                : $"MODEL MISSING. Run: ollama pull {model}";
        }
        catch (Exception)
        {
            return "SERVER STOPPED. Run: docker start learnpath-ollama";
        }
    }

    public static async Task RunAsync()
    {
        Console.WriteLine("everything fine  : " + await CheckAsync("http://localhost:11434", "qwen2.5:3b"));
        Console.WriteLine("model not pulled : " + await CheckAsync("http://localhost:11434", "big-model:70b"));
        Console.WriteLine("server not there : " + await CheckAsync("http://localhost:9", "qwen2.5:3b"));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await ReadyCheck.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
everything fine  : READY
model not pulled : MODEL MISSING. Run: ollama pull big-model:70b
server not there : SERVER STOPPED. Run: docker start learnpath-ollama
```

### Step 4 – The silent context problem

The important facts (a name and a favourite tea) are at the **start** of a long chat. We ask for it with a small and with a larger context window.

**Create:** `ContextSize.cs`

```csharp
using Microsoft.Extensions.AI;
using OllamaSharp;
using OllamaSharp.Models;

public static class ContextSize
{
    public static async Task RunAsync()
    {
        IChatClient client = TwoWays.ViaOllamaSharp("qwen2.5:3b");
        string filler = string.Concat(Enumerable.Range(1, 40).Select(i => $"Note {i}: the shelf was cleaned and checked. "));
        List<ChatMessage> messages =
        [
            new(ChatRole.User, "My name is Asha and my favourite tea is jasmine."),
            new(ChatRole.Assistant, "I will remember it."),
            new(ChatRole.User, filler),
            new(ChatRole.Assistant, "Thank you for the notes."),
            new(ChatRole.User, "What is my name, and what is my favourite tea? Answer in one short sentence.")
        ];

        foreach (int size in new[] { 512, 2048 })
        {
            ChatOptions options = new() { Temperature = 0, MaxOutputTokens = 40 };
            options.AddOllamaOption(OllamaOption.NumCtx, size);
            ChatResponse r = await client.GetResponseAsync(messages, options);
            Console.WriteLine($"num_ctx {size,4}: read {r.Usage?.InputTokenCount,4} tokens -> {r.Text.Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await ContextSize.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
num_ctx  512: read   58 tokens -> I'm sorry, but I don't have enough information. You'll need to provide your own answer for that question.
num_ctx 2048: read  562 tokens -> Your name is Asha and your favourite tea is jasmine.
```

**Read the output.** Look at the number of tokens read. With `512`, most of the conversation was dropped without any error, and the name was lost. With `2048`, everything fits. Notice that the small window does not fail. It simply answers as if you had never introduced yourself. A larger window needs more memory, so choose it for your real prompts and **watch the token count**.

### Step 5 – A model for each task

> **Concept.** Local models are free per call, so you can use a small fast one for easy tasks and a larger one for harder tasks. Always test whether the small one is good enough.

**Create:** `ModelPerTask.cs`

```csharp
using System.Diagnostics;
using Microsoft.Extensions.AI;

public static class ModelPerTask
{
    public static async Task RunAsync()
    {
        (string Task, string Prompt)[] tasks =
        [
            ("easy: write", "Write a friendly greeting for a tea shop in at most 8 words."),
            ("harder: classify", "Classify the ticket as OrderStatus, Product or Other. Reply with the label only.\nTicket: Do you sell green mugs?")
        ];
        foreach (var (task, prompt) in tasks)
        foreach (string model in new[] { "llama3.2:1b", "qwen2.5:3b" })
        {
            IChatClient client = TwoWays.ViaOllamaSharp(model);
            await client.GetResponseAsync("Hi", new ChatOptions { MaxOutputTokens = 1 });   // warm up, so that loading is not measured
            Stopwatch watch = Stopwatch.StartNew();
            ChatResponse r = await client.GetResponseAsync(prompt, new ChatOptions { Temperature = 0, MaxOutputTokens = 40 });
            Console.WriteLine($"{task,-17} {model,-12} {watch.Elapsed.TotalSeconds,4:0.0} s  {r.Text.Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await ModelPerTask.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
easy: write       llama3.2:1b   4.7 s  "Welcome to our cozy tea haven today."
easy: write       qwen2.5:3b   25.8 s  Welcome to our cozy tea shop!
harder: classify  llama3.2:1b  12.8 s  OrderStatus
harder: classify  qwen2.5:3b    9.2 s  Product
```

The correct label for the ticket is `Product`. Decide for each task whether the small model is good enough.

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

if (only is "all" or "1") await TwoWays.RunAsync();
if (only is "all" or "2") await ReadyCheck.RunAsync();
if (only is "all" or "3") await ContextSize.RunAsync();
if (only is "all" or "4") await ModelPerTask.RunAsync();
```

## 6. Expected Output

Times and wording depend on your computer and models. Part 2 should match exactly, and in part 3 the small window should read far fewer tokens than the large one.

## 7. Verification

1. Part 1 prints an answer from both libraries.
2. Part 2 prints three different states.
3. Part 3: only the large window knows the name and the tea.
4. **Try it.** In part 3, move the message with the name to the end, just before the question. Does `512` work now? Why?
5. **Try it.** Stop the container with `docker stop learnpath-ollama`, and run part 2. Start it again afterwards.

**Key takeaways**

- `OllamaSharp` gives you Ollama's own features. The OpenAI SDK gives you portable code. Both are an `IChatClient`.
- Check server and model at startup.
- A context window that is too small fails **silently**.

Next: [Lab 05 – Understanding Microsoft.Extensions.AI](05-Understanding-Microsoft-Extensions-AI.md)
