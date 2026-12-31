# Lab 14 – Implementing Retry, Timeout and Fallback

## 1. Context

Model calls travel over a network to a busy computer. Sometimes they fail. Three simple techniques keep your application working:

| Technique | Question it answers | Everyday comparison |
|---|---|---|
| **Timeout** | How long do I wait? | Hang up after 10 rings |
| **Retry** | Should I try again? | The line was busy, so call again |
| **Fallback** | What else can I use? | Call another number |

> **Concept – temporary or permanent?** This is the most important question. A **temporary** (transient) error can disappear by itself: 429 *too many requests*, 503 *not available*, a timeout. A **permanent** error does not: 401 *wrong key*, 400 *bad request*. Retrying a permanent error only wastes time.

Real errors are difficult to produce on demand. This lab uses a small **fake client that fails exactly as we tell it**. So you can see each technique clearly, and always with the same result.

## 2. Goal

- See what a user experiences without protection.
- Retry temporary errors with increasing waiting times.
- Do not retry permanent errors.
- Stop waiting with a timeout.
- Combine everything with a fallback.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab14
cd C:\LearnPath\Module06\Lab14
dotnet new console -n ResilientCalls -f net10.0
cd ResilientCalls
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

**Create:** `ScriptedClient.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed class AiException(int status, string message) : Exception($"HTTP {status}: {message}")
{
    public int Status => status;
}

// Follows a script. Each call uses the next step: "ok", "429", "401", "503" or "slow".
public sealed class ScriptedClient(string name, params string[] script) : IChatClient
{
    private int _calls;

    public async Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
    {
        string step = script[Math.Min(_calls++, script.Length - 1)];     // the last step repeats
        Console.WriteLine($"   {name}, call {_calls}: {step}");
        if (step == "slow") await Task.Delay(TimeSpan.FromSeconds(30), cancellationToken);
        return step switch
        {
            "429" => throw new AiException(429, "too many requests"),
            "503" => throw new AiException(503, "service not available"),
            "401" => throw new AiException(401, "wrong key"),
            _ => new ChatResponse(new ChatMessage(ChatRole.Assistant, $"Answer from {name}"))
        };
    }

    public IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default) =>
        throw new NotSupportedException("Not needed in this lab.");
    public object? GetService(Type serviceType, object? serviceKey = null) => null;
    public void Dispose() { }
}
```

### Step 2 – Without protection

**Create:** `NoProtection.cs`

```csharp
using Microsoft.Extensions.AI;

public static class NoProtection
{
    public static async Task RunAsync()
    {
        IChatClient client = new ScriptedClient("Hosted", "503", "ok");      // broken once, then fine
        try { Console.WriteLine((await client.GetResponseAsync("Hi")).Text); }
        catch (AiException ex) { Console.WriteLine($"The user sees an error: {ex.Message}"); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await NoProtection.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
   Hosted, call 1: 503
The user sees an error: HTTP 503: service not available
```

The service was unavailable for a moment. A second attempt would have worked, but nobody tried.

### Step 3 – Retry, and only when it makes sense

> **Concept – exponential backoff.** Wait a little longer after each failure: 0.2 s, 0.4 s, 0.8 s. A busy server gets time to recover. **Jitter** adds a small random time, so that 1,000 clients do not all come back at the same moment.

**Create:** `Retry.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed class RetryClient(IChatClient inner, int maxAttempts = 3) : DelegatingChatClient(inner)
{
    public static bool IsTemporary(Exception ex) => ex is TimeoutException || ex is AiException { Status: 429 or >= 500 };

    public override async Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
    {
        for (int attempt = 1; ; attempt++)
        {
            try { return await base.GetResponseAsync(messages, options, cancellationToken); }
            catch (Exception ex) when (IsTemporary(ex) && attempt < maxAttempts)
            {
                double wait = 200 * Math.Pow(2, attempt - 1);                 // 200, 400, 800 ...
                Console.WriteLine($"   temporary problem, wait {wait} ms");
                await Task.Delay((int)wait + Random.Shared.Next(50), cancellationToken);   // plus jitter
            }
        }
    }
}

public static class Retry
{
    private static async Task TryAsync(string label, params string[] script)
    {
        Console.WriteLine(label);
        try { Console.WriteLine("   => " + (await new RetryClient(new ScriptedClient("Hosted", script)).GetResponseAsync("Hi")).Text); }
        catch (AiException ex) { Console.WriteLine($"   => gave up: {ex.Message}"); }
    }

    public static async Task RunAsync()
    {
        await TryAsync("Recovers after two failures", "503", "429", "ok");
        await TryAsync("Never recovers", "503");
        await TryAsync("Wrong key (permanent)", "401");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Retry.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Recovers after two failures
   Hosted, call 1: 503
   temporary problem, wait 200 ms
   Hosted, call 2: 429
   temporary problem, wait 400 ms
   Hosted, call 3: ok
   => Answer from Hosted
Never recovers
   Hosted, call 1: 503
   temporary problem, wait 200 ms
   Hosted, call 2: 503
   temporary problem, wait 400 ms
   Hosted, call 3: 503
   => gave up: HTTP 503: service not available
Wrong key (permanent)
   Hosted, call 1: 401
   => gave up: HTTP 401: wrong key
```

**Read the output.**

- Case 1: the user gets an answer, only a little later.
- Case 2: after three attempts we stop. **Always limit the number of attempts.**
- Case 3: the wrong key is **not** retried, because it would be just as wrong the second time.

> Real servers often send a `Retry-After` header with a 429. If it is there, wait that long. The official OpenAI library already retries some temporary errors. If you add your own retry on top, the attempts multiply.

### Step 4 – Timeout

> **Concept.** Without a limit, one slow call can block a user for minutes. A timeout turns "maybe never" into a clear error that you can handle.

**Create:** `Timeouts.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed class TimeoutClient(IChatClient inner, TimeSpan limit) : DelegatingChatClient(inner)
{
    public override async Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
    {
        using CancellationTokenSource timer = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
        timer.CancelAfter(limit);
        try { return await base.GetResponseAsync(messages, options, timer.Token); }
        catch (OperationCanceledException) when (!cancellationToken.IsCancellationRequested)
        {
            throw new TimeoutException($"No answer within {limit.TotalSeconds} s.");      // our limit, not the user
        }
    }
}

public static class Timeouts
{
    public static async Task RunAsync()
    {
        IChatClient client = new TimeoutClient(new ScriptedClient("Hosted", "slow"), TimeSpan.FromSeconds(1));
        try { await client.GetResponseAsync("Hi"); }
        catch (TimeoutException ex) { Console.WriteLine($"   => {ex.Message}"); }

        using CancellationTokenSource user = new(200);        // the user clicks Cancel after 0.2 s
        try { await client.GetResponseAsync("Hi", cancellationToken: user.Token); }
        catch (OperationCanceledException) { Console.WriteLine("   => cancelled by the user, so do not retry"); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Timeouts.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
   Hosted, call 1: slow
   => No answer within 1 s.
   Hosted, call 2: slow
   => cancelled by the user, so do not retry
```

The fake would need 30 seconds. We waited one. The code also separates "too slow" (try again) from "the user cancelled" (stop).

### Step 5 – Fallback, and everything together

> **Concept.** If the first provider still fails after all attempts, use a second one, and tell the application **who** answered. The order of the layers matters: *timeout for each attempt, retry around it, fallback around everything*.
>
> ```text
> fallback ( retry ( timeout ( provider A ) ),  timeout ( provider B ) )
> ```

**Create:** `Fallback.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Fallback
{
    private static async Task<string> AskAsync(params (string Name, IChatClient Client)[] providers)
    {
        foreach (var (name, client) in providers)
        {
            try
            {
                string text = (await client.GetResponseAsync("Hi")).Text;
                return $"{text} (answered by {name})";
            }
            catch (Exception ex) when (ex is AiException or TimeoutException)
            {
                Console.WriteLine($"   {name} failed: {ex.Message}");
            }
        }
        return "The assistant is not available at the moment. Please try again later.";
    }

    private static IChatClient Protect(IChatClient client) =>
        new RetryClient(new TimeoutClient(client, TimeSpan.FromSeconds(1)), maxAttempts: 2);

    public static async Task RunAsync()
    {
        Console.WriteLine("First provider works");
        Console.WriteLine("=> " + await AskAsync(("Hosted", Protect(new ScriptedClient("Hosted", "ok"))), ("Local", Protect(new ScriptedClient("Local", "ok")))));

        Console.WriteLine("First provider is slow, then broken");
        Console.WriteLine("=> " + await AskAsync(("Hosted", Protect(new ScriptedClient("Hosted", "slow", "503"))), ("Local", Protect(new ScriptedClient("Local", "ok")))));

        Console.WriteLine("Both providers fail");
        Console.WriteLine("=> " + await AskAsync(("Hosted", Protect(new ScriptedClient("Hosted", "401"))), ("Local", Protect(new ScriptedClient("Local", "503")))));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Fallback.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
First provider works
   Hosted, call 1: ok
=> Answer from Hosted (answered by Hosted)
First provider is slow, then broken
   Hosted, call 1: slow
   temporary problem, wait 200 ms
   Hosted, call 2: 503
   Hosted failed: HTTP 503: service not available
   Local, call 1: ok
=> Answer from Local (answered by Local)
Both providers fail
   Hosted, call 1: 401
   Hosted failed: HTTP 401: wrong key
   Local, call 1: 503
   temporary problem, wait 200 ms
   Local, call 2: 503
   Local failed: HTTP 503: service not available
=> The assistant is not available at the moment. Please try again later.
```

**Read the output.** Follow the calls line by line. In the second case the user gets an answer although the first provider failed twice. In the third case the 401 leads to the fallback at once, without a retry. Even the worst case ends with a friendly sentence.

> A fallback can hide a problem for weeks. **Log it and raise an alarm**, or you will not notice that the main provider is broken. Also check privacy: may the second provider see this data?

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

if (only is "all" or "1") await NoProtection.RunAsync();
if (only is "all" or "2") await Retry.RunAsync();
if (only is "all" or "3") await Timeouts.RunAsync();
if (only is "all" or "4") await Fallback.RunAsync();
```

## 6. Expected Output

No model is called, so your output should match exactly.

| Error | Retry the same provider? | Fallback? |
|---|---|---|
| 429, 500, 503, timeout | Yes, with waiting time | Yes, after the attempts |
| 401, 403 | No | Yes, and raise an alarm |
| 400 (bad request) | No | No, correct the request |
| Cancelled by the user | No | No |

## 7. Verification

1. Part 2: the wrong key is called exactly once.
2. Part 3: the program waits about one second, not thirty.
3. Part 4: three cases, three different endings, no exception for the user.
4. **Try it.** Calculate the longest time a user can wait in part 4 (two providers, two attempts, one second each, plus waiting time). Is that acceptable?
5. **Try it.** Add a script step `"400"`. Which method must know that it is permanent?
6. **In a real project**, look at the package `Microsoft.Extensions.Http.Resilience`. It contains tested versions of these ideas.

**Key takeaways**

- Limit the time and the number of attempts.
- Retry only temporary errors.
- A fallback keeps you running. An alarm tells you about it.

Next: [Lab 15 – Monitoring Token Consumption and AI Costs](15-Monitoring-Token-Consumption-And-AI-Costs.md)
