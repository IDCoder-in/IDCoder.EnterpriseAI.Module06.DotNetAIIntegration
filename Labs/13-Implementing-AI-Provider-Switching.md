# Lab 13 – Implementing AI Provider Switching

## 1. Context

You may want to use different models at different times: a free local one on your laptop, a strong hosted one in production, a cheap one for simple tasks. **Provider switching** means choosing the model **without changing business code**.

> **Concept – not the same as fallback.** *Switching* is a planned choice ("use the local model for private data"). *Fallback* is an emergency ("the first model is broken, try the second"). Fallback is the topic of Lab 14.

There are three levels, from simple to flexible:

| Level | Who decides? | When? |
|---|---|---|
| 1. Configuration | The administrator | When the application starts |
| 2. Named clients (keyed services) | The developer, for each class | When the class is created |
| 3. Routing | A rule in your code | For each request |

## 2. Goal

- Replace scattered `if` statements with one registry.
- Switch by configuration, and get a clear error for a wrong name.
- Give two classes two different models.
- Choose the model for each request with a rule.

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

This lab uses a second, smaller local model, so that you can switch without any API key:

```powershell
docker exec learnpath-ollama ollama pull llama3.2:1b
```

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab13
cd C:\LearnPath\Module06\Lab13
dotnet new console -n ProviderSwitching -f net10.0
cd ProviderSwitching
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

### Step 2 – One registry instead of many `if` statements

> **Concept.** Without a plan, you write `if (provider == "openai") ... else if ...` in every feature. With ten features and four providers you have forty places to maintain. A **registry** is one table: name → how to connect.

**Create:** `Registry.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public sealed record ModelEntry(string Address, string Model, string? KeyVariable);

public static class Registry
{
    public static readonly Dictionary<string, ModelEntry> Entries = new(StringComparer.OrdinalIgnoreCase)
    {
        ["local-small"] = new("http://localhost:11434/v1", "llama3.2:1b", null),
        ["local-good"]  = new("http://localhost:11434/v1", "qwen2.5:3b", null),
        ["groq"]        = new("https://api.groq.com/openai/v1", "openai/gpt-oss-20b", "GROQ_API_KEY"),
        ["openai"]      = new("https://api.openai.com/v1", "gpt-4.1-mini", "OPENAI_API_KEY")
    };

    public static IChatClient Create(string name)
    {
        if (!Entries.TryGetValue(name, out ModelEntry? entry))
            throw new InvalidOperationException($"Unknown model '{name}'. Choose one of: {string.Join(", ", Entries.Keys)}.");

        string? key = entry.KeyVariable is null ? "ollama" : Environment.GetEnvironmentVariable(entry.KeyVariable);
        if (string.IsNullOrWhiteSpace(key))
            throw new InvalidOperationException($"'{name}' needs the environment variable {entry.KeyVariable}.");

        return new OpenAIClient(new ApiKeyCredential(key), new OpenAIClientOptions { Endpoint = new Uri(entry.Address), NetworkTimeout = TimeSpan.FromMinutes(3) })
            .GetChatClient(entry.Model).AsIChatClient();
    }

    public static Task RunAsync()
    {
        foreach (string name in new[] { "local-good", "LOCAL-SMALL", "openai", "gpt9" })
        {
            try
            {
                Console.WriteLine($"{name,-12}: ready, model {Create(name).GetService<ChatClientMetadata>()?.DefaultModelId}");
            }
            catch (InvalidOperationException ex) { Console.WriteLine($"{name,-12}: {ex.Message}"); }
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Registry.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
local-good  : ready, model qwen2.5:3b
LOCAL-SMALL : ready, model llama3.2:1b
openai      : 'openai' needs the environment variable OPENAI_API_KEY.
gpt9        : Unknown model 'gpt9'. Choose one of: local-small, local-good, groq, openai.
```

A new provider is one new line in the table. A wrong name gives a list of the correct names. (With `OPENAI_API_KEY` set, your third line says "ready".)

### Step 3 – Switch by configuration

**Create:** `ByConfiguration.cs`

```csharp
using Microsoft.Extensions.AI;

public static class ByConfiguration
{
    // Business code: does not know which model it gets.
    public static async Task<string> SloganAsync(IChatClient chat) =>
        (await chat.GetResponseAsync("Write a slogan for a tea shop in at most 6 words. Reply with the slogan only.",
            new ChatOptions { Temperature = 0, MaxOutputTokens = 1000 })).Text.Trim();

    public static async Task RunAsync()
    {
        string? configured = Environment.GetEnvironmentVariable("AI_MODEL");
        Console.WriteLine($"AI_MODEL is '{configured}', so we use {configured ?? "local-good (the default)"}");
        Console.WriteLine(await SloganAsync(Registry.Create(configured ?? "local-good")));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await ByConfiguration.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
AI_MODEL is '', so we use local-good (the default)
Sip Tradition, Savor Life.
```

Now switch without touching the code:

```powershell
$env:AI_MODEL = "local-small"
dotnet run -- 2
Remove-Item Env:AI_MODEL
```

The slogan comes from another model, and you did not even compile again.

### Step 4 – Two classes, two models

> **Concept – keyed services.** Normal dependency injection has **one** registration per interface. With a **key** you can register several, and each class says which one it wants.

**Create:** `KeyedServices.cs`

```csharp
using Microsoft.Extensions.AI;
using Microsoft.Extensions.DependencyInjection;

public sealed class GreetingWriter([FromKeyedServices("cheap")] IChatClient chat)
{
    public string Model => chat.GetService<ChatClientMetadata>()?.DefaultModelId ?? "?";
}

public sealed class ContractReader([FromKeyedServices("careful")] IChatClient chat)
{
    public string Model => chat.GetService<ChatClientMetadata>()?.DefaultModelId ?? "?";
}

public static class KeyedServices
{
    public static Task RunAsync()
    {
        ServiceCollection services = new();
        services.AddKeyedSingleton<IChatClient>("cheap", (_, _) => Registry.Create("local-small"));
        services.AddKeyedSingleton<IChatClient>("careful", (_, _) => Registry.Create("local-good"));
        services.AddSingleton<GreetingWriter>();
        services.AddSingleton<ContractReader>();
        ServiceProvider provider = services.BuildServiceProvider();

        Console.WriteLine($"GreetingWriter uses {provider.GetRequiredService<GreetingWriter>().Model}");
        Console.WriteLine($"ContractReader uses {provider.GetRequiredService<ContractReader>().Model}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await KeyedServices.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
GreetingWriter uses llama3.2:1b
ContractReader uses qwen2.5:3b
```

Name the keys after the **purpose** (`cheap`, `careful`) and not after the provider (`groq`). Then the name is still true after you change the model.

### Step 5 – Choose for each request

> **Concept – routing.** A rule looks at the request and chooses a model. Put the rules that must never be broken (privacy) first.

**Create:** `Routing.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed record AiRequest(string Text, bool IsPrivate = false, bool IsDifficult = false);

public static class Routing
{
    private static (string Name, string Reason) Choose(AiRequest r) =>
        r.IsPrivate ? ("local-good", "private data must stay on this computer")
        : r.IsDifficult ? ("groq", "difficult, so use the strongest model")
        : r.Text.Length < 40 ? ("local-small", "short and easy")
        : ("local-good", "normal case");

    public static async Task RunAsync()
    {
        foreach (AiRequest request in new AiRequest[]
        {
            new("Say hello in one short sentence."),
            new("Summarize in 5 words: patient Asha has a nut allergy and needs a new appointment.", IsPrivate: true),
            new("Compare two contracts.", IsDifficult: true),
            new("Private and difficult: compare two patient files.", IsPrivate: true, IsDifficult: true)
        })
        {
            var (name, reason) = Choose(request);
            Console.WriteLine($"{request.Text}\n   -> {name} ({reason})");
        }

        AiRequest easy = new("Say hello in one short sentence.");
        ChatResponse r = await Registry.Create(Choose(easy).Name).GetResponseAsync(easy.Text, new ChatOptions { Temperature = 0, MaxOutputTokens = 40 });
        Console.WriteLine($"\nReal call with the chosen model: {r.Text.Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Routing.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Say hello in one short sentence.
   -> local-small (short and easy)
Summarize in 5 words: patient Asha has a nut allergy and needs a new appointment.
   -> local-good (private data must stay on this computer)
Compare two contracts.
   -> groq (difficult, so use the strongest model)
Private and difficult: compare two patient files.
   -> local-good (private data must stay on this computer)

Real call with the chosen model: Hello.
```

The last request is private **and** difficult. It stays local, because the privacy rule comes first. The order of the rules is a business decision.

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

if (only is "all" or "1") await Registry.RunAsync();
if (only is "all" or "2") await ByConfiguration.RunAsync();
if (only is "all" or "3") await KeyedServices.RunAsync();
if (only is "all" or "4") await Routing.RunAsync();
```

## 6. Expected Output

| Situation | Use |
|---|---|
| Laptop and production need different models | Configuration |
| Two features need two models | Keyed services |
| It depends on the content of each request | Routing |

## 7. Verification

1. Part 1: the wrong name prints the list of valid names.
2. Part 2: with `AI_MODEL=local-small`, a different slogan appears.
3. Part 4: the private and difficult request stays local.
4. **Try it.** Add an entry for another Ollama model that you have downloaded.
5. **Try it.** Exchange the first two rules in `Choose`. Which request is now a privacy problem?
6. **Think.** You switch to a different model and the prompts stay the same. What must you do before going live? (Test again. Prompts that work well with one model can be weak with another.)

**Key takeaways**

- Keep all connection details in one table.
- Switch by configuration, by key or by rule. The business code stays the same.
- Test your prompts again for each model.

Next: [Lab 14 – Implementing Retry, Timeout and Fallback](14-Implementing-Retry-Timeout-And-Fallback.md)
