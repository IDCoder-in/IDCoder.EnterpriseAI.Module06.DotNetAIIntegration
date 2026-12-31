# Lab 11 – Implementing Structured AI Responses

## 1. Context

Your C# code works with objects such as `Order` or `Address`. A model works with text. `GetResponseAsync<T>()` connects the two: you pass a **type**, and you get an **object** of that type.

```text
C# type ─▶ JSON schema ─▶ model ─▶ JSON text ─▶ C# object
         (created for you)            (converted for you)
```

> **Concept – JSON schema.** A formal description of the fields and types that you expect. Module 05, Lab 11 builds it step by step. Here .NET creates it from your class.

> **Concept – your type is part of the prompt.** The model sees the names of your properties, their types and their `[Description]` texts. A property named `D1` helps nobody. `DeliveryDate` explains itself.

## 2. Goal

- Compare manual parsing with typed responses.
- Improve the result with names, descriptions and enums.
- Extract lists and nested objects.
- Handle missing information and failed conversion.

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
mkdir C:\LearnPath\Module06\Lab11
cd C:\LearnPath\Module06\Lab11
dotnet new console -n TypedResponses -f net10.0
cd TypedResponses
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

### Step 2 – Without and with a type

**Create:** `TextOrType.cs`

```csharp
using System.Text.RegularExpressions;
using Microsoft.Extensions.AI;

public sealed record Contact(string Name, string City, int Age);

public static class TextOrType
{
    public static async Task RunAsync()
    {
        const string text = "Hi, I am Omar, 34, and I live in Lisbon.";

        // WITHOUT a type: text, then a regular expression that hopes for a certain wording.
        string reply = await Ai.AskAsync($"Extract the name, city and age: {text}");
        Match match = Regex.Match(reply, @"^Name: (\w+), City: (\w+), Age: (\d+)$");
        Console.WriteLine($"Reply   : {reply.ReplaceLineEndings(" / ")}");
        Console.WriteLine($"Pattern : {(match.Success ? "matched" : "did not match, the wording is different")}\n");

        // WITH a type.
        foreach (string input in new[] { text, "Maria (52) from Rome is calling." })
        {
            ChatResponse<Contact> r = await Ai.Chat.GetResponseAsync<Contact>($"Extract the contact: {input}", Ai.Options());
            Contact c = r.Result;
            Console.WriteLine($"Object  : {c.Name} | {c.City} | next birthday: {c.Age + 1}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await TextOrType.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Reply   : From the provided information, we can extract the following details: /  / - Name: Omar / - City: Lisbon / - Age: 34
Pattern : did not match, the wording is different

Object  : Omar | Lisbon | next birthday: 35
Object  : Maria | Rome | next birthday: 53
```

`c.Age + 1` works because `Age` is a real `int`. The two inputs have different wording, and the code did not change.

### Step 3 – Names, descriptions and enums guide the model

> **Concept.** An **enum** limits the model to values that you allow. `[Description]` explains what a value or property means.

**Create:** `GuideTheModel.cs`

```csharp
using System.ComponentModel;
using System.Text.Json;
using System.Text.Json.Serialization;
using Microsoft.Extensions.AI;

public sealed record VagueTicket(string Type, string Level);

public enum Topic { Delivery, Damage, Payment, Other }
public enum Urgency { Low, Normal, High }

public sealed record ClearTicket(
    [property: Description("The main reason why the customer writes")] Topic Topic,
    [property: Description("High only if the customer names a deadline of today or tomorrow, or a danger. Low if there is no hurry")] Urgency Urgency);

public static class GuideTheModel
{
    private static readonly JsonSerializerOptions Json = new(JsonSerializerDefaults.Web)
    {
        Converters = { new JsonStringEnumConverter() },
        TypeInfoResolver = new System.Text.Json.Serialization.Metadata.DefaultJsonTypeInfoResolver()
    };

    public static async Task RunAsync()
    {
        foreach (string message in new[]
        {
            "The mug is cracked. No rush, I have others.",
            "Where is my parcel? The party is tomorrow!",
            "I was charged twice."
        })
        {
            VagueTicket vague = (await Ai.Chat.GetResponseAsync<VagueTicket>($"Classify: {message}", Ai.Options())).Result;
            ClearTicket clear = (await Ai.Chat.GetResponseAsync<ClearTicket>($"Classify the customer message: {message}", Json, Ai.Options())).Result;
            Console.WriteLine($"{message}\n   vague type: {vague.Type} / {vague.Level}\n   clear type: {clear.Topic} / {clear.Urgency}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await GuideTheModel.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
The mug is cracked. No rush, I have others.
   vague type: repair / minor
   clear type: Damage / Low
Where is my parcel? The party is tomorrow!
   vague type: mixed / query
   clear type: Delivery / High
I was charged twice.
   vague type: Fraudulent Activity / Low
   clear type: Payment / Low
```

**What changed?** With `string` properties the model chooses its own words, so you cannot count or sort them. With enums, each value is one that your code knows, and can be used in a `switch`. The *choice* can still be wrong, so test it with your own examples. Here `Low` for a double charge is open to discussion: our description says nothing about money. If you want `Normal`, write that rule into the description.

### Step 4 – Lists and nested objects

**Create:** `NestedData.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed record OrderLine(string Product, int Quantity);
public sealed record IncomingOrder(string Customer, List<OrderLine> Lines);

public static class NestedData
{
    private static readonly Dictionary<string, decimal> Prices = new(StringComparer.OrdinalIgnoreCase) { ["tea"] = 12.50m, ["mug"] = 7.08m };

    public static async Task RunAsync()
    {
        foreach (string mail in new[]
        {
            "Hello, Contoso Cafe here. We need 2 tea and 1 mug.",
            "Fabrikam would like five mug please."
        })
        {
            IncomingOrder order = (await Ai.Chat.GetResponseAsync<IncomingOrder>(
                $"Extract the order. Product is one of: tea, mug (singular).\n{mail}", Ai.Options())).Result;
            decimal total = order.Lines.Sum(l => Prices.GetValueOrDefault(l.Product) * l.Quantity);   // C# does the arithmetic
            Console.WriteLine($"{order.Customer}: {string.Join(", ", order.Lines.Select(l => $"{l.Quantity} x {l.Product}"))} = {total:0.00}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await NestedData.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Contoso Cafe: 2 x tea, 1 x mug = 32.08
Fabrikam: 5 x mug = 35.40
```

The model **reads**, and C# **calculates**. The price comes from our own list, never from the model.

### Step 5 – Missing information

> **Concept.** If a property is required, the model must write *something*, even if the text does not contain it. So it invents a value. A **nullable** property (`string?`) and an instruction give it an honest way out.

**Create:** `Missing.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public sealed record MustHavePhone(string Name, string Phone);
public sealed record MayHavePhone(string Name, [property: Description("null if the text contains no phone number")] string? Phone);

public static class Missing
{
    public static async Task RunAsync()
    {
        const string text = "Please call Asha back.";
        MustHavePhone must = (await Ai.Chat.GetResponseAsync<MustHavePhone>($"Extract the contact: {text}", Ai.Options())).Result;
        MayHavePhone may = (await Ai.Chat.GetResponseAsync<MayHavePhone>(
            $"Extract the contact. Use null for anything that the text does not say: {text}", Ai.Options())).Result;
        Console.WriteLine($"required : '{must.Phone}'");
        Console.WriteLine($"nullable : {(may.Phone is null ? "null, so the program can ask for it" : $"'{may.Phone}'")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Missing.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
required : 'Please call me back'
nullable : null, so the program can ask for it
```

**Read the output.** The required field had to contain *something*, so the model wrote text that is not a phone number. The type `string` accepts it, and the program would try to call it. The nullable field says honestly: there is no number.

### Step 6 – When the conversion fails

**Create:** `SafeResult.cs`

```csharp
using Microsoft.Extensions.AI;

public static class SafeResult
{
    private static void Show(string label, string modelText)
    {
        ChatResponse<Contact> r = new(new ChatResponse(new ChatMessage(ChatRole.Assistant, modelText)),
            new System.Text.Json.JsonSerializerOptions(System.Text.Json.JsonSerializerDefaults.Web)
            { TypeInfoResolver = new System.Text.Json.Serialization.Metadata.DefaultJsonTypeInfoResolver() });

        if (!r.TryGetResult(out Contact? contact)) Console.WriteLine($"{label,-13}: could not be converted");
        else if (contact.Age is < 0 or > 120) Console.WriteLine($"{label,-13}: converted, but age {contact.Age} is not possible");
        else Console.WriteLine($"{label,-13}: OK, {contact.Name}");
    }

    public static Task RunAsync()
    {
        Show("good", """{"name":"Omar","city":"Lisbon","age":34}""");
        Show("cut off", """{"name":"Omar","city":"Lis""");
        Show("plain text", "Omar lives in Lisbon.");
        Show("wrong value", """{"name":"Omar","city":"Lisbon","age":340}""");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await SafeResult.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
good         : OK, Omar
cut off      : could not be converted
plain text   : could not be converted
wrong value  : converted, but age 340 is not possible
```

`r.Result` throws an exception for the second and third case. `TryGetResult` lets you decide what to do: ask again, use a default, or send the text to a person. The last case shows that a correct *shape* is not a correct *value*.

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

if (only is "all" or "1") await TextOrType.RunAsync();
if (only is "all" or "2") await GuideTheModel.RunAsync();
if (only is "all" or "3") await NestedData.RunAsync();
if (only is "all" or "4") await Missing.RunAsync();
if (only is "all" or "5") await SafeResult.RunAsync();
```

## 6. Expected Output

| | Text + pattern | `GetResponseAsync<T>` |
|---|---|---|
| Different wording | Breaks | Works |
| Types | All text | `int`, `enum`, lists, objects |
| Wrong shape | Unnoticed | `TryGetResult` returns `false` |
| Wrong value | Unnoticed | **Still your job** |

## 7. Verification

1. Part 1: two objects from two different sentences.
2. Part 3: the first total is `32.08` (2 × 12.50 + 7.08).
3. Part 5: one good, two not converted, one impossible value.
4. **Try it.** Add a topic `Compliment` and test "I love your tea!".
5. **Try it.** Rename `Urgency` to `U` and remove its description. Does the quality change?

**Key takeaways**

- Pass a type, and get an object.
- Good names, descriptions and enums are part of your prompt.
- Use nullable properties for information that can be missing, and check values in C#.

Next: [Lab 12 – Implementing Function Calling in .NET](12-Implementing-Function-Calling-In-DotNet.md)
