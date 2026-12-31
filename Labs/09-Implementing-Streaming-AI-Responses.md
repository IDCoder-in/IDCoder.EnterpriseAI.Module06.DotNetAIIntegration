# Lab 09 – Implementing Streaming AI Responses

## 1. Context

A model writes one token after the other. You can wait until everything is finished, or show each piece as soon as it exists. The second way is called **streaming**.

> **Concept – watching a letter being typed.** Without streaming, you wait outside the door until the letter is complete. With streaming, you look over the writer's shoulder. The letter is not finished earlier, but you can **start reading** much earlier.

Two times matter:

- **Time to first token**: until the user sees something. Streaming makes this shorter.
- **Total time**: until the answer is complete. Streaming does **not** change this.

| Use streaming | Do not use streaming |
|---|---|
| A person reads the text live | A program needs the complete result (JSON) |
| Long answers | Very short answers, for example a label |
| The user may want to stop early | The text must be checked before anybody sees it |

## 2. Goal

- Measure the difference between both ways.
- Stop an answer in the middle.
- Rebuild the complete text and read the usage after streaming.
- Handle a connection that breaks in the middle.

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
mkdir C:\LearnPath\Module06\Lab09
cd C:\LearnPath\Module06\Lab09
dotnet new console -n StreamingLab -f net10.0
cd StreamingLab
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

### Step 2 – Without and with streaming

> **Concept – `await foreach`.** `GetStreamingResponseAsync` returns an `IAsyncEnumerable`: a list whose items arrive over time. `await foreach` runs once for each item as it arrives.

**Create:** `Compare.cs`

```csharp
using System.Diagnostics;
using Microsoft.Extensions.AI;

public static class Compare
{
    public static async Task RunAsync()
    {
        await Ai.AskAsync("Hi", maxTokens: 1);                       // warm up the model
        const string prompt = "Explain in three sentences how black tea is made.";

        Stopwatch watch = Stopwatch.StartNew();
        ChatResponse full = await Ai.Chat.GetResponseAsync(prompt, Ai.Options());
        Console.WriteLine($"WITHOUT: first text after {watch.Elapsed.TotalSeconds:0.0} s, complete after {watch.Elapsed.TotalSeconds:0.0} s\n");

        watch.Restart();
        double? first = null;
        int pieces = 0;
        await foreach (ChatResponseUpdate update in Ai.Chat.GetStreamingResponseAsync(prompt, Ai.Options()))
        {
            if (string.IsNullOrEmpty(update.Text)) continue;         // some updates carry no text
            first ??= watch.Elapsed.TotalSeconds;
            pieces++;
            Console.Write(update.Text);                              // show it immediately
        }
        Console.WriteLine($"\n\nWITH   : first text after {first:0.0} s, complete after {watch.Elapsed.TotalSeconds:0.0} s, {pieces} pieces");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Compare.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
WITHOUT: first text after 15.1 s, complete after 15.1 s

Black tea, also known as red tea, is made by withering tea leaves, which then undergo a process of oxidation, or fermentation, to develop its characteristic dark color and rich flavor. After the initial withering, the leaves are rolled to break their cell walls, allowing for the oxidation process to occur more easily. This oxidation process is controlled to achieve the desired level of fermentation, which can range from light to very dark, depending on the type of black tea. Once the desired level of fermentation is achieved, the tea is dried to stop the oxidation process and preserve the tea leaves for future use.

WITH   : first text after 0.2 s, complete after 16.1 s, 121 pieces
```

Run it yourself to see the text grow, because a printed page cannot show that. Compare the two "first text" times. The "complete" times are similar.

### Step 3 – Stop in the middle

> **Concept.** A `CancellationToken` is a "stop" signal. When you cancel, the connection closes and the model stops working, so you do not pay for the rest. A web page does this when the user clicks *Stop* or closes the tab.

**Create:** `StopEarly.cs`

```csharp
using System.Text;
using Microsoft.Extensions.AI;

public static class StopEarly
{
    public static async Task RunAsync()
    {
        using CancellationTokenSource stop = new();
        StringBuilder text = new();
        try
        {
            await foreach (ChatResponseUpdate update in Ai.Chat.GetStreamingResponseAsync(
                "Count from 1 to 100, separated by commas.", Ai.Options(maxTokens: 400), stop.Token))
            {
                text.Append(update.Text);
                if (text.ToString().Contains("12")) stop.Cancel();   // plays the role of the Stop button
            }
            Console.WriteLine("Finished normally");
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("Stopped by the user");
        }
        Console.WriteLine($"Text so far: {text}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await StopEarly.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Stopped by the user
Text so far: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12
```

The text that arrived before the stop is still available. Decide what your application does with it: show it, or mark it as incomplete.

### Step 4 – The complete response at the end

> **Concept.** You often need both: live text for the user, and the complete answer for the chat history or the cost report. Collect the updates and convert them with `ToChatResponse()`.

**Create:** `Collect.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Collect
{
    public static async Task RunAsync()
    {
        List<ChatResponseUpdate> updates = [];
        await foreach (ChatResponseUpdate update in Ai.Chat.GetStreamingResponseAsync("Name three teas in one short sentence.", Ai.Options()))
            updates.Add(update);

        Console.WriteLine($"First pieces : {string.Join("|", updates.Where(u => u.Text.Length > 0).Take(6).Select(u => u.Text))}");
        ChatResponse complete = updates.ToChatResponse();
        Console.WriteLine($"Complete     : {complete.Text.Trim()}");
        Console.WriteLine($"Finish reason: {complete.FinishReason}");
        Console.WriteLine($"Output tokens: {complete.Usage?.OutputTokenCount?.ToString() ?? "not reported by this provider"}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Collect.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
First pieces : Green| tea|,| black| tea|,
Complete     : Green tea, black tea, and jasmine tea are three popular teas.
Finish reason: stop
Output tokens: 15
```

### Step 5 – When the connection breaks

> **Concept.** Without streaming, a failure means that you have nothing. With streaming, it can happen **after** the user has read half of the answer. You cannot take that text back, so tell the user.

This part uses a small fake client that always breaks after three pieces.

**Create:** `Broken.cs`

```csharp
using System.Runtime.CompilerServices;
using Microsoft.Extensions.AI;

public sealed class BreakingClient(IChatClient inner) : DelegatingChatClient(inner)
{
    public override async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(IEnumerable<ChatMessage> messages,
        ChatOptions? options = null, [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        foreach (string piece in new[] { "Black tea ", "is made ", "by " })
        {
            await Task.Delay(50, cancellationToken);
            yield return new ChatResponseUpdate(ChatRole.Assistant, piece);
        }
        throw new HttpRequestException("connection lost");
    }
}

public static class Broken
{
    public static async Task RunAsync()
    {
        IChatClient client = new BreakingClient(Ai.Chat);
        bool started = false;
        try
        {
            await foreach (ChatResponseUpdate update in client.GetStreamingResponseAsync("How is black tea made?"))
            {
                started = true;
                Console.Write(update.Text);
            }
        }
        catch (HttpRequestException)
        {
            Console.WriteLine(started
                ? "\n[The answer was interrupted. Please ask again.]"
                : "[The assistant is not available.]");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Broken.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Black tea is made by 
[The answer was interrupted. Please ask again.]
```

Do not simply retry after text was shown. The second answer can be worded differently, and the user would see two half answers.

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

if (only is "all" or "1") await Compare.RunAsync();
if (only is "all" or "2") await StopEarly.RunAsync();
if (only is "all" or "3") await Collect.RunAsync();
if (only is "all" or "4") await Broken.RunAsync();
```

## 6. Expected Output

Times depend on your computer and provider. The pattern should hold: with streaming, the first text arrives much earlier, and the total time is about the same.

## 7. Verification

1. Part 1: compare the two "first text" times.
2. Part 2: the text stops shortly after 12.
3. Part 3: the complete text equals all pieces joined together.
4. **Try it.** Change the prompt in part 1 to "Reply with OK". Is streaming still useful?
5. **Try it.** Remove the `catch` in part 4. What does the user see?
6. **Think.** Your answers must be checked for forbidden words before anybody sees them. Can you stream? (Not directly. Either check the complete text, or check sentence by sentence.)

> **In a web API**, you return the `IAsyncEnumerable` and ASP.NET Core sends each piece to the browser. Lab 02, Step 6 shows this.

**Key takeaways**

- Streaming improves the *waiting*, not the total time.
- Pass a cancellation token, so that users can stop.
- Plan for an answer that breaks in the middle.

Next: [Lab 10 – Implementing Conversation History](10-Implementing-Conversation-History.md)
