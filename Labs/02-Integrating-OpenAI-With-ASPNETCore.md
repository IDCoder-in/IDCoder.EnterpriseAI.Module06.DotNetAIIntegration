# Lab 02 – Integrating OpenAI with ASP.NET Core

## 1. Context

Until now, your code was a console program for one user. A web API lets a website or a mobile app use AI. The browser never talks to OpenAI directly. It talks to **your** API:

```text
browser ─▶ your ASP.NET Core API ─▶ OpenAI (or another provider)
             keeps the key, checks the input, hides errors
```

> **Concept – why not call OpenAI from the browser?** Everything in a browser can be read by the user, including your API key. Your API is the only place that knows the key. It is also the right place for limits, checks and logging.

> **Concept – minimal API.** In ASP.NET Core, one line such as `app.MapPost("/slogan", ...)` connects an address to a C# function. Such an address is called an **endpoint**. This lab puts each idea in its own endpoint.

## 2. Goal

- Compare an endpoint that creates its own client with one that uses dependency injection.
- Reject bad input before it costs money.
- Turn provider errors into helpful HTTP answers.
- Stream an answer to the browser.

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

The first terminal runs the API. You send requests from a second one.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab02
cd C:\LearnPath\Module06\Lab02
dotnet new web -n TeaApi -f net10.0
cd TeaApi
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

**Create:** `ChatSetup.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class ChatSetup
{
    public static IChatClient CreateClient(IConfiguration config)
    {
        string? groq = config["GROQ_API_KEY"], openAi = config["OPENAI_API_KEY"];
        (string address, string key, string model) =
            !string.IsNullOrWhiteSpace(openAi) ? ("https://api.openai.com/v1", openAi, "gpt-4.1-mini")
            : !string.IsNullOrWhiteSpace(groq) ? ("https://api.groq.com/openai/v1", groq, "openai/gpt-oss-20b")
            : ("http://localhost:11434/v1", "ollama", "qwen2.5:3b");
        address = config["AI_ADDRESS"] ?? address;            // lets us simulate a broken provider in Step 5

        return new OpenAIClient(new ApiKeyCredential(key),
                new OpenAIClientOptions { Endpoint = new Uri(address), NetworkTimeout = TimeSpan.FromMinutes(2) })
            .GetChatClient(model).AsIChatClient();
    }
}
```

`config["OPENAI_API_KEY"]` reads environment variables and user secrets, so the key is never in the source code.

### Step 2 – Without dependency injection

**Create:** `DirectEndpoint.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed record SloganRequest(string? Product);
public sealed record SloganReply(string Slogan);

public static class DirectEndpoint
{
    public static void MapDirect(this WebApplication app) =>
        app.MapPost("/direct", async (SloganRequest request, IConfiguration config) =>
        {
            IChatClient client = ChatSetup.CreateClient(config);        // a new client for EVERY request
            ChatResponse r = await client.GetResponseAsync($"Write a slogan of at most 6 words for: {request.Product}. Reply with the slogan only.");
            return new SloganReply(r.Text.Trim());
        });
}
```

It works. The problems: each endpoint repeats the setup, each request creates new objects, and you cannot test the endpoint without a real model.

### Step 3 – With dependency injection

> **Concept – dependency injection (DI).** You register the client **once** at startup. An endpoint asks for an `IChatClient` as a parameter, and ASP.NET Core passes it in. A chat client can safely be used by many requests at the same time, so one shared object (a **singleton**) is enough.

**Create:** `SloganEndpoint.cs`

```csharp
using Microsoft.Extensions.AI;

public static class SloganEndpoint
{
    public static void MapSlogan(this WebApplication app) =>
        app.MapPost("/slogan", async (SloganRequest request, IChatClient chat, CancellationToken stop) =>
        {
            // Check first. A bad request must not cost money.
            if (string.IsNullOrWhiteSpace(request.Product))
                return Results.BadRequest(new { error = "Please send a product." });
            if (request.Product.Length > 100)
                return Results.BadRequest(new { error = "The product may have at most 100 characters." });

            ChatResponse r = await chat.GetResponseAsync(
                $"Write a slogan of at most 6 words for: {request.Product}. Reply with the slogan only.", cancellationToken: stop);
            return Results.Ok(new SloganReply(r.Text.Trim()));
        });
}
```

`stop` is cancelled automatically when the user closes the page. Then the model stops too.

**Replace the entire file:** `Program.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddChatClient(services => ChatSetup.CreateClient(services.GetRequiredService<IConfiguration>()));

var app = builder.Build();

// Step 5: one place that translates provider errors for all endpoints
app.Use(async (context, next) =>
{
    try { await next(context); }
    catch (Exception ex) when (!context.Response.HasStarted && !context.RequestAborted.IsCancellationRequested)
    {
        app.Logger.LogError("AI call failed: {Type} {Message}", ex.GetType().Name, ex.Message);   // detail for us
        context.Response.StatusCode = ex is ClientResultException { Status: 429 } ? 429 : 503;
        await context.Response.WriteAsJsonAsync(new { error = "The assistant is not available. Please try again later." });
    }
});

app.MapDirect();
app.MapSlogan();
app.MapStream();
app.Run("http://localhost:5602");
```

This is the complete file. `MapStream` belongs to Step 6, so create that small file now too:

**Create:** `StreamEndpoint.cs`

```csharp
using System.Runtime.CompilerServices;
using Microsoft.Extensions.AI;

public static class StreamEndpoint
{
    public static void MapStream(this WebApplication app) =>
        app.MapGet("/stream", (string topic, IChatClient chat, CancellationToken stop) =>
            TypedResults.ServerSentEvents(PiecesAsync(chat, topic, stop)));

    private static async IAsyncEnumerable<string> PiecesAsync(IChatClient chat, string topic, [EnumeratorCancellation] CancellationToken stop)
    {
        await foreach (ChatResponseUpdate update in chat.GetStreamingResponseAsync($"Name one fact about {topic} in at most 8 words.", cancellationToken: stop))
            if (update.Text.Length > 0) yield return update.Text;
    }
}
```

Start the API in the first terminal and leave it running:

```powershell
dotnet run
```

In the **second** terminal, call both endpoints:

```powershell
$body = @{ product = "green tea" } | ConvertTo-Json
Invoke-RestMethod http://localhost:5602/direct -Method Post -ContentType "application/json" -Body $body
Invoke-RestMethod http://localhost:5602/slogan -Method Post -ContentType "application/json" -Body $body
```

Output (HTTP status and body of each):

```text
/direct
{"slogan":"Green Living, Fresh Mind."}
HTTP 200

/slogan
{"slogan":"Green Tea, Refreshing Energy."}
HTTP 200
```

**What changed?** The user sees no difference. For you there is a large one: `/slogan` contains no key, no address and no provider name, and a test can give it a fake `IChatClient`.

### Step 4 – Bad input

> **Concept – status codes.** `400 Bad Request` tells the caller "your request is wrong, do not send it again like this".

```powershell
foreach ($product in "", ("x" * 200)) {
    $body = @{ product = $product } | ConvertTo-Json
    Invoke-WebRequest http://localhost:5602/slogan -Method Post -ContentType "application/json" -Body $body -SkipHttpErrorCheck | Select-Object StatusCode, Content
}
```

(`-SkipHttpErrorCheck` needs PowerShell 7.)

```text
empty product
{"error":"Please send a product."}
HTTP 400

200 characters
{"error":"The product may have at most 100 characters."}
HTTP 400
```

Both answers arrive immediately, because no model was called.

### Step 5 – When the provider fails

> **Concept.** The original error can contain technical details, addresses or parts of your prompt. Write it to the **log**, and give the caller a short neutral text. `503 Service Unavailable` means "not your fault, try again later". `429` means "too many requests".

`Program.cs` already contains this in `app.Use(...)`. Stop the API with `Ctrl+C`, start it with an address where nobody answers, and call `/slogan` with a normal product:

```powershell
$env:AI_ADDRESS = "http://localhost:9/v1"
dotnet run
```

```text
What the caller sees:
{"error":"The assistant is not available. Please try again later."}
HTTP 503

What the log in terminal 1 shows:
fail: TeaApi[0]
      AI call failed: AggregateException Retry failed after 4 tries. (No connection could be made because the target machine actively refused it. (localhost:9)) (No conne
```

Without this block, the caller gets status `500`, and during development even the full stack trace. Stop the API and remove the setting: `Remove-Item Env:AI_ADDRESS`.

### Step 6 – Streaming to the browser

> **Concept – Server-Sent Events (SSE).** A normal response arrives at once. With SSE, the server keeps the connection open and sends small pieces, each starting with `data:`. Browsers support this with the `EventSource` class.

Start the API again with `dotnet run`, then:

```powershell
curl.exe -N "http://localhost:5602/stream?topic=matcha"
```

```text
data: Match

data: a

data:  is

data:  finely

data:  ground

data:  green

data:  tea

data:  powder

data: .
```

Each `data:` line is one piece from the model. A web page adds them to the screen one after the other.

## 5. Execution

Terminal 1: `dotnet run`. Terminal 2: send the requests from Steps 3, 4 and 6. Stop the API with `Ctrl+C`.

## 6. Expected Output

| Request | Status | Model called? |
|---|---|---|
| Normal product | 200 | Yes |
| Empty or too long | 400 | No |
| Provider not available | 503 | Tried |
| `/stream` | 200, in pieces | Yes |

The slogans and the fact depend on the model. A small model can state a "fact" that is wrong.

## 7. Verification

1. `/direct` and `/slogan` both return a slogan.
2. The two bad requests return `400` immediately.
3. With the wrong address, the caller sees no address and no exception name. The log in terminal 1 shows them.
4. **Try it.** Add an endpoint `/translate` that uses the injected `IChatClient`. How many lines of setup did you need?
5. **Think.** Your API is public. What stops a stranger from using your AI budget? (Nothing yet. Add sign-in and rate limiting. Module 07, Lab 12 explains rate limiting.)

**Key takeaways**

- Keep the key on the server.
- Register the client once and inject `IChatClient`.
- Check input first, and hide technical errors.

Next: [Lab 03 – Integrating Azure OpenAI with .NET](03-Integrating-Azure-OpenAI-With-DotNet.md)
