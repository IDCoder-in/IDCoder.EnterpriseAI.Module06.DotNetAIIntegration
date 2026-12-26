# Lab 07 – Implementing IEmbeddingGenerator

## 1. Context

Search and RAG need vectors, not chat replies. **`IEmbeddingGenerator<string, Embedding<float>>`** is the Microsoft.Extensions.AI abstraction for that work.

OpenAI can generate embeddings with `text-embedding-3-small`. Groq currently has no embedding model in this LearnPath, so a Groq-only setup uses Ollama `nomic-embed-text`. Both paths return `IEmbeddingGenerator`.

This lab embeds two Northwind Retail phrases and prints the vector length.

## 2. Goal

Create a .NET 10 console application named `EmbeddingGeneratorApp`.

The application must print:

- The embedding provider
- A vector length greater than 0
- A cosine similarity between the two phrases

## 3. Prerequisites

- .NET 10 SDK
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
$env:OPENAI_API_KEY = "<your-openai-key>"
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab07
cd C:\LearnPath\Module06\Lab07
dotnet new console -n EmbeddingGeneratorApp -f net10.0
cd EmbeddingGeneratorApp
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Embeddings;

(string provider, IEmbeddingGenerator<string, Embedding<float>> generator) = CreateGenerator();
Console.WriteLine($"Provider: {provider}");

Embedding<float> tea = await generator.GenerateAsync("Northwind Retail order for masala tea");
Embedding<float> mug = await generator.GenerateAsync("Northwind Retail order for ceramic mug");

Console.WriteLine($"Vector length {tea.Vector.Length}");
Console.WriteLine($"Cosine similarity {Cosine(tea.Vector.Span, mug.Vector.Span):0.000}");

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

Chat labs can still use Groq. Embedding labs use OpenAI when a key is present, otherwise Ollama.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The exact numbers vary by model. The output must look similar to:

```text
Provider: Ollama
Vector length 768
Cosine similarity 0.812
```

## 7. Verification

1. Confirm the provider is `OpenAI` or `Ollama`.
2. Confirm the vector length is greater than 0.
3. Confirm a cosine similarity is printed.
4. If `OPENAI_API_KEY` is not set, stop Ollama and rerun. The application must fail to connect.
