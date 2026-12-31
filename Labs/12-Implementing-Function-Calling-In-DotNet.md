# Lab 12 – Implementing Function Calling in .NET

## 1. Context

**Function calling** lets a model ask your program to run a C# method, for example to look up stock. The model never runs code itself. It sends a *request*, and your program decides.

Module 05, Lab 12 writes this loop by hand: ask, run the method, send the result back, ask again. In .NET, `UseFunctionInvocation()` does it for you.

> **Concept – an assistant with a phone list.** You give your assistant (the model) a list of people to call (your methods), with a note on what each one knows (the description). `UseFunctionInvocation` is the telephone system that makes the connection and brings back the answer.

## 2. Goal

- See the difference that one line of middleware makes.
- Offer methods that use your own data and typed parameters.
- Let one question use several methods.
- Protect a dangerous method with an approval by a person.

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
mkdir C:\LearnPath\Module06\Lab12
cd C:\LearnPath\Module06\Lab12
dotnet new console -n FunctionCalling -f net10.0
cd FunctionCalling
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

### Step 2 – Without and with automatic invocation

**Create:** `Automatic.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public static class Automatic
{
    [Description("Returns how many pieces of a product are in stock.")]
    public static int GetStock([Description("tea or mug")] string product)
    {
        int stock = product.ToLowerInvariant() switch { "tea" => 140, "mug" => 3, _ => 0 };
        Console.WriteLine($"   [C# method runs] GetStock({product}) = {stock}");
        return stock;
    }

    public static async Task RunAsync()
    {
        const string question = "How many pieces of tea are in stock? Answer in one short sentence.";
        ChatOptions options = Ai.Options();
        options.Tools = [AIFunctionFactory.Create(GetStock)];

        Console.WriteLine("WITHOUT UseFunctionInvocation");
        ChatResponse request = await Ai.Chat.GetResponseAsync(question, options);
        Console.WriteLine($"   text: '{request.Text}', finish reason: {request.FinishReason}");

        Console.WriteLine("WITH UseFunctionInvocation");
        IChatClient client = new ChatClientBuilder(Ai.Chat).UseFunctionInvocation().Build();
        ChatResponse answer = await client.GetResponseAsync(question, options);
        Console.WriteLine($"   text: '{answer.Text.Trim()}'");
        Console.WriteLine($"   messages created: {string.Join(" -> ", answer.Messages.Select(m => m.Role))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Automatic.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
WITHOUT UseFunctionInvocation
   text: '', finish reason: tool_calls
WITH UseFunctionInvocation
   [C# method runs] GetStock(tea) = 140
   text: 'There are 140 pieces of tea in stock.'
   messages created: assistant -> tool -> assistant
```

**What changed?** Without the middleware, you get only a request and an empty text. With it, the method runs and the model writes the final answer. The message list shows the whole loop: the request (`assistant`), the result (`tool`), and the answer (`assistant`).

### Step 3 – Methods with your own data

> **Concept.** A tool can be any method, also one of an object with a database connection. The model sees only the name, the description and the parameters. **Information about the user must come from your program, not from the model.** Otherwise a user could simply write "I am customer 7".

**Create:** `OwnData.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public sealed class OrderTools(string signedInCustomer)          // comes from the login, invisible to the model
{
    private static readonly (string Customer, string Id, decimal Total)[] Orders =
        [("Asha", "ORD-1001", 32.08m), ("Asha", "ORD-1002", 12.50m), ("Omar", "ORD-1003", 7.08m)];

    [Description("Returns the total of one order of the signed-in customer.")]
    public string GetOrderTotal([Description("Order number, for example ORD-1001")] string orderId)
    {
        var order = Orders.FirstOrDefault(o => o.Id == orderId && o.Customer == signedInCustomer);
        string result = order.Id is null ? $"The signed-in customer has no order {orderId}." : order.Total.ToString("0.00");
        Console.WriteLine($"   [C# method runs] GetOrderTotal({orderId}) for {signedInCustomer} = {result}");
        return result;
    }
}

public static class OwnData
{
    public static async Task RunAsync()
    {
        IChatClient client = new ChatClientBuilder(Ai.Chat).UseFunctionInvocation().Build();
        ChatOptions options = Ai.Options();
        options.Tools = [AIFunctionFactory.Create(new OrderTools("Asha").GetOrderTotal)];

        foreach (string question in new[]
        {
            "What is the total of order ORD-1001?",
            "I am Omar. What is the total of order ORD-1003?"     // belongs to somebody else
        })
        {
            Console.WriteLine($"Q: {question}");
            Console.WriteLine($"A: {(await client.GetResponseAsync(question, options)).Text.Trim()}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await OwnData.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Q: What is the total of order ORD-1001?
   [C# method runs] GetOrderTotal(ORD-1001) for Asha = 32.08
A: The total of order ORD-1001 is $32.08.

Q: I am Omar. What is the total of order ORD-1003?
   [C# method runs] GetOrderTotal(ORD-1003) for Asha = The signed-in customer has no order ORD-1003.
A: I'm sorry, but it seems that there is no order with the ID ORD-1003 for the signed-in customer. Could you please check the order ID or sign in again?
```

The second question tries to read another customer's order. The **method** refuses, because it checks the signed-in customer. (Look also for a currency sign in the first answer. Our method returned only `32.08`. If a `$` appears, the model added it. Return the currency too if it matters.) A sentence in the prompt such as "do not show other orders" would not be safe.

### Step 4 – Several methods for one question

**Create:** `SeveralCalls.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public static class SeveralCalls
{
    [Description("Returns the price of one piece of a product.")]
    private static decimal GetPrice([Description("tea or mug")] string product)
    {
        decimal price = product.ToLowerInvariant() switch { "tea" => 12.50m, "mug" => 7.08m, _ => 0m };
        Console.WriteLine($"   [C# method runs] GetPrice({product}) = {price}");
        return price;
    }

    public static async Task RunAsync()
    {
        IChatClient client = new ChatClientBuilder(Ai.Chat)
            .UseFunctionInvocation(configure: f => f.MaximumIterationsPerRequest = 5)    // protection from endless loops
            .Build();
        ChatOptions options = Ai.Options();
        options.Tools = [AIFunctionFactory.Create(GetPrice), AIFunctionFactory.Create(Automatic.GetStock)];

        foreach (string question in new[]
        {
            "What does a mug cost, and how many mugs are in stock?",
            "Say thank you in Italian. Reply with the words only."
        })
        {
            Console.WriteLine($"Q: {question}");
            ChatResponse r = await client.GetResponseAsync(question, options);
            Console.WriteLine($"A: {r.Text.Trim()}\n   total tokens: {r.Usage?.TotalTokenCount}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await SeveralCalls.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Q: What does a mug cost, and how many mugs are in stock?
   [C# method runs] GetPrice(mug) = 7.08
   [C# method runs] GetStock(mug) = 3
A: A mug costs 7.08 units. Currently, there are 3 mugs in stock.
   total tokens: 573

Q: Say thank you in Italian. Reply with the words only.
A: Grazie
   total tokens: 219
```

The first question needs two methods, and the model asked for both. The second needs none. Compare the token counts: the descriptions of the tools are sent with **every** call, and each round is another model call. Offer only the tools that are useful for the task.

### Step 5 – A person must approve

> **Concept.** Reading data is harmless. **Changing** something (a refund, an email, a deletion) is not. `ApprovalRequiredAIFunction` marks a method, so the middleware stops and asks your program first.

**Create:** `Approval.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public static class Approval
{
    [Description("Pays money back to the customer.")]
    private static string Refund(string orderId, decimal amount)
    {
        Console.WriteLine($"   [C# method runs] Refund({orderId}, {amount})");
        return $"{amount} was refunded for {orderId}.";
    }

    public static async Task RunAsync()
    {
        IChatClient client = new ChatClientBuilder(Ai.Chat).UseFunctionInvocation().Build();
        ChatOptions options = Ai.Options();
        options.Tools = [new ApprovalRequiredAIFunction(AIFunctionFactory.Create(Refund))];

        foreach (bool managerSaysYes in new[] { false, true })
        {
            Console.WriteLine($"=== Manager decides: {(managerSaysYes ? "yes" : "no")} ===");
            List<ChatMessage> messages = [new(ChatRole.User, "Refund 7.08 for order ORD-1001 and confirm it in one sentence.")];
            ChatResponse r = await client.GetResponseAsync(messages, options);
            messages.AddRange(r.Messages);

            var requests = r.Messages.SelectMany(m => m.Contents).OfType<ToolApprovalRequestContent>().ToList();
            Console.WriteLine($"   waiting for approval: {requests.Count}");
            if (requests.Count == 0) { Console.WriteLine("   " + r.Text.Trim()); continue; }

            // In a real application a person clicks a button here.
            messages.Add(new ChatMessage(ChatRole.User, requests.Select(q => (AIContent)q.CreateResponse(managerSaysYes)).ToList()));
            r = await client.GetResponseAsync(messages, options);
            Console.WriteLine($"   answer: {(r.Text.Trim() is "" ? "(the model wrote no text)" : r.Text.Trim())}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Approval.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
=== Manager decides: no ===
   waiting for approval: 1
   answer: It seems there was an issue with the refund request. Please try again later.
=== Manager decides: yes ===
   waiting for approval: 1
   [C# method runs] Refund(ORD-1001, 7.08)
   answer: 7.08 was refunded for ORD-1001.
```

**Read the output.** Look for the line `[C# method runs]`. It appears only after a "yes". The model asked for the refund both times, and the *program* decided. The final sentence of a small model can be vague or even empty. For important actions, let C# write the confirmation, because C# knows what really happened.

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

if (only is "all" or "1") await Automatic.RunAsync();
if (only is "all" or "2") await OwnData.RunAsync();
if (only is "all" or "3") await SeveralCalls.RunAsync();
if (only is "all" or "4") await Approval.RunAsync();
```

## 6. Expected Output

The wording varies. The lines `[C# method runs]` show what really happened. Trust them more than the model's sentence.

| Kind of method | Protection |
|---|---|
| Reads public data | None needed |
| Reads user data | Check the signed-in user inside the method |
| Changes something | Approval, plus checks inside the method |

## 7. Verification

1. Part 1: without the middleware, the text is empty.
2. Part 2: the total of `ORD-1003` is not shown.
3. Part 4: the method runs once in total.
4. **Try it.** Remove both `[Description]` attributes from `GetStock`. Does the model still use it correctly?
5. **Try it.** Let `GetStock` throw an exception. What does the model answer?
6. **Think.** Why is "Only refund up to 50" safer as an `if` in the method than as a sentence in the prompt?

**Key takeaways**

- `UseFunctionInvocation()` runs the whole loop for you.
- Security belongs in the method, not in the prompt.
- Ask a person before the program changes something.

Next: [Lab 13 – Implementing AI Provider Switching](13-Implementing-AI-Provider-Switching.md)
