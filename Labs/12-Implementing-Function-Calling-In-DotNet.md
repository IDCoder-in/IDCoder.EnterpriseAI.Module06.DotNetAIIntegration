# Lab 12 – Implementing Function Calling in .NET

## 1. Context

A model cannot read the order store. **Function calling** lets the model request `GetOrderTotal`. Microsoft.Extensions.AI can invoke that C# method automatically when `UseFunctionInvocation()` is added to the client pipeline.

This lab looks up `ORD-1001` through a tool and returns total `32.08`.

## 2. Goal

Create a .NET 10 Web API named `FunctionCallingApi`.

When the API is running, `GET /api/orders/ORD-1001/total` must return HTTP 200 and a payload that includes tool result `32.08`.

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
mkdir C:\LearnPath\Module06\Lab12
cd C:\LearnPath\Module06\Lab12
dotnet new webapi -n FunctionCallingApi -f net10.0 --use-controllers
cd FunctionCallingApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\FunctionCallingApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the order tool

Create `Services\OrderTools.cs`:

```csharp
using System.ComponentModel;

namespace FunctionCallingApi.Services;

public static class OrderTools
{
    [Description("Returns the total for a Northwind Retail order.")]
    public static decimal GetOrderTotal(string orderId) =>
        string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase) ? 32.08m : 0m;
}
```

### Step 3 – Register a function-invoking chat client

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<IChatClient>(_ =>
    new ChatClientBuilder(CreateChatClient())
        .UseFunctionInvocation()
        .Build());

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
using FunctionCallingApi.Services;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace FunctionCallingApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController(IChatClient chatClient) : ControllerBase
{
    [HttpGet("{orderId}/total")]
    public async Task<IActionResult> GetTotal(string orderId, CancellationToken cancellationToken)
    {
        ChatOptions options = new()
        {
            Tools = [AIFunctionFactory.Create(OrderTools.GetOrderTotal)]
        };

        ChatResponse response = await chatClient.GetResponseAsync(
            $"What is the total for order {orderId}? Use GetOrderTotal.",
            options,
            cancellationToken);

        decimal toolTotal = OrderTools.GetOrderTotal(orderId);
        return Ok(new
        {
            orderId,
            toolTotal,
            reply = response.Text
        });
    }
}
```

The API always reports the C# tool result. The model reply is included so you can see the function-calling turn.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5311
```

```powershell
curl.exe -i http://localhost:5311/api/orders/ORD-1001/total
```

## 6. Expected Output

The reply text varies. The response must look similar to:

```text
HTTP/1.1 200 OK

{"orderId":"ORD-1001","toolTotal":32.08,"reply":"The total for ORD-1001 is 32.08."}
```

## 7. Verification

1. Confirm `toolTotal` is `32.08` for `ORD-1001`.
2. Confirm the reply is not empty.
3. Confirm `GET /api/orders/ORD-9999/total` returns `toolTotal` `0`.
4. Confirm the chat client pipeline uses `UseFunctionInvocation()`.
