# Lab 12 – Implementing Function Calling in .NET

## 1. Context

A model cannot read the order store. **Function calling** lets the model request `GetOrderTotal`. Microsoft.Extensions.AI can invoke that C# method automatically when `UseFunctionInvocation()` is added to the client pipeline.

This lab looks up live SQL Server orders through a tool. `ORD-1001` returns total `32.08`. `ORD-1002` returns the Contoso Cafe total. Unknown order `ORD-9999` returns 404 before the model is called. The API always reports the C# tool result so a small local model cannot hide the SQL total.

## 2. Goal

Create a .NET 10 Web API named `FunctionCallingApi`.

When the API is running:

- `GET /api/orders/ORD-1001/total` returns HTTP 200 and a payload that includes tool result `32.08`
- `GET /api/orders/ORD-1002/total` returns HTTP 200 and the Contoso Cafe tool total
- `GET /api/orders/ORD-9999/total` returns HTTP 404

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
$env:GROQ_API_KEY = "<your-groq-key>"
```

If a container does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

Wait until SQL Server accepts connections. This lab is self-contained.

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
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the order store and tool

Create `Services\OrderStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace FunctionCallingApi.Services;

public sealed record OrderFact(string OrderId, string CustomerName, decimal Total);

public sealed class OrderStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindDotNet0612;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task SeedAsync()
    {
        await using (SqlConnection connection = new(Master))
        {
            await connection.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindDotNet0612') IS NULL CREATE DATABASE [NorthwindDotNet0612];", connection);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection db = new(Database);
        await db.OpenAsync();
        await using SqlCommand seed = new("""
            IF OBJECT_ID('dbo.Orders') IS NULL
            CREATE TABLE dbo.Orders (OrderId nvarchar(20) PRIMARY KEY, CustomerName nvarchar(80) NOT NULL, Total decimal(10,2) NOT NULL);
            MERGE dbo.Orders AS target
            USING (VALUES
                ('ORD-1001', 'Northwind Retail', 32.08),
                ('ORD-1002', 'Contoso Cafe', 19.58)) AS source(OrderId, CustomerName, Total)
            ON target.OrderId = source.OrderId
            WHEN MATCHED THEN UPDATE SET CustomerName = source.CustomerName, Total = source.Total
            WHEN NOT MATCHED THEN INSERT (OrderId, CustomerName, Total) VALUES (source.OrderId, source.CustomerName, source.Total);
            """, db);
        await seed.ExecuteNonQueryAsync();
    }

    public async Task<OrderFact?> FindAsync(string orderId)
    {
        await using SqlConnection db = new(Database);
        await db.OpenAsync();
        await using SqlCommand command = new("SELECT OrderId, CustomerName, Total FROM dbo.Orders WHERE OrderId = @orderId", db);
        command.Parameters.AddWithValue("@orderId", orderId);
        await using SqlDataReader reader = await command.ExecuteReaderAsync();
        if (!await reader.ReadAsync())
        {
            return null;
        }

        return new OrderFact(reader.GetString(0), reader.GetString(1), reader.GetDecimal(2));
    }
}
```

Create `Services\OrderTools.cs`:

```csharp
using System.ComponentModel;

namespace FunctionCallingApi.Services;

public sealed class OrderTools(OrderStore orders)
{
    [Description("Returns the total for a Northwind Retail or Contoso Cafe order.")]
    public async Task<decimal> GetOrderTotal(string orderId)
    {
        OrderFact? order = await orders.FindAsync(orderId);
        return order?.Total ?? 0m;
    }
}
```

### Step 3 – Register a function-invoking chat client

Replace `Program.cs`:

```csharp
using System.ClientModel;
using FunctionCallingApi.Services;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddSingleton<OrderTools>();
builder.Services.AddSingleton<IChatClient>(_ =>
    new ChatClientBuilder(CreateChatClient())
        .UseFunctionInvocation()
        .Build());

var app = builder.Build();
await app.Services.GetRequiredService<OrderStore>().SeedAsync();
app.MapControllers();
app.Run();

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        Console.WriteLine("Provider: Groq");
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        Console.WriteLine("Provider: OpenAI");
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    Console.WriteLine("Provider: Ollama");
    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

HTTP is enough for this lab. Do not add HTTPS redirection.

### Step 4 – Create OrdersController

Create `Controllers\OrdersController.cs`:

```csharp
using FunctionCallingApi.Services;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace FunctionCallingApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController(IChatClient chatClient, OrderStore orders, OrderTools tools) : ControllerBase
{
    [HttpGet("{orderId}/total")]
    public async Task<IActionResult> GetTotal(string orderId, CancellationToken cancellationToken)
    {
        OrderFact? order = await orders.FindAsync(orderId);
        if (order is null)
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        ChatOptions options = new()
        {
            Tools = [AIFunctionFactory.Create(tools.GetOrderTotal)]
        };

        ChatResponse response = await chatClient.GetResponseAsync(
            $"What is the total for order {order.OrderId}? Use GetOrderTotal.",
            options,
            cancellationToken);

        decimal toolTotal = await tools.GetOrderTotal(order.OrderId);
        return Ok(new
        {
            orderId = order.OrderId,
            customerName = order.CustomerName,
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
curl.exe -i http://localhost:5311/api/orders/ORD-1002/total
curl.exe -i http://localhost:5311/api/orders/ORD-9999/total
```

## 6. Expected Output

The reply text varies. The first response must look similar to:

```text
HTTP/1.1 200 OK

{"orderId":"ORD-1001","customerName":"Northwind Retail","toolTotal":32.08,"reply":"The total for ORD-1001 is 32.08."}
```

The second response must return HTTP 200 with `toolTotal` `19.58` for `ORD-1002`.

The unknown order must return:

```text
HTTP/1.1 404 Not Found

{"message":"Order ORD-9999 was not found."}
```

## 7. Verification

1. Confirm `toolTotal` is `32.08` for `ORD-1001`.
2. Confirm `toolTotal` is `19.58` for `ORD-1002`.
3. Confirm the replies are not empty.
4. Confirm `GET /api/orders/ORD-9999/total` returns 404.
5. Confirm the chat client pipeline uses `UseFunctionInvocation()`.
