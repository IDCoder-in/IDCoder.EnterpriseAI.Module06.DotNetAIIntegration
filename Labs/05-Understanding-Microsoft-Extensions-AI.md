# Lab 05 – Understanding Microsoft.Extensions.AI

## 1. Context

Every AI provider has its own library with its own class names. If you use them directly, changing the provider means changing your whole application.

**Microsoft.Extensions.AI** (short: **MEAI**) defines common types for all of them.

> **Concept – a power socket.** Your lamp does not care whether the electricity comes from the sun, wind or gas. It needs a standard socket. `IChatClient` is that socket for chat models.

| Type | What it is |
|---|---|
| `IChatClient` | The socket: send messages, get a response |
| `ChatMessage` + `ChatRole` | One message, and who said it |
| `ChatOptions` | Settings: temperature, max tokens, tools |
| `ChatResponse` | The reply, with usage and finish reason |
| `ChatClientBuilder` | Adds extra behaviour around a client (**middleware**) |

It plays the same role for AI that `ILogger` plays for logging.

## 2. Goal

- See one method work with completely different clients.
- Use roles, options and the parts of a response.
- Add caching without changing the calling code, and measure the effect.
- Set default options in one place.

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
mkdir C:\LearnPath\Module06\Lab05
cd C:\LearnPath\Module06\Lab05
dotnet new console -n MeaiBasics -f net10.0
cd MeaiBasics
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Extensions.Caching.Memory --version 10.0.1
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

### Step 2 – Without and with the common interface

**Create:** `OneInterface.cs`

```csharp
using Microsoft.Extensions.AI;

// A client that is not AI at all. It always gives the same answer.
public sealed class FixedClient(string answer) : IChatClient
{
    public Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default) =>
        Task.FromResult(new ChatResponse(new ChatMessage(ChatRole.Assistant, answer)));

    public async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null,
        [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        await Task.CompletedTask;
        yield return new ChatResponseUpdate(ChatRole.Assistant, answer);
    }

    public object? GetService(Type serviceType, object? serviceKey = null) => null;
    public void Dispose() { }
}

public static class OneInterface
{
    // WITHOUT the interface you would need: SloganWithOpenAi, SloganWithAzure, SloganWithOllama ...
    // WITH the interface, one method is enough:
    private static async Task<string> SloganAsync(IChatClient client, string product) =>
        (await client.GetResponseAsync($"Write a slogan of at most 6 words for {product}. Reply with the slogan only.",
            new ChatOptions { Temperature = 0 })).Text.Trim();

    public static async Task RunAsync()
    {
        Console.WriteLine($"{Ai.Provider,-7}: {await SloganAsync(Ai.Chat, "masala tea")}");
        Console.WriteLine($"{"Fixed",-7}: {await SloganAsync(new FixedClient("Tea. Now."), "masala tea")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await OneInterface.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Ollama : Spice Up Your Day
Fixed  : Tea. Now.
```

`SloganAsync` does not know that the second client is not AI. This is very useful for tests: they run fast, free and offline.

### Step 3 – Messages, options and the response

**Create:** `Anatomy.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Anatomy
{
    public static async Task RunAsync()
    {
        List<ChatMessage> messages =
        [
            new(ChatRole.System, "You answer in exactly one short sentence."),   // rules from the developer
            new(ChatRole.User, "Which country is famous for matcha?"),           // the user
            new(ChatRole.Assistant, "Japan is famous for matcha."),              // what the model said before
            new(ChatRole.User, "And for Darjeeling?")                            // only clear with the history
        ];

        ChatResponse r = await Ai.Chat.GetResponseAsync(messages, Ai.Options(maxTokens: 60));
        Console.WriteLine($"Text          : {r.Text.Trim()}");
        Console.WriteLine($"Role          : {r.Messages[^1].Role}");
        Console.WriteLine($"Model         : {r.ModelId}");
        Console.WriteLine($"Finish reason : {r.FinishReason}");
        Console.WriteLine($"Tokens        : {r.Usage?.InputTokenCount} in, {r.Usage?.OutputTokenCount} out");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Anatomy.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Text          : Darjeeling is famous for Darjeeling tea.
Role          : assistant
Model         : qwen2.5:3b
Finish reason : stop
Tokens        : 52 in, 12 out
```

"And for Darjeeling?" makes sense only because the earlier messages were sent too. The other fields are the same for each provider, so logging and cost control can be written once.

### Step 4 – Middleware: add behaviour without touching the caller

> **Concept.** **Middleware** is a wrapper around the client, like the layers of an onion. The request passes through each layer on the way in, and the response on the way out.
>
> ```text
> your code ─▶ [cache] ─▶ [logging] ─▶ [real client] ─▶ model
> ```

**Create:** `WithCache.cs`

```csharp
using System.Diagnostics;
using Microsoft.Extensions.AI;
using Microsoft.Extensions.Caching.Distributed;
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Options;

public static class WithCache
{
    private static async Task AskTwiceAsync(string label, IChatClient client)
    {
        foreach (string question in new[] { "What is oolong tea? One short sentence.", "What is oolong tea? One short sentence.", "What is oolong tea? One  short sentence." })
        {
            Stopwatch watch = Stopwatch.StartNew();
            await client.GetResponseAsync(question, Ai.Options(maxTokens: 60));
            Console.WriteLine($"{label}: {watch.Elapsed.TotalSeconds,5:0.00} s");
        }
    }

    public static async Task RunAsync()
    {
        await AskTwiceAsync("no cache  ", Ai.Chat);

        IDistributedCache memory = new MemoryDistributedCache(Options.Create(new MemoryDistributedCacheOptions()));
        IChatClient cached = new ChatClientBuilder(Ai.Chat)
            .UseDistributedCache(memory)          // one line adds the feature
            .Build();
        await AskTwiceAsync("with cache", cached);
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await WithCache.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
no cache  :  6.09 s
no cache  :  5.26 s
no cache  :  9.48 s
with cache: 12.88 s
with cache:  0.02 s
with cache:  3.98 s
```

**Read the output.** With the cache, the second identical question takes almost no time and costs nothing. The third question has **one extra space**, so it is a different text and is sent to the model again. Such a cache recognises identical requests only, not similar ones.

> Do not cache answers that contain personal data in a cache shared by all users.

### Step 5 – Default options in one place

**Create:** `Defaults.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Defaults
{
    public static async Task RunAsync()
    {
        IChatClient shortAnswers = new ChatClientBuilder(Ai.Chat)
            .ConfigureOptions(o =>
            {
                o.Temperature ??= 0;                       // only if the caller did not choose
                o.MaxOutputTokens ??= Ai.Options(maxTokens: 12).MaxOutputTokens;
            })
            .Build();

        const string question = "Explain what green tea is.";
        ChatResponse normal = await shortAnswers.GetResponseAsync(question);
        ChatResponse special = await shortAnswers.GetResponseAsync(question, Ai.Options(maxTokens: 30));
        Console.WriteLine($"default (12)  : {normal.Usage?.OutputTokenCount} tokens, {normal.FinishReason}");
        Console.WriteLine($"caller set 30 : {special.Usage?.OutputTokenCount} tokens, {special.FinishReason}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Defaults.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
default (12)  : 12 tokens, length
caller set 30 : 30 tokens, length
```

The `??=` means "only if it is still empty", so a caller can still choose a different value. Without this central place, each call in the application must repeat the settings, and one of them will be forgotten.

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

if (only is "all" or "1") await OneInterface.RunAsync();
if (only is "all" or "2") await Anatomy.RunAsync();
if (only is "all" or "3") await WithCache.RunAsync();
if (only is "all" or "4") await Defaults.RunAsync();
```

## 6. Expected Output

| | Provider library only | With MEAI |
|---|---|---|
| Change the provider | Change every call | Change one line |
| Test without a model | Difficult | Use a fake `IChatClient` |
| Cache, log, limit | Write it in each place | Add one wrapper |

## 7. Verification

1. Part 1: the same method produces two slogans.
2. Part 3: with the cache, only the second call is nearly instant.
3. **Try it.** In part 2, remove the first two history messages (user and assistant). What does the model answer to "And for Darjeeling?"
4. **Try it.** In part 3, change the temperature for the second call. Is the cache still used?
5. **Think.** Which class in your own project would you like to test with `FixedClient`?

**Key takeaways**

- Write your code against `IChatClient`, not against a provider.
- Middleware adds features around the client and leaves the calling code alone.

Next: [Lab 06 – Implementing IChatClient](06-Implementing-IChatClient.md)
