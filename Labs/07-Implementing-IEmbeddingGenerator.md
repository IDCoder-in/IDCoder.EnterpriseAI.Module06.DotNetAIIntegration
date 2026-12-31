# Lab 07 – Implementing IEmbeddingGenerator

## 1. Context

An **embedding** is a list of numbers that describes the meaning of a text. Texts with a similar meaning have similar numbers. This makes it possible to search by meaning.

`IEmbeddingGenerator<string, Embedding<float>>` is the common .NET interface for creating them. It looks complicated, but you can read it from left to right: *"takes a `string`, returns an `Embedding` made of `float` numbers"*.

> **Concept – `IChatClient` and `IEmbeddingGenerator` are sisters.** One returns **text**, the other **numbers**. Both hide the provider, and both can be wrapped to add features.

This lab is about using and implementing the **interface** in .NET. The idea of embeddings is explained in Module 05, Lab 13.

## 2. Goal

- Create embeddings through the interface.
- Compare single calls with a batch.
- Avoid paying twice for the same text with a wrapper.
- Write your own generator for tests.
- Prevent the mixing of two embedding models.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), or an OpenAI API key. Groq has no embedding model in this LearnPath

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab07
cd C:\LearnPath\Module06\Lab07
dotnet new console -n EmbeddingGenerators -f net10.0
cd EmbeddingGenerators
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

**Create:** `Embed.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Embed
{
    public static IEmbeddingGenerator<string, Embedding<float>> Generator { get; } = Create();

    public static async Task<float[]> TextAsync(string text) =>
        (await Generator.GenerateAsync(text)).Vector.ToArray();

    // 1.0 = same direction (same meaning), near 0 = unrelated.
    public static double Cosine(float[] a, float[] b)
    {
        double dot = 0, lengthA = 0, lengthB = 0;
        for (int i = 0; i < a.Length; i++)
        {
            dot += a[i] * b[i];
            lengthA += a[i] * a[i];
            lengthB += b[i] * b[i];
        }
        return dot / (Math.Sqrt(lengthA) * Math.Sqrt(lengthB));
    }

    private static IEmbeddingGenerator<string, Embedding<float>> Create()
    {
        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return new OpenAIClient(openAiKey)
                .GetEmbeddingClient("text-embedding-3-small").AsIEmbeddingGenerator();

        OpenAIClientOptions local = new() { Endpoint = new Uri("http://localhost:11434/v1") };
        return new OpenAIClient(new ApiKeyCredential("ollama"), local)
            .GetEmbeddingClient("nomic-embed-text").AsIEmbeddingGenerator();
    }
}
```

`Embed.cs` is plumbing. It picks an embedding provider (OpenAI, otherwise local Ollama) and offers `Embed.TextAsync(text)` and `Embed.Cosine(a, b)`.

### Step 2 – Use the interface

**Create:** `BasicUse.cs`

```csharp
using Microsoft.Extensions.AI;

public static class BasicUse
{
    public static async Task RunAsync()
    {
        IEmbeddingGenerator<string, Embedding<float>> generator = Embed.Generator;

        Embedding<float> tea = await generator.GenerateAsync("hot masala tea");
        Console.WriteLine($"Numbers  : {tea.Vector.Length}");
        Console.WriteLine($"First 3  : {string.Join(", ", tea.Vector.ToArray().Take(3).Select(n => n.ToString("0.000")))}");

        float[] query = tea.Vector.ToArray();
        foreach (string text in new[] { "a warm spiced drink", "a ceramic cup", "a tax form" })
            Console.WriteLine($"{Embed.Cosine(query, await Embed.TextAsync(text)):0.000}  {text}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await BasicUse.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Numbers  : 768
First 3  : 0.041, 0.036, -0.152
0.648  a warm spiced drink
0.479  a ceramic cup
0.311  a tax form
```

The score is highest for the text with the closest meaning, although it shares no word with "hot masala tea".

### Step 3 – One by one or as a batch

> **Concept.** Each call has a fixed cost: the trip over the network. A **batch** sends many texts in one trip. Imagine carrying your shopping home in one bag, instead of walking to the shop once for each item.

**Create:** `Batch.cs`

```csharp
using System.Diagnostics;
using Microsoft.Extensions.AI;

public static class Batch
{
    public static async Task RunAsync()
    {
        string[] texts = Enumerable.Range(1, 20).Select(i => $"Product {i}: tea number {i} from the north garden").ToArray();
        await Embed.Generator.GenerateAsync("warm up");

        Stopwatch watch = Stopwatch.StartNew();
        foreach (string text in texts) await Embed.Generator.GenerateAsync(text);
        Console.WriteLine($"20 calls with 1 text : {watch.ElapsedMilliseconds,5} ms");

        watch.Restart();
        GeneratedEmbeddings<Embedding<float>> all = await Embed.Generator.GenerateAsync(texts);
        Console.WriteLine($"1 call with 20 texts : {watch.ElapsedMilliseconds,5} ms, {all.Count} embeddings, {all.Usage?.InputTokenCount} tokens");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Batch.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
20 calls with 1 text :  1030 ms
1 call with 20 texts :   900 ms, 20 embeddings, 240 tokens
```

The results come back in the **same order** as the texts. On one computer the difference is small, because there is almost no trip. With a hosted provider it is much larger, because each trip crosses the internet. Providers limit the batch size, so split very long lists into groups, for example with `texts.Chunk(100)`.

### Step 4 – A wrapper that remembers

> **Concept.** The same text always has the same embedding. So calculate it once and store it. `DelegatingEmbeddingGenerator` forwards everything to an inner generator, and you change only what you need.

**Create:** `Remember.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed class RememberingGenerator(IEmbeddingGenerator<string, Embedding<float>> inner)
    : DelegatingEmbeddingGenerator<string, Embedding<float>>(inner)
{
    private readonly Dictionary<string, Embedding<float>> _known = [];
    public int Calculated { get; private set; }

    public override async Task<GeneratedEmbeddings<Embedding<float>>> GenerateAsync(
        IEnumerable<string> values, EmbeddingGenerationOptions? options = null, CancellationToken cancellationToken = default)
    {
        List<string> texts = values.ToList();
        List<string> missing = texts.Where(t => !_known.ContainsKey(t)).Distinct().ToList();
        if (missing.Count > 0)
        {
            var created = await base.GenerateAsync(missing, options, cancellationToken);
            for (int i = 0; i < missing.Count; i++) _known[missing[i]] = created[i];
            Calculated += missing.Count;
        }
        return new GeneratedEmbeddings<Embedding<float>>(texts.Select(t => _known[t]));
    }
}

public static class UseRemember
{
    public static async Task RunAsync()
    {
        RememberingGenerator generator = new(Embed.Generator);
        await generator.GenerateAsync(["tea", "mug", "tea"]);
        Console.WriteLine($"asked for 3 texts, calculated so far: {generator.Calculated}");
        await generator.GenerateAsync(["mug", "tea"]);
        Console.WriteLine($"asked for 2 more,  calculated so far: {generator.Calculated}");
        await generator.GenerateAsync(["spoon"]);
        Console.WriteLine($"asked for 1 more,  calculated so far: {generator.Calculated}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await UseRemember.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
asked for 3 texts, calculated so far: 2
asked for 2 more,  calculated so far: 2
asked for 1 more,  calculated so far: 3
```

Six texts were requested and only three were calculated. This simple version keeps everything in memory and is made for one user at a time. Real applications store embeddings in a vector database (Module 08).

### Step 5 – Your own generator, for tests

> **Concept.** Tests should be fast, free and always the same. A fake generator does not understand meaning, but it follows the same interface.

**Create:** `LetterGenerator.cs`

```csharp
using Microsoft.Extensions.AI;

// 26 numbers: how often each letter a-z appears. Not intelligent, but always the same.
public sealed class LetterGenerator : IEmbeddingGenerator<string, Embedding<float>>
{
    public Task<GeneratedEmbeddings<Embedding<float>>> GenerateAsync(
        IEnumerable<string> values, EmbeddingGenerationOptions? options = null, CancellationToken cancellationToken = default)
    {
        IEnumerable<Embedding<float>> result = values.Select(text =>
        {
            float[] counts = new float[26];
            foreach (char c in text.ToLowerInvariant())
                if (c is >= 'a' and <= 'z') counts[c - 'a']++;
            return new Embedding<float>(counts);
        });
        return Task.FromResult(new GeneratedEmbeddings<Embedding<float>>(result));
    }

    public object? GetService(Type serviceType, object? serviceKey = null) => null;
    public void Dispose() { }
}

public static class UseLetters
{
    // Business code: works with every generator.
    private static async Task<string> FindBestAsync(IEmbeddingGenerator<string, Embedding<float>> generator, string question, string[] pages)
    {
        float[] q = (await generator.GenerateAsync(question)).Vector.ToArray();
        var vectors = await generator.GenerateAsync(pages);
        return pages.Select((page, i) => (page, score: Embed.Cosine(q, vectors[i].Vector.ToArray()))).MaxBy(x => x.score).page;
    }

    public static async Task RunAsync()
    {
        string[] pages = ["Returns and money back", "Delivery times", "How to store tea"];
        foreach (string question in new[] { "Delivery time", "I want a refund" })
        {
            Console.WriteLine($"Q: {question}");
            Console.WriteLine($"   letters (fake): {await FindBestAsync(new LetterGenerator(), question, pages)}");
            Console.WriteLine($"   real model    : {await FindBestAsync(Embed.Generator, question, pages)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await UseLetters.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Q: Delivery time
   letters (fake): Delivery times
   real model    : Delivery times
Q: I want a refund
   letters (fake): Returns and money back
   real model    : Returns and money back
```

The fake compares **letters** and the real model compares **meaning**. Here the fake also found the correct pages, but only because the letters happen to be similar. Try a question like "My parcel is late" to see it fail. Use a fake to test *your code*, never to judge search *quality*.

### Step 6 – Never mix two models

**Create:** `NoMixing.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed record StoredVector(string Model, float[] Vector);

public static class NoMixing
{
    private static double Compare(StoredVector a, StoredVector b)
    {
        if (a.Model != b.Model)
            throw new InvalidOperationException($"Cannot compare '{a.Model}' with '{b.Model}'. Create the embeddings again with one model.");
        return Embed.Cosine(a.Vector, b.Vector);
    }

    public static async Task RunAsync()
    {
        float[] letters = (await new LetterGenerator().GenerateAsync("tea")).Vector.ToArray();
        float[] real = await Embed.TextAsync("tea");
        Console.WriteLine($"letters: {letters.Length} numbers, real model: {real.Length} numbers");
        Console.WriteLine($"same model : {Compare(new("real", real), new("real", real)):0.000}");
        try { Compare(new("real", real), new("letters", letters)); }
        catch (InvalidOperationException ex) { Console.WriteLine($"two models : {ex.Message}"); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await NoMixing.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
letters: 26 numbers, real model: 768 numbers
same model : 1.000
two models : Cannot compare 'real' with 'letters'. Create the embeddings again with one model.
```

Always store the **model name** next to the numbers. Two models can even have the same length, and then the comparison gives a meaningless score without any error.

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

if (only is "all" or "1") await BasicUse.RunAsync();
if (only is "all" or "2") await Batch.RunAsync();
if (only is "all" or "3") await UseRemember.RunAsync();
if (only is "all" or "4") await UseLetters.RunAsync();
if (only is "all" or "5") await NoMixing.RunAsync();
```

## 6. Expected Output

Scores and times depend on the model and computer. Parts 3 and 5 should show the same counts and messages.

| Technique | Saves |
|---|---|
| Batch | Network trips |
| Remembering | Repeated calculation and cost |
| Fake generator | Time and money in tests |
| Model name check | Hours of searching for strange results |

## 7. Verification

1. Part 1: "a warm spiced drink" has the highest score.
2. Part 3: six requested, three calculated.
3. Part 4: compare both answers for "I want a refund".
4. **Try it.** In part 3, ask for "Tea" with a capital T. Is it calculated again? Should it be?
5. **Try it.** Send 200 texts in part 2, in groups made with `Chunk(50)`.

**Key takeaways**

- `IEmbeddingGenerator` hides the provider, like `IChatClient` does.
- Batch, remember, and store the model name.

Next: [Lab 08 – Creating a Provider-Independent AI Service](08-Creating-Provider-Independent-AI-Service.md)
