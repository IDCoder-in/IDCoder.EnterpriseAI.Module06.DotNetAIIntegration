# Lab 08 – Creating a Provider-Independent AI Service

## 1. Context

`IChatClient` hides *which provider* you use. But if every page of your application writes its own prompt, you still have AI details everywhere. A **provider-independent AI service** goes one step further and hides *that there is a prompt at all*.

> **Concept – a restaurant menu.** A guest orders "tomato soup". They do not write a recipe, and they do not choose the stove. `ITextSummarizer.SummarizeAsync(text)` is the dish on the menu. The prompt is the recipe, and the provider is the stove. Both can change in the kitchen, and the guest does not notice.

```text
Page / controller ─▶ ITextSummarizer ─▶ prompt + checks ─▶ IChatClient ─▶ provider
   knows only this ───┘                  hidden from here on
```

## 2. Goal

- See the problems of AI code spread over an application.
- Create a small service with a business name.
- Replace the implementation without changing the caller.
- Hide provider errors behind one clear error.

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
mkdir C:\LearnPath\Module06\Lab08
cd C:\LearnPath\Module06\Lab08
dotnet new console -n IndependentService -f net10.0
cd IndependentService
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Extensions.DependencyInjection --version 10.0.1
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

### Step 2 – Without a service

**Create:** `WithoutService.cs`

```csharp
public static class WithoutService
{
    public const string Note = "The customer called at 9. Two of the three mugs were broken on arrival. " +
        "She has photos. She does not want her money back, she wants two new mugs before Friday because of a party.";

    // Two pages of the application, written by two developers.
    private static async Task<string> TicketPageAsync(string text) => await Ai.AskAsync("summarise: " + text);
    private static async Task<string> EmailPageAsync(string text) => await Ai.AskAsync("Please give me a short summary.\n" + text);

    public static async Task RunAsync()
    {
        Console.WriteLine($"Ticket page: {await TicketPageAsync(Note)}\n");
        Console.WriteLine($"Email page : {await EmailPageAsync(Note)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await WithoutService.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Ticket page: A customer called at 9 AM and reported that two out of three mugs were broken upon arrival. She has photos to support her claim. She does not want her money refunded; instead, she requests two new mugs to be delivered by Friday, as she needs them for a party.

Email page : The customer called at 9 AM and reported that two out of the three mugs she received were broken upon arrival. She has photos to support her claim. She does not want a refund but requests two new mugs to be sent to her before Friday, as she needs them for a party.
```

It works, but the "same" feature has two prompts and gives two different texts. Neither is really short, because nobody defined what "short" means. To improve the prompt you must find every copy. Neither page can be tested without a model.

### Step 3 – A service with a business name

> **Concept.** Name the interface after **what the business wants**, not after the technique. The parameters and the result are plain C# types. There is no `ChatResponse` and no `temperature` in it.

**Create:** `Summarizer.cs`

```csharp
using Microsoft.Extensions.AI;

public interface ITextSummarizer
{
    Task<string> SummarizeAsync(string text, int maxWords, CancellationToken cancellationToken = default);
}

public sealed class SummaryUnavailableException(string message, Exception? inner = null) : Exception(message, inner);

public sealed class AiSummarizer(IChatClient chat) : ITextSummarizer
{
    public async Task<string> SummarizeAsync(string text, int maxWords, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(text)) return "";
        if (text.Split(' ').Length <= maxWords) return text;       // already short: no model call needed
        try
        {
            ChatResponse r = await chat.GetResponseAsync(
                $"Summarize the text in one sentence of at most {maxWords} words. Use only facts from the text.\n\nText: {text}",
                Ai.Options(maxTokens: 100), cancellationToken);
            return r.Text.Trim();
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            throw new SummaryUnavailableException("The summary is not available at the moment.", ex);
        }
    }
}

public static class WithService
{
    public static async Task RunAsync()
    {
        ITextSummarizer summarizer = new AiSummarizer(Ai.Chat);
        Console.WriteLine("15 words   : " + await summarizer.SummarizeAsync(WithoutService.Note, 15));
        Console.WriteLine("8 words    : " + await summarizer.SummarizeAsync(WithoutService.Note, 8));
        Console.WriteLine("short text : " + await summarizer.SummarizeAsync("Two mugs were broken.", 15));
        Console.WriteLine("empty text : '" + await summarizer.SummarizeAsync("", 15) + "'");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await WithService.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
15 words   : Customer wants two new mugs by Friday due to broken items and a party, but only wants refund for one.
8 words    : Customer wants new mugs by Friday due to broken items and party.
short text : Two mugs were broken.
empty text : ''
```

**What changed?** The caller writes `SummarizeAsync(text, 15)`. The prompt exists once, and simple cases do not cost a model call.

Now read the two summaries critically. Count the words: a model treats a word limit as a goal, not as a law. In our run the first summary also says that she "only wants refund for one". That is **wrong**, because the note says that she does *not* want her money back. The small model invented it, although the prompt says "use only facts". So a summary that matters needs a check (Module 07, Labs 06 and 10). With the service, you can add this check in **one** place.

### Step 4 – Replace the implementation

> **Concept.** The caller depends on the interface. **Dependency injection** decides which class is behind it.

**Create:** `Replace.cs`

```csharp
using Microsoft.Extensions.DependencyInjection;

// No AI: the first words of the text. Free, instant and always the same.
public sealed class FirstWordsSummarizer : ITextSummarizer
{
    public Task<string> SummarizeAsync(string text, int maxWords, CancellationToken cancellationToken = default) =>
        Task.FromResult(string.Join(' ', text.Split(' ', StringSplitOptions.RemoveEmptyEntries).Take(maxWords)) + " ...");
}

// The caller. It never changes in this step.
public sealed class TicketPage(ITextSummarizer summarizer)
{
    public async Task<string> ShowAsync(string text) => $"Ticket: {await summarizer.SummarizeAsync(text, 12)}";
}

public static class Replace
{
    public static async Task RunAsync()
    {
        foreach (bool useAi in new[] { true, false })
        {
            ServiceCollection services = new();
            services.AddSingleton<TicketPage>();
            if (useAi) services.AddSingleton<ITextSummarizer>(new AiSummarizer(Ai.Chat));
            else services.AddSingleton<ITextSummarizer, FirstWordsSummarizer>();

            TicketPage page = services.BuildServiceProvider().GetRequiredService<TicketPage>();
            Console.WriteLine($"{(useAi ? "AI     " : "no AI  ")} {await page.ShowAsync(WithoutService.Note)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Replace.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
AI      Ticket: Customer wants two new mugs by Friday due to broken items and party.
no AI   Ticket: The customer called at 9. Two of the three mugs were broken ...
```

`TicketPage` is the same class in both runs. The version without AI misses the wish for new mugs, but it is useful for tests, and as an emergency replacement when the model is not available.

### Step 5 – Hide provider errors

> **Concept – leaky abstraction.** If the caller must catch `ClientResultException` from the OpenAI library, it depends on OpenAI again. The service translates each technical error into **one** business error.

**Create:** `HideErrors.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class HideErrors
{
    public static async Task RunAsync()
    {
        IChatClient broken = new OpenAIClient(new ApiKeyCredential("x"), new OpenAIClientOptions { Endpoint = new Uri("http://localhost:9/v1") })
            .GetChatClient("x").AsIChatClient();

        try { await broken.GetResponseAsync("Hi"); }
        catch (Exception ex) { Console.WriteLine($"WITHOUT the service: {ex.GetType().Name}"); }

        try { await new AiSummarizer(broken).SummarizeAsync(WithoutService.Note, 10); }
        catch (SummaryUnavailableException ex)
        {
            Console.WriteLine($"WITH the service   : {ex.Message}");
            Console.WriteLine($"  for the log      : {ex.InnerException!.GetType().Name}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await HideErrors.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
WITHOUT the service: AggregateException
WITH the service   : The summary is not available at the moment.
  for the log      : AggregateException
```

The page can show the message directly. The original error is still available for the log as `InnerException`.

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

if (only is "all" or "1") await WithoutService.RunAsync();
if (only is "all" or "2") await WithService.RunAsync();
if (only is "all" or "3") await Replace.RunAsync();
if (only is "all" or "4") await HideErrors.RunAsync();
```

## 6. Expected Output

| | AI code in each page | Service |
|---|---|---|
| Prompt | Many copies | One place |
| New provider | Change each page | Change the registration |
| Test | Needs a model | Use a simple replacement |
| Error | Library-specific | One business error |

## 7. Verification

1. Part 2: the short and the empty text come back without a model call.
2. Part 3: two results, one `TicketPage` class.
3. Part 4: the caller sees no OpenAI type.
4. **Try it.** Write `ITranslator` with an AI version and a small dictionary version ("tea" → "té").
5. **Think.** Should `SummarizeAsync` have a parameter `temperature`? (No. It is a recipe detail. The caller should not know that a model exists.)

**Key takeaways**

- Give AI features business names and plain C# types.
- Keep prompt, checks and error handling in the service.
- One interface allows an AI version, a simple version and a test version.

Next: [Lab 09 – Implementing Streaming AI Responses](09-Implementing-Streaming-AI-Responses.md)
