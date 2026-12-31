# Lab 06 – Implementing IChatClient

## 1. Context

Usually you **use** an `IChatClient` that a library gives you. In this lab you **write your own**. There are two reasons to do that:

1. **A new source of answers**: a fake for tests, or a model without a .NET library. You implement the whole interface.
2. **Extra behaviour around an existing client**: hide private data, count calls, block topics. You write a **wrapper**.

> **Concept – the interface is small.** `IChatClient` has only two important methods: `GetResponseAsync` (the full answer at once) and `GetStreamingResponseAsync` (the answer piece by piece). `GetService` and `Dispose` are housekeeping.

> **Concept – `DelegatingChatClient`.** *To delegate* means to hand the work to somebody else. This base class forwards everything to an inner client. You override only what you want to change. It is like a receptionist who forwards every letter and blacks out the credit card numbers first.

## 2. Goal

- Implement `IChatClient` from the beginning.
- Write a wrapper that hides private data before it leaves your application.
- Write a wrapper that blocks a request without calling the model.
- See why the order of wrappers matters.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

We use our own clients instead of a real model, so you can see exactly what each one receives.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab06
cd C:\LearnPath\Module06\Lab06
dotnet new console -n OwnChatClient -f net10.0
cd OwnChatClient
dotnet add package Microsoft.Extensions.AI --version 11.1.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

### Step 2 – A complete client in one file

This client answers from a list. It also prints what it **received**, which makes the next steps visible.

**Create:** `FaqClient.cs`

```csharp
using System.Runtime.CompilerServices;
using Microsoft.Extensions.AI;

public sealed class FaqClient : IChatClient
{
    private readonly Dictionary<string, string> _answers = new(StringComparer.OrdinalIgnoreCase)
    {
        ["open"] = "We are open from 9 to 18.",
        ["price"] = "Masala tea costs 12.50."
    };

    public bool ShowInput { get; init; }

    // The full answer at once.
    public Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
    {
        string question = messages.Last(m => m.Role == ChatRole.User).Text;
        if (ShowInput) Console.WriteLine($"     model received: {question}");

        string answer = _answers.FirstOrDefault(a => question.Contains(a.Key, StringComparison.OrdinalIgnoreCase)).Value
            ?? "Sorry, I do not know that.";
        return Task.FromResult(new ChatResponse(new ChatMessage(ChatRole.Assistant, answer)) { FinishReason = ChatFinishReason.Stop });
    }

    // The same answer, word by word.
    public async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null,
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        ChatResponse full = await GetResponseAsync(messages, options, cancellationToken);
        foreach (string word in full.Text.Split(' '))
            yield return new ChatResponseUpdate(ChatRole.Assistant, word + " ");
    }

    public object? GetService(Type serviceType, object? serviceKey = null) =>
        serviceKey is null && serviceType.IsInstanceOfType(this) ? this : null;

    public void Dispose() { }
}

public static class UseFaq
{
    public static async Task RunAsync()
    {
        IChatClient client = new FaqClient();
        foreach (string question in new[] { "When are you open?", "What is the PRICE of tea?", "Do you like music?" })
            Console.WriteLine($"{question} -> {(await client.GetResponseAsync(question)).Text}");

        Console.Write("Streaming: ");
        await foreach (ChatResponseUpdate piece in client.GetStreamingResponseAsync("When are you open?"))
            Console.Write($"[{piece.Text}]");
        Console.WriteLine();
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await UseFaq.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
When are you open? -> We are open from 9 to 18.
What is the PRICE of tea? -> Masala tea costs 12.50.
Do you like music? -> Sorry, I do not know that.
Streaming: [We ][are ][open ][from ][9 ][to ][18. ]
```

Any code that accepts an `IChatClient` now also accepts `FaqClient`.

### Step 3 – A wrapper that hides private data

> **Concept.** Text sent to a hosted model leaves your company. A wrapper is a good place to remove private data, because **no call can forget it**.

**Create:** `HidePrivateData.cs`

```csharp
using System.Text.RegularExpressions;
using Microsoft.Extensions.AI;

public sealed partial class HidePrivateData(IChatClient inner) : DelegatingChatClient(inner)
{
    public static string Clean(string text) =>
        CardNumber().Replace(Email().Replace(text, "[email]"), "[card]");

    private static IEnumerable<ChatMessage> CleanAll(IEnumerable<ChatMessage> messages) =>
        messages.Select(m => new ChatMessage(m.Role, Clean(m.Text)));       // this lab uses text messages only

    public override Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default) =>
        base.GetResponseAsync(CleanAll(messages), options, cancellationToken);

    // Do not forget streaming, or private data leaks there.
    public override IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default) =>
        base.GetStreamingResponseAsync(CleanAll(messages), options, cancellationToken);

    [GeneratedRegex(@"[\w.+-]+@[\w-]+\.[\w.]+")] private static partial Regex Email();
    [GeneratedRegex(@"\b(?:\d[ -]?){13,16}\b")] private static partial Regex CardNumber();
}

public static class UseHide
{
    public static async Task RunAsync()
    {
        const string question = "What is the price? Write to asha@example.com, my card is 4111 1111 1111 1111.";
        Console.WriteLine("WITHOUT the wrapper");
        await new FaqClient { ShowInput = true }.GetResponseAsync(question);

        Console.WriteLine("WITH the wrapper");
        IChatClient safe = new HidePrivateData(new FaqClient { ShowInput = true });
        Console.WriteLine("     answer: " + (await safe.GetResponseAsync(question)).Text);
        await safe.GetResponseAsync("What is the price of 12 boxes from order ORD-1001?");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await UseHide.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
WITHOUT the wrapper
     model received: What is the price? Write to asha@example.com, my card is 4111 1111 1111 1111.
WITH the wrapper
     model received: What is the price? Write to [email], my card is [card].
     answer: Masala tea costs 12.50.
     model received: What is the price of 12 boxes from order ORD-1001?
```

**Read the output.** With the wrapper, the model never sees the address or the card number, and the answer is still correct. The last line shows a normal question passing unchanged: short numbers are not mistaken for a card. Patterns find *common* formats only. Names, for example, need better tools.

### Step 4 – A wrapper that answers by itself

> **Concept.** A wrapper does not have to call the inner client. If it already knows the answer, it can return it directly. This saves a model call.

**Create:** `BlockTopics.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed class BlockTopics(IChatClient inner, params string[] topics) : DelegatingChatClient(inner)
{
    public override Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
    {
        string question = messages.LastOrDefault(m => m.Role == ChatRole.User)?.Text ?? "";
        string? topic = topics.FirstOrDefault(t => question.Contains(t, StringComparison.OrdinalIgnoreCase));
        return topic is null
            ? base.GetResponseAsync(messages, options, cancellationToken)
            : Task.FromResult(new ChatResponse(new ChatMessage(ChatRole.Assistant, $"I cannot help with {topic}. Please ask a colleague.")));
    }
}

public static class UseBlock
{
    public static async Task RunAsync()
    {
        IChatClient client = new BlockTopics(new FaqClient { ShowInput = true }, "medical", "legal");
        foreach (string question in new[] { "When are you open?", "Can you give me legal advice?" })
            {
            Console.WriteLine(question);
            Console.WriteLine($"     answer: {(await client.GetResponseAsync(question)).Text}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await UseBlock.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
When are you open?
     model received: When are you open?
     answer: We are open from 9 to 18.
Can you give me legal advice?
     answer: I cannot help with legal. Please ask a colleague.
```

For the second question there is no "model received" line. The model was not called.

> This wrapper overrides only `GetResponseAsync`. A streaming call would pass unchecked. In a real project, override **both** methods, as in Step 3.

### Step 5 – The order matters

**Create:** `WrapperOrder.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed class LogQuestions(IChatClient inner) : DelegatingChatClient(inner)
{
    public override Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
    {
        Console.WriteLine($"     log file: {messages.Last().Text}");
        return base.GetResponseAsync(messages, options, cancellationToken);
    }
}

public static class WrapperOrder
{
    public static async Task RunAsync()
    {
        const string question = "What is the price? My address is asha@example.com";

        Console.WriteLine("log first, then hide");
        IChatClient wrong = new ChatClientBuilder(new FaqClient())
            .Use(inner => new LogQuestions(inner))        // first added = outermost = runs first
            .Use(inner => new HidePrivateData(inner))
            .Build();
        await wrong.GetResponseAsync(question);

        Console.WriteLine("hide first, then log");
        IChatClient right = new ChatClientBuilder(new FaqClient())
            .Use(inner => new HidePrivateData(inner))
            .Use(inner => new LogQuestions(inner))
            .Build();
        await right.GetResponseAsync(question);
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WrapperOrder.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
log first, then hide
     log file: What is the price? My address is asha@example.com
hide first, then log
     log file: What is the price? My address is [email]
```

**Read the output.** Both versions contain the same two wrappers. In the first one the address ends up in the log file. The wrapper that you add **first** runs **first**.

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

if (only is "all" or "1") await UseFaq.RunAsync();
if (only is "all" or "2") await UseHide.RunAsync();
if (only is "all" or "3") await UseBlock.RunAsync();
if (only is "all" or "4") await WrapperOrder.RunAsync();
```

## 6. Expected Output

No model is called, so your output should match exactly.

| You want to | Write |
|---|---|
| Provide answers from a new source | A class that implements `IChatClient` |
| Change the request or the response | A `DelegatingChatClient` that calls `base` |
| Answer without the model | A `DelegatingChatClient` that does not call `base` |

## 7. Verification

1. Part 2: the model receives `[email]` and `[card]`.
2. Part 3: the blocked question never reaches the model.
3. Part 4: only one of the two orders keeps the address out of the log.
4. **Try it.** Write a wrapper `AddSignature` that adds "– Your tea shop" to each answer. This one changes the **response**.
5. **Try it.** Call `GetStreamingResponseAsync` on the client of part 3 with the legal question. What happens? Fix it.

**Key takeaways**

- `IChatClient` is small enough to implement yourself.
- Use `DelegatingChatClient` for rules that every call must follow.
- Think about the order, and handle streaming too.

Next: [Lab 07 – Implementing IEmbeddingGenerator](07-Implementing-IEmbeddingGenerator.md)
