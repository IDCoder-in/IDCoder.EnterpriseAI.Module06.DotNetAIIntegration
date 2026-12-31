# Lab 10 – Implementing Conversation History

## 1. Context

A model has **no memory**. Each call starts from zero. A chat application *looks* as if it remembers, because it sends the earlier messages again with every new question.

> **Concept – a colleague who forgets everything.** Imagine a helpful colleague who forgets the conversation after each answer. You keep a notebook with everything that was said and hand it over before each question. The notebook is the **conversation history**, and carrying it is **your** job.

```text
Turn 1 sends: [system] [user 1]
Turn 2 sends: [system] [user 1] [answer 1] [user 2]
Turn 3 sends: [system] [user 1] [answer 1] [user 2] [answer 2] [user 3]
```

The list grows with each turn, so each turn costs more than the last one. At some point it no longer fits the context window. Then you must decide what to forget.

## 2. Goal

- See a follow-up question fail without history and work with it.
- Measure how the cost grows.
- Limit the history in two ways, and see what each one forgets.
- Keep the conversations of different users apart.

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
mkdir C:\LearnPath\Module06\Lab10
cd C:\LearnPath\Module06\Lab10
dotnet new console -n ConversationHistory -f net10.0
cd ConversationHistory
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

### Step 2 – Without and with history

**Create:** `Memory.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Memory
{
    private static readonly string[] Turns = ["My name is Asha and I love green tea.", "What is my name?", "Which tea do I love?"];

    public static async Task RunAsync()
    {
        Console.WriteLine("=== WITHOUT history ===");
        foreach (string turn in Turns)
            Console.WriteLine($"User: {turn}\nAI  : {await Ai.AskAsync(turn, "Answer in one short sentence.", maxTokens: 60)}");

        Console.WriteLine("\n=== WITH history ===");
        List<ChatMessage> history = [new(ChatRole.System, "Answer in one short sentence.")];
        foreach (string turn in Turns)
        {
            history.Add(new(ChatRole.User, turn));                                   // 1. add the question
            ChatResponse r = await Ai.Chat.GetResponseAsync(history, Ai.Options(maxTokens: 60)); // 2. send everything
            history.AddRange(r.Messages);                                            // 3. add the answer
            Console.WriteLine($"User: {turn}\nAI  : {r.Text.Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Memory.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
=== WITHOUT history ===
User: My name is Asha and I love green tea.
AI  : How can I assist you further regarding green tea, Asha?
User: What is my name?
AI  : Your name is not provided in this conversation. Please provide your name or continue for further assistance.
User: Which tea do I love?
AI  : The tea you love would depend on your personal taste preferences and experiences.

=== WITH history ===
User: My name is Asha and I love green tea.
AI  : It's wonderful that you, Asha, love green tea!
User: What is my name?
AI  : Your name is Asha based on the information you provided earlier.
User: Which tea do I love?
AI  : You love green tea.
```

The three numbered lines are the whole technique. Forgetting step 3 is a common bug: the model then sees its user talking without ever getting an answer.

### Step 3 – The history has a price

**Create:** `Growth.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Growth
{
    public static async Task RunAsync()
    {
        List<ChatMessage> history = [new(ChatRole.System, "Answer in one short sentence.")];
        long total = 0;
        string[] questions = ["What is green tea?", "What is black tea?", "What is oolong?", "What is matcha?", "What is chai?"];
        for (int i = 0; i < questions.Length; i++)
        {
            history.Add(new(ChatRole.User, questions[i]));
            ChatResponse r = await Ai.Chat.GetResponseAsync(history, Ai.Options(maxTokens: 60));
            history.AddRange(r.Messages);
            long input = r.Usage?.InputTokenCount ?? 0;
            total += input;
            Console.WriteLine($"turn {i + 1}: {input,4} input tokens {new string('#', (int)(input / 10))}");
        }
        Console.WriteLine($"total: {total} input tokens for 5 short questions");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Growth.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
turn 1:   24 input tokens ##
turn 2:   61 input tokens ######
turn 3:   98 input tokens #########
turn 4:  140 input tokens ##############
turn 5:  180 input tokens ##################
total: 503 input tokens for 5 short questions
```

Each question is about the same length, but the input grows, because everything before it is sent again.

### Step 4 – Limit the history: a sliding window

> **Concept.** A **sliding window** keeps the system message and only the newest messages. It is simple and cheap. Everything older is forgotten completely.

**Create:** `SlidingWindow.cs`

```csharp
using Microsoft.Extensions.AI;

public static class SlidingWindow
{
    public static List<ChatMessage> Keep(List<ChatMessage> history, int newest)
    {
        List<ChatMessage> rest = history.Where(m => m.Role != ChatRole.System).TakeLast(newest).ToList();
        // Start with a user message: an answer without its question confuses the model.
        while (rest.Count > 0 && rest[0].Role != ChatRole.User) rest.RemoveAt(0);
        return [.. history.Where(m => m.Role == ChatRole.System), .. rest];
    }

    public static List<ChatMessage> LongChat() =>
    [
        new(ChatRole.System, "You are a tea shop assistant. Answer in one short sentence."),
        new(ChatRole.User, "I am Asha. I am allergic to nuts."),
        new(ChatRole.Assistant, "Thank you, Asha. I will remember that you are allergic to nuts."),
        new(ChatRole.User, "Do you sell green tea?"),
        new(ChatRole.Assistant, "Yes, we sell green tea."),
        new(ChatRole.User, "And mugs?"),
        new(ChatRole.Assistant, "Yes, we also sell mugs in blue and white."),
        new(ChatRole.User, "Which allergy did I tell you about?")
    ];

    public static async Task RunAsync()
    {
        foreach (int newest in new[] { 7, 3 })
        {
            List<ChatMessage> messages = Keep(LongChat(), newest);
            ChatResponse r = await Ai.Chat.GetResponseAsync(messages, Ai.Options(maxTokens: 60));
            Console.WriteLine($"newest {newest}: {messages.Count} messages, {r.Usage?.InputTokenCount} tokens -> {r.Text.Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await SlidingWindow.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
newest 7: 8 messages, 120 tokens -> You told me about your nut allergy, Asha.
newest 3: 4 messages, 60 tokens -> Could you please provide more context or information about which allergy you are referring to?
```

**Read the output.** With 3 messages the call is cheaper, but the **allergy** is gone. What is old is not always unimportant.

### Step 5 – Limit the history: a summary

> **Concept.** Before old messages are deleted, let the model write a short summary of them, and put it in the system message. This costs one extra call, and keeps the important facts.

**Create:** `WithSummary.cs`

```csharp
using Microsoft.Extensions.AI;

public static class WithSummary
{
    public static async Task RunAsync()
    {
        List<ChatMessage> chat = SlidingWindow.LongChat();
        string old = string.Join("\n", chat.Skip(1).SkipLast(3).Select(m => $"{m.Role}: {m.Text}"));

        string summary = await Ai.AskAsync($"""
            Write one sentence with the facts about the user that a shop must remember
            (name, health information, wishes). Use only what the user said.

            {old}
            """, maxTokens: 60);
        Console.WriteLine($"Summary: {summary}\n");

        List<ChatMessage> messages =
        [
            new(ChatRole.System, $"{chat[0].Text}\nKnown about the user: {summary}"),
            .. chat.TakeLast(3)
        ];
        ChatResponse r = await Ai.Chat.GetResponseAsync(messages, Ai.Options(maxTokens: 60));
        Console.WriteLine($"{messages.Count} messages, {r.Usage?.InputTokenCount} tokens -> {r.Text.Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WithSummary.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Summary: Asha, who is allergic to nuts, has informed the shop that she is, and I will remember this information when stocking or recommending products.

4 messages, 92 tokens -> Asha is allergic to nuts.
```

The recent messages are complete, and the older ones survive as one sentence. A summary can contain errors. Keep safety information such as an allergy in your **database**, and add it to every call.

### Step 6 – One history for each conversation

> **Concept.** A web server talks to many users at once. If they share one list, one user can see facts of another one. Store the history under a **conversation id**.

**Create:** `ManyUsers.cs`

```csharp
using System.Collections.Concurrent;
using Microsoft.Extensions.AI;

public static class ManyUsers
{
    private static readonly ConcurrentDictionary<string, List<ChatMessage>> Conversations = new();

    private static async Task<string> SendAsync(string conversationId, string text)
    {
        List<ChatMessage> history = Conversations.GetOrAdd(conversationId,
            _ => [new(ChatRole.System, "Answer in one short sentence.")]);
        history.Add(new(ChatRole.User, text));
        ChatResponse r = await Ai.Chat.GetResponseAsync(history, Ai.Options(maxTokens: 60));
        history.AddRange(r.Messages);
        return r.Text.Trim();
    }

    public static async Task RunAsync()
    {
        await SendAsync("chat-A", "My favourite colour is red.");
        await SendAsync("chat-B", "My favourite colour is blue.");
        Console.WriteLine("chat-A: " + await SendAsync("chat-A", "What is my favourite colour?"));
        Console.WriteLine("chat-B: " + await SendAsync("chat-B", "What is my favourite colour?"));
        Console.WriteLine("chat-C: " + await SendAsync("chat-C", "What is my favourite colour?"));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await ManyUsers.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
chat-A: Your favourite colour is red.
chat-B: Your favourite colour is blue.
chat-C: Your favourite colour is purple.
```

**Read the output.** A and B are kept apart. Conversation C never named a colour, but look at its answer: in our run the model simply **invented** one. An empty history does not make a model say "I do not know".

This dictionary is lost when the program restarts. Real applications keep the history in a database or in Redis. Also check that a conversation id **belongs to the signed-in user**.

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

if (only is "all" or "1") await Memory.RunAsync();
if (only is "all" or "2") await Growth.RunAsync();
if (only is "all" or "3") await SlidingWindow.RunAsync();
if (only is "all" or "4") await WithSummary.RunAsync();
if (only is "all" or "5") await ManyUsers.RunAsync();
```

## 6. Expected Output

| Strategy | Tokens | Remembers old facts? | Use it for |
|---|---|---|---|
| Send everything | Grow each turn | Yes | Short chats |
| Sliding window | Limited | No | Independent questions |
| Summary + newest | Limited, plus one extra call | The important ones | Long support chats |

## 7. Verification

1. Part 1: without history the name is unknown. With history it is Asha.
2. Part 2: the number of tokens grows in each turn.
3. Part 3: the small window loses the allergy. Part 4 keeps it.
4. Part 5: three conversations do not mix.
5. **Try it.** In part 1, remove the line with step 3. What changes?
6. **Try it.** MEAI has ready-made versions: `MessageCountingChatReducer` and `SummarizingChatReducer`. Replace `SlidingWindow.Keep` with the first one.

**Key takeaways**

- The model forgets. Your application remembers.
- Long histories cost money and time, so limit them on purpose.
- Keep important facts in your database, not only in the chat.

Next: [Lab 11 – Implementing Structured AI Responses](11-Implementing-Structured-AI-Responses.md)
