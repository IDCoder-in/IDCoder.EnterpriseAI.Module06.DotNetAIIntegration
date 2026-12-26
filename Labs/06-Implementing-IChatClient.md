# Lab 06 – Implementing IChatClient

## 1. Context

`IChatClient` is the chat contract in Microsoft.Extensions.AI. Application services depend on that interface. Dependency injection supplies the Groq, OpenAI, or Ollama implementation.

This lab registers `IChatClient` in a Web API and uses it from `OrdersController` to explain `ORD-1001`.

## 2. Goal

Create a .NET 10 Web API named `ChatClientApi`.

When the API is running, `GET /api/orders/ORD-1001/summary` must return HTTP 200, the order total `32.08`, and a non-empty model summary.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module06\Lab06
cd C:\LearnPath\Module06\Lab06
dotnet new webapi -n ChatClientApi -f net10.0 --use-controllers
cd ChatClientApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\ChatClientApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Register IChatClient

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
app.MapControllers();
app.Run();

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

### Step 3 – Create OrdersController

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace ChatClientApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController(IChatClient chatClient) : ControllerBase
{
    [HttpGet("{orderId}/summary")]
    public async Task<IActionResult> GetSummary(string orderId, CancellationToken cancellationToken)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        ChatResponse response = await chatClient.GetResponseAsync(
            "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.",
            cancellationToken: cancellationToken);

        return Ok(new
        {
            orderId = "ORD-1001",
            customerName = "Northwind Retail",
            total = 32.08m,
            summary = response.Text
        });
    }
}
```

The controller depends on `IChatClient`. It does not mention Groq, OpenAI, or Ollama.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5305
```

```powershell
curl.exe -i http://localhost:5305/api/orders/ORD-1001/summary
curl.exe -i http://localhost:5305/api/orders/ORD-9999/summary
```

## 6. Expected Output

The summary text varies. The first response must look similar to:

```text
HTTP/1.1 200 OK

{"orderId":"ORD-1001","customerName":"Northwind Retail","total":32.08,"summary":"Order ORD-1001 for Northwind Retail totals 32.08."}
```

The second response must return HTTP 404.

## 7. Verification

1. Confirm `GET /api/orders/ORD-1001/summary` returns 200, total `32.08`, and a non-empty summary.
2. Confirm `GET /api/orders/ORD-9999/summary` returns 404.
3. Confirm `OrdersController` depends on `IChatClient`.
4. Confirm a hosted key is not stored in source files.
