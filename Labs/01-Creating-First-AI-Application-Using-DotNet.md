# Lab 01 – Creating Your First AI Application Using .NET

## 1. Context

Northwind Retail wants a small C# program that asks a language model about live orders. A warehouse user cares about `ORD-1001` for Northwind Retail (total `32.08`, `SKU-TEA` `12.50`, `SKU-MUG` `7.08`) and `ORD-1002` for Contoso Cafe. The first AI application does four things:

1. Read live order facts from SQL Server.
2. Read a provider key from the environment.
3. Send a prompt to a chat model.
4. Print the model reply.

This lab uses `Microsoft.Extensions.AI` so the same `IChatClient` call works with Groq, OpenAI, or a local Ollama model. Chat prefers `GROQ_API_KEY`, then `OPENAI_API_KEY`, then Ollama `llama3.2:1b`.

## 2. Goal

Create a .NET 10 console application named `FirstAiApp`.

When SQL Server and a chat provider are available, the application must print:

- The selected provider name
- A non-empty reply about `ORD-1001`
- A non-empty reply about `ORD-1002`
- `Order ORD-9999: not found`
- `Prompt '': rejected`

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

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

Wait until SQL Server accepts connections. Never commit a key. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab01
cd C:\LearnPath\Module06\Lab01
dotnet new console -n FirstAiApp -f net10.0
cd FirstAiApp
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

await SeedOrdersAsync();
(string provider, IChatClient client) = CreateChatClient();
Console.WriteLine($"Provider: {provider}");

await SummarizeAsync(client, "ORD-1001");
await SummarizeAsync(client, "ORD-1002");
await SummarizeAsync(client, "ORD-9999");
await SummarizePromptAsync(client, "   ");

static async Task SummarizeAsync(IChatClient client, string orderId)
{
    OrderFact? order = await ReadOrderAsync(orderId);
    if (order is null)
    {
        Console.WriteLine($"Order {orderId}: not found");
        return;
    }

    string prompt =
        $"Summarize order {order.OrderId} for {order.CustomerName}. " +
        $"The total is {order.Total:0.00}. SKU-TEA is 12.50 and SKU-MUG is 7.08. Reply in one sentence.";
    await SummarizePromptAsync(client, prompt, order.OrderId);
}

static async Task SummarizePromptAsync(IChatClient client, string prompt, string? orderId = null)
{
    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Prompt '': rejected");
        return;
    }

    ChatResponse response = await client.GetResponseAsync(prompt);
    Console.WriteLine($"Order {orderId}: {response.Text}");
}

static async Task SeedOrdersAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindDotNet0601') IS NULL CREATE DATABASE [NorthwindDotNet0601];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindDotNet0601;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

static async Task<OrderFact?> ReadOrderAsync(string orderId)
{
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindDotNet0601;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

static (string Provider, IChatClient Client) CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        ChatClient groq = new(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
        return ("Groq", groq.AsIChatClient());
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return ("OpenAI", new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient());
    }

    ChatClient ollama = new(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") });
    return ("Ollama", ollama.AsIChatClient());
}

internal sealed record OrderFact(string OrderId, string CustomerName, decimal Total);
```

The application prefers Groq, then OpenAI, then Ollama. `AsIChatClient()` hides the provider SDK behind `IChatClient`. Order totals come from SQL Server, so the prompt uses the live `32.08` value for `ORD-1001`.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The reply text varies. The output must look similar to:

```text
Provider: Groq
Order ORD-1001: Order ORD-1001 for Northwind Retail totals 32.08.
Order ORD-1002: Order ORD-1002 for Contoso Cafe totals 19.58.
Order ORD-9999: not found
Prompt '': rejected
```

If hosted keys are unset, the provider line is `Provider: Ollama`.

## 7. Verification

1. Confirm the provider line matches the key or local model you configured.
2. Confirm the `ORD-1001` reply is not empty and the SQL total is `32.08`.
3. Confirm the `ORD-1002` reply is not empty.
4. Confirm `ORD-9999` prints `not found`.
5. Confirm the empty prompt is rejected.
6. Confirm the key is read from the environment, not from `Program.cs`.
7. Clear hosted keys and rerun with Ollama started. The provider must be `Ollama`.
