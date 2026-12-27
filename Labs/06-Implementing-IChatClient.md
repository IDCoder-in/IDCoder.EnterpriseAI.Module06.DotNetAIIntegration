# Lab 06 – Implementing IChatClient

## 1. Context

`IChatClient` is the chat contract in Microsoft.Extensions.AI. Application services depend on that interface. Dependency injection supplies the Groq, OpenAI, or Ollama implementation.

This lab registers `IChatClient` in a Web API and uses it from `OrdersController` to explain live SQL Server orders. `ORD-1001` is Northwind Retail with total `32.08`. `ORD-1002` is Contoso Cafe. Unknown order `ORD-9999` returns 404.

## 2. Goal

Create a .NET 10 Web API named `ChatClientApi`.

When the API is running:

- `GET /api/orders/ORD-1001/summary` returns HTTP 200, total `32.08`, and a non-empty model summary
- `GET /api/orders/ORD-1002/summary` returns HTTP 200 and a non-empty summary
- `GET /api/orders/ORD-9999/summary` returns HTTP 404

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
mkdir C:\LearnPath\Module06\Lab06
cd C:\LearnPath\Module06\Lab06
dotnet new webapi -n ChatClientApi -f net10.0 --use-controllers
cd ChatClientApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\ChatClientApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the order store

Create `Services\OrderStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace ChatClientApi.Services;

public sealed record OrderFact(string OrderId, string CustomerName, decimal Total);

public sealed class OrderStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindDotNet0606;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task SeedAsync()
    {
        await using (SqlConnection connection = new(Master))
        {
            await connection.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindDotNet0606') IS NULL CREATE DATABASE [NorthwindDotNet0606];", connection);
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

### Step 3 – Register IChatClient

Replace `Program.cs`:

```csharp
using System.ClientModel;
using ChatClientApi.Services;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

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
using ChatClientApi.Services;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace ChatClientApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController(IChatClient chatClient, OrderStore orders) : ControllerBase
{
    [HttpGet("{orderId}/summary")]
    public async Task<IActionResult> GetSummary(string orderId, CancellationToken cancellationToken)
    {
        OrderFact? order = await orders.FindAsync(orderId);
        if (order is null)
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        ChatResponse response = await chatClient.GetResponseAsync(
            $"Summarize order {order.OrderId} for {order.CustomerName}. The total is {order.Total:0.00}. SKU-TEA is 12.50 and SKU-MUG is 7.08. Reply in one sentence.",
            cancellationToken: cancellationToken);

        return Ok(new
        {
            orderId = order.OrderId,
            customerName = order.CustomerName,
            total = order.Total,
            summary = response.Text
        });
    }
}
```

The controller depends on `IChatClient`. It does not mention Groq, OpenAI, or Ollama.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5305
```

```powershell
curl.exe -i http://localhost:5305/api/orders/ORD-1001/summary
curl.exe -i http://localhost:5305/api/orders/ORD-1002/summary
curl.exe -i http://localhost:5305/api/orders/ORD-9999/summary
```

## 6. Expected Output

The summary text varies. The first response must look similar to:

```text
HTTP/1.1 200 OK

{"orderId":"ORD-1001","customerName":"Northwind Retail","total":32.08,"summary":"Order ORD-1001 for Northwind Retail totals 32.08."}
```

The second response must return HTTP 200 with `orderId` `ORD-1002` and customer `Contoso Cafe`.

The unknown order must return:

```text
HTTP/1.1 404 Not Found

{"message":"Order ORD-9999 was not found."}
```

## 7. Verification

1. Confirm `GET /api/orders/ORD-1001/summary` returns 200, total `32.08`, and a non-empty summary.
2. Confirm `GET /api/orders/ORD-1002/summary` returns 200 and a non-empty summary.
3. Confirm `GET /api/orders/ORD-9999/summary` returns 404.
4. Confirm `OrdersController` depends on `IChatClient`.
5. Confirm a hosted key is not stored in source files.
