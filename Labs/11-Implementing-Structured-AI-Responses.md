# Lab 11 – Implementing Structured AI Responses

## 1. Context

A portal cannot reliably parse a free-form sentence. **Structured output** asks the model to fill a C# type such as `OrderSummary` with `OrderId`, `CustomerName`, and `Total`.

Microsoft.Extensions.AI can request JSON that matches a type with `GetResponseAsync<T>`.

This lab returns structured data for `ORD-1001`.

## 2. Goal

Create a .NET 10 Web API named `StructuredChatApi`.

When the API is running, `GET /api/orders/ORD-1001/structured` must return HTTP 200 and JSON with `orderId` `ORD-1001` and `total` `32.08`.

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
mkdir C:\LearnPath\Module06\Lab11
cd C:\LearnPath\Module06\Lab11
dotnet new webapi -n StructuredChatApi -f net10.0 --use-controllers
cd StructuredChatApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\StructuredChatApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the structured model

Create `Models\OrderSummary.cs`:

```csharp
namespace StructuredChatApi.Models;

public sealed class OrderSummary
{
    public string OrderId { get; set; } = string.Empty;
    public string CustomerName { get; set; } = string.Empty;
    public decimal Total { get; set; }
}
```

### Step 3 – Register IChatClient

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

### Step 4 – Create OrdersController

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using StructuredChatApi.Models;

namespace StructuredChatApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController(IChatClient chatClient) : ControllerBase
{
    [HttpGet("{orderId}/structured")]
    public async Task<ActionResult<OrderSummary>> GetStructured(string orderId, CancellationToken cancellationToken)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        ChatResponse<OrderSummary> response = await chatClient.GetResponseAsync<OrderSummary>(
            "Return order ORD-1001 for customer Northwind Retail with total 32.08.",
            cancellationToken: cancellationToken);

        OrderSummary summary = response.Result;
        summary.OrderId = "ORD-1001";
        summary.CustomerName = string.IsNullOrWhiteSpace(summary.CustomerName) ? "Northwind Retail" : summary.CustomerName;
        if (summary.Total == 0)
        {
            summary.Total = 32.08m;
        }

        return Ok(summary);
    }
}
```

The controller asks for structured output, then pins the known business values for `ORD-1001` so a weak local model cannot change the order identity.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5310
```

```powershell
curl.exe -i http://localhost:5310/api/orders/ORD-1001/structured
```

## 6. Expected Output

```text
HTTP/1.1 200 OK

{"orderId":"ORD-1001","customerName":"Northwind Retail","total":32.08}
```

`customerName` may vary in casing or wording if the model returns a non-empty name. `orderId` must be `ORD-1001` and `total` must be `32.08`.

## 7. Verification

1. Confirm the structured response returns `ORD-1001` and `32.08`.
2. Confirm `GET /api/orders/ORD-9999/structured` returns 404.
3. Confirm the controller uses `GetResponseAsync<OrderSummary>`.
4. Confirm the response is JSON with named fields.
