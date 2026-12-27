# Lab 07 – Implementing IEmbeddingGenerator

## 1. Context

Search and RAG need vectors, not chat replies. **`IEmbeddingGenerator<string, Embedding<float>>`** is the Microsoft.Extensions.AI abstraction for that work.

OpenAI can generate embeddings with `text-embedding-3-small`. Groq currently has no embedding model in this LearnPath, so a Groq-only setup uses Ollama `nomic-embed-text`. Both paths return `IEmbeddingGenerator`.

This lab loads `SKU-TEA` (`12.50`) and `SKU-MUG` (`7.08`) from SQL Server, embeds both descriptions, prints cosine similarity, and rejects an empty description.

## 2. Goal

Create a .NET 10 console application named `EmbeddingGeneratorApp`.

The application must print:

- The embedding provider
- A vector length greater than 0 for `SKU-TEA` and `SKU-MUG`
- A cosine similarity between the two phrases
- `Empty text: rejected`

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
$env:OPENAI_API_KEY = "<your-openai-key>"
```

If a container does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

Wait until SQL Server accepts connections. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab07
cd C:\LearnPath\Module06\Lab07
dotnet new console -n EmbeddingGeneratorApp -f net10.0
cd EmbeddingGeneratorApp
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
using OpenAI.Embeddings;

await SeedCatalogAsync();
List<(string Sku, string Description, decimal Price)> products = await ReadCatalogAsync();

(string provider, IEmbeddingGenerator<string, Embedding<float>> generator) = CreateGenerator();
Console.WriteLine($"Provider: {provider}");

Dictionary<string, Embedding<float>> embeddings = new(StringComparer.OrdinalIgnoreCase);
foreach ((string sku, string description, decimal price) in products)
{
    Embedding<float> embedding = await generator.GenerateAsync(description);
    embeddings[sku] = embedding;
    Console.WriteLine($"{sku} price {price:0.00} vector length {embedding.Vector.Length}");
}

Console.WriteLine($"Cosine similarity {Cosine(embeddings["SKU-TEA"].Vector.Span, embeddings["SKU-MUG"].Vector.Span):0.000}");
await EmbedOrRejectAsync(generator, "   ");

static async Task EmbedOrRejectAsync(IEmbeddingGenerator<string, Embedding<float>> generator, string text)
{
    if (string.IsNullOrWhiteSpace(text))
    {
        Console.WriteLine("Empty text: rejected");
        return;
    }

    await generator.GenerateAsync(text);
}

static async Task SeedCatalogAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindDotNet0607') IS NULL CREATE DATABASE [NorthwindDotNet0607];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindDotNet0607;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand seed = new("""
        IF OBJECT_ID('dbo.Products') IS NULL
        CREATE TABLE dbo.Products (Sku nvarchar(20) PRIMARY KEY, Description nvarchar(200) NOT NULL, Price decimal(10,2) NOT NULL);
        MERGE dbo.Products AS target
        USING (VALUES
            ('SKU-TEA', 'masala tea hot drink beverage', 12.50),
            ('SKU-MUG', 'ceramic mug cup kitchenware', 7.08)) AS source(Sku, Description, Price)
        ON target.Sku = source.Sku
        WHEN MATCHED THEN UPDATE SET Description = source.Description, Price = source.Price
        WHEN NOT MATCHED THEN INSERT VALUES (source.Sku, source.Description, source.Price);
        """, db);
    await seed.ExecuteNonQueryAsync();
}

static async Task<List<(string Sku, string Description, decimal Price)>> ReadCatalogAsync()
{
    List<(string Sku, string Description, decimal Price)> products = [];
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindDotNet0607;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand command = new("SELECT Sku, Description, Price FROM dbo.Products ORDER BY Sku", db);
    await using SqlDataReader reader = await command.ExecuteReaderAsync();
    while (await reader.ReadAsync())
    {
        products.Add((reader.GetString(0), reader.GetString(1), reader.GetDecimal(2)));
    }

    return products;
}

static (string Provider, IEmbeddingGenerator<string, Embedding<float>> Generator) CreateGenerator()
{
    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return ("OpenAI", new EmbeddingClient("text-embedding-3-small", openAiKey).AsIEmbeddingGenerator());
    }

    EmbeddingClient ollama = new(
        model: "nomic-embed-text",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") });
    return ("Ollama", ollama.AsIEmbeddingGenerator());
}

static double Cosine(ReadOnlySpan<float> left, ReadOnlySpan<float> right)
{
    double dot = 0;
    double leftNorm = 0;
    double rightNorm = 0;
    for (int i = 0; i < left.Length; i++)
    {
        dot += left[i] * right[i];
        leftNorm += left[i] * left[i];
        rightNorm += right[i] * right[i];
    }

    return dot / (Math.Sqrt(leftNorm) * Math.Sqrt(rightNorm));
}
```

Chat labs can still use Groq. Embedding labs use OpenAI when a key is present, otherwise Ollama. SKU order follows the SQL `ORDER BY Sku` result, so `SKU-MUG` prints before `SKU-TEA`.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The exact numbers vary by model. Ollama `nomic-embed-text` prints vector length `768`. The output must look similar to:

```text
Provider: Ollama
SKU-MUG price 7.08 vector length 768
SKU-TEA price 12.50 vector length 768
Cosine similarity 0.812
Empty text: rejected
```

## 7. Verification

1. Confirm the provider is `OpenAI` or `Ollama`.
2. Confirm both vector lengths are greater than 0.
3. Confirm `SKU-TEA` prints price `12.50` and `SKU-MUG` prints price `7.08`.
4. Confirm a cosine similarity is printed.
5. Confirm the empty description is rejected.
6. Confirm Groq is not used for embeddings.
7. If `OPENAI_API_KEY` is not set, stop Ollama and rerun. The application must fail to connect.
