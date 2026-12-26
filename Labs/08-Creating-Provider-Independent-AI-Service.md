# Lab 08 – Creating a Provider-Independent AI Service

## 1. Context

Controllers should not know how a model is created. A **provider-independent AI service** accepts business input, calls `IChatClient`, and returns a business result.

This lab adds `IOrderAssistant` so `GET /api/orders/ORD-1001/advice` can return packing advice for Northwind Retail without mentioning Groq, OpenAI, or Ollama in the controller.

## 2. Goal

Create a .NET 10 Web API named `OrderAssistantApi`.

When the API is running, `GET /api/orders/ORD-1001/advice` must return HTTP 200, total `32.08`, and non-empty advice.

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
mkdir C:\LearnPath\Module06\Lab08
cd C:\LearnPath\Module06\Lab08
dotnet new webapi -n OrderAssistantApi -f net10.0 --use-controllers
cd OrderAssistantApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderAssistantApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the assistant service

Create `Services\IOrderAssistant.cs`:

```csharp
namespace OrderAssistantApi.Services;

public interface IOrderAssistant
{
    Task<string> GetAdviceAsync(string orderId, decimal total, CancellationToken cancellationToken);
}
```

Create `Services\OrderAssistant.cs`:

```csharp
using Microsoft.Extensions.AI;

namespace OrderAssistantApi.Services;

public sealed class OrderAssistant(IChatClient chatClient) : IOrderAssistant
{
    public async Task<string> GetAdviceAsync(string orderId, decimal total, CancellationToken cancellationToken)
    {
        ChatResponse response = await chatClient.GetResponseAsync(
            $"Give one packing sentence for order {orderId} with total {total:0.00} for Northwind Retail.",
            cancellationToken: cancellationToken);
        return response.Text ?? string.Empty;
    }
}
```

### Step 3 – Register services

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using OrderAssistantApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());
builder.Services.AddSingleton<IOrderAssistant, OrderAssistant>();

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
using OrderAssistantApi.Services;

namespace OrderAssistantApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController(IOrderAssistant assistant) : ControllerBase
{
    [HttpGet("{orderId}/advice")]
    public async Task<IActionResult> GetAdvice(string orderId, CancellationToken cancellationToken)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        string advice = await assistant.GetAdviceAsync("ORD-1001", 32.08m, cancellationToken);
        return Ok(new { orderId = "ORD-1001", total = 32.08m, advice });
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5307
```

```powershell
curl.exe -i http://localhost:5307/api/orders/ORD-1001/advice
```

## 6. Expected Output

The advice text varies. The response must look similar to:

```text
HTTP/1.1 200 OK

{"orderId":"ORD-1001","total":32.08,"advice":"Pack the tea and mug together for ORD-1001."}
```

## 7. Verification

1. Confirm the advice response returns 200, total `32.08`, and non-empty advice.
2. Confirm `OrdersController` depends on `IOrderAssistant`.
3. Confirm `OrderAssistant` depends on `IChatClient`.
4. Confirm `GET /api/orders/ORD-9999/advice` returns 404.
