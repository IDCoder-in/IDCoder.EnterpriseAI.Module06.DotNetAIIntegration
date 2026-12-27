# Lab 08 – Creating a Provider-Independent AI Service

## 1. Context

Controllers should not know how a model is created. A **provider-independent AI service** accepts business input, calls `IChatClient`, and returns a business result.

This lab adds `IOrderAssistant` so packing advice can be returned for live SQL Server orders. `ORD-1001` is Northwind Retail with total `32.08`. `ORD-1002` is Contoso Cafe. Unknown order `ORD-9999` returns 404. The controller never mentions Groq, OpenAI, or Ollama.

## 2. Goal

Create a .NET 10 Web API named `OrderAssistantApi`.

When the API is running:

- `GET /api/orders/ORD-1001/advice` returns HTTP 200, total `32.08`, and non-empty advice
- `GET /api/orders/ORD-1002/advice` returns HTTP 200 and non-empty advice
- `GET /api/orders/ORD-9999/advice` returns HTTP 404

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
mkdir C:\LearnPath\Module06\Lab08
cd C:\LearnPath\Module06\Lab08
dotnet new webapi -n OrderAssistantApi -f net10.0 --use-controllers
cd OrderAssistantApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderAssistantApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the order store and assistant service

Create `Services\OrderStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace OrderAssistantApi.Services;

public sealed record OrderFact(string OrderId, string CustomerName, decimal Total);

public sealed class OrderStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindDotNet0608;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task SeedAsync()
    {
        await using (SqlConnection connection = new(Master))
        {
            await connection.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindDotNet0608') IS NULL CREATE DATABASE [NorthwindDotNet0608];", connection);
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

Create `Services\IOrderAssistant.cs`:

```csharp
namespace OrderAssistantApi.Services;

public interface IOrderAssistant
{
    Task<string> GetAdviceAsync(string orderId, string customerName, decimal total, CancellationToken cancellationToken);
}
```

Create `Services\OrderAssistant.cs`:

```csharp
using Microsoft.Extensions.AI;

namespace OrderAssistantApi.Services;

public sealed class OrderAssistant(IChatClient chatClient) : IOrderAssistant
{
    public async Task<string> GetAdviceAsync(string orderId, string customerName, decimal total, CancellationToken cancellationToken)
    {
        ChatResponse response = await chatClient.GetResponseAsync(
            $"Give one packing sentence for order {orderId} for {customerName} with total {total:0.00}. SKU-TEA is 12.50 and SKU-MUG is 7.08.",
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
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());
builder.Services.AddSingleton<IOrderAssistant, OrderAssistant>();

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
using Microsoft.AspNetCore.Mvc;
using OrderAssistantApi.Services;

namespace OrderAssistantApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController(IOrderAssistant assistant, OrderStore orders) : ControllerBase
{
    [HttpGet("{orderId}/advice")]
    public async Task<IActionResult> GetAdvice(string orderId, CancellationToken cancellationToken)
    {
        OrderFact? order = await orders.FindAsync(orderId);
        if (order is null)
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        string advice = await assistant.GetAdviceAsync(order.OrderId, order.CustomerName, order.Total, cancellationToken);
        return Ok(new { orderId = order.OrderId, customerName = order.CustomerName, total = order.Total, advice });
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
curl.exe -i http://localhost:5307/api/orders/ORD-1002/advice
curl.exe -i http://localhost:5307/api/orders/ORD-9999/advice
```

## 6. Expected Output

The advice text varies. The first response must look similar to:

```text
HTTP/1.1 200 OK

{"orderId":"ORD-1001","customerName":"Northwind Retail","total":32.08,"advice":"Pack the tea and mug together for ORD-1001."}
```

The second response must return HTTP 200 with `orderId` `ORD-1002`.

The unknown order must return:

```text
HTTP/1.1 404 Not Found

{"message":"Order ORD-9999 was not found."}
```

## 7. Verification

1. Confirm the `ORD-1001` advice response returns 200, total `32.08`, and non-empty advice.
2. Confirm the `ORD-1002` advice response returns 200 and non-empty advice.
3. Confirm `OrdersController` depends on `IOrderAssistant`.
4. Confirm `OrderAssistant` depends on `IChatClient`.
5. Confirm `GET /api/orders/ORD-9999/advice` returns 404.
