# Module 06 – AI Development with .NET

This module builds production-style AI integration for Northwind Retail. Warehouse and support staff ask about live orders such as `ORD-1001` (total `32.08`, `SKU-TEA` `12.50`, `SKU-MUG` `7.08`) and `ORD-1002` for Contoso Cafe. Unknown orders such as `ORD-9999` must fail cleanly. You will call Groq, OpenAI, Azure OpenAI, and local Ollama models from .NET 10, then use Microsoft.Extensions.AI so the same application can switch providers, stream tokens, keep conversation history, call functions, and survive timeouts.

Each lab is independently executable. Labs print or return more than one Northwind variation and include corner cases such as an empty prompt, an unknown order, an unknown provider, a missing Azure setting, or missing token usage.

## Learning objectives

- Build a first AI application in .NET that reads live order facts.
- Integrate Groq, OpenAI, Azure OpenAI, and Ollama with ASP.NET Core.
- Use `Microsoft.Extensions.AI`, `IChatClient`, and `IEmbeddingGenerator`.
- Create a provider-independent AI service.
- Stream responses and keep conversation history.
- Return structured output and execute function calls.
- Switch providers and add retry, timeout, and fallback.
- Measure token consumption and estimated cost.
- Handle empty prompts, unknown orders, unknown providers, and local fallbacks.

## Prerequisites

- ASP.NET Core Web API experience.
- Generative AI concepts from Module 05, or equivalent knowledge of prompts, tokens, and chat completions.
- Docker Desktop running.

## Required software and technology

- .NET 10 SDK
- Git
- Docker Desktop
- SQL Server container `learnpath-sql` on `localhost,1433` for labs that look up orders
- Ollama container `learnpath-ollama` with `llama3.2:1b` and `nomic-embed-text`
- A Groq API key or an OpenAI API key for hosted chat. Chat prefers `GROQ_API_KEY`, then `OPENAI_API_KEY`, then Ollama `llama3.2:1b` at `http://localhost:11434/v1` with key `ollama`.
- Groq chat model `openai/gpt-oss-20b`. OpenAI chat model `gpt-4.1-mini`.
- Embeddings use OpenAI `text-embedding-3-small` when `OPENAI_API_KEY` is set, otherwise Ollama `nomic-embed-text`.
- An Azure OpenAI resource for the Azure path in Lab 03. The same lab can run locally when Azure is not configured.

Store keys in environment variables. Do not place real keys in source files.

Start the local services before a lab that names them:

```powershell
docker start learnpath-sql
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
docker exec learnpath-ollama ollama pull nomic-embed-text
```

If a container does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
docker exec learnpath-ollama ollama pull nomic-embed-text
```

Wait until SQL Server accepts connections. The first start can take about 20 seconds. Labs that look up orders create their own database and seed `ORD-1001` and `ORD-1002`.

SQL Server connection values used by those labs:

- Server: `localhost,1433`
- User: `sa`
- Password: `LearnPath!2026`
- `TrustServerCertificate=True`

## Shared Northwind scenario

| Identifier | Meaning |
| --- | --- |
| `ORD-1001` | Northwind Retail order, total `32.08` |
| `ORD-1002` | Contoso Cafe order |
| `SKU-TEA` | Masala tea, unit price `12.50` |
| `SKU-MUG` | Ceramic mug, unit price `7.08` |
| `ORD-9999` | Unknown order used as a 404 or not-found corner case |

## Labs

1. [Creating Your First AI Application Using .NET](Labs/01-Creating-First-AI-Application-Using-DotNet.md)
2. [Integrating OpenAI with ASP.NET Core](Labs/02-Integrating-OpenAI-With-ASPNETCore.md)
3. [Integrating Azure OpenAI with .NET](Labs/03-Integrating-Azure-OpenAI-With-DotNet.md)
4. [Integrating Local LLMs Using Ollama](Labs/04-Integrating-Local-LLMs-Using-Ollama.md)
5. [Understanding Microsoft.Extensions.AI](Labs/05-Understanding-Microsoft-Extensions-AI.md)
6. [Implementing IChatClient](Labs/06-Implementing-IChatClient.md)
7. [Implementing IEmbeddingGenerator](Labs/07-Implementing-IEmbeddingGenerator.md)
8. [Creating a Provider-Independent AI Service](Labs/08-Creating-Provider-Independent-AI-Service.md)
9. [Implementing Streaming AI Responses](Labs/09-Implementing-Streaming-AI-Responses.md)
10. [Implementing Conversation History](Labs/10-Implementing-Conversation-History.md)
11. [Implementing Structured AI Responses](Labs/11-Implementing-Structured-AI-Responses.md)
12. [Implementing Function Calling in .NET](Labs/12-Implementing-Function-Calling-In-DotNet.md)
13. [Implementing AI Provider Switching](Labs/13-Implementing-AI-Provider-Switching.md)
14. [Implementing Retry, Timeout and Fallback](Labs/14-Implementing-Retry-Timeout-And-Fallback.md)
15. [Monitoring Token Consumption and AI Costs](Labs/15-Monitoring-Token-Consumption-And-AI-Costs.md)

## Local HTTP ports

| Lab | Port |
| --- | --- |
| 02 Hosted chat API | `5301` |
| 03 Azure chat API | `5302` |
| 04 Ollama chat API | `5303` |
| 06 IChatClient API | `5305` |
| 08 Order assistant API | `5307` |
| 09 Streaming API | `5308` |
| 10 Conversation API | `5309` |
| 11 Structured API | `5310` |
| 12 Function calling API | `5311` |
| 13 Provider switching API | `5312` |

Web APIs run with `dotnet run --urls http://localhost:<port>`. They use HTTP only.

## Variations and corner cases

Run each lab with the happy-path Northwind request, then repeat the extra cases in the execution and verification sections.

| Lab | Variations | Corner cases |
| --- | --- | --- |
| 01 | `ORD-1001` and `ORD-1002` summaries from SQL Server | Unknown `ORD-9999`, empty prompt |
| 02 | Hosted or Ollama chat for `ORD-1001` and `ORD-1002` | Empty prompt `400`, printed provider |
| 03 | Two Azure or local questions | Empty prompt `400`, `--require-azure` without `AZURE_OPENAI_ENDPOINT` |
| 04 | Local Ollama replies for two orders | Empty prompt `400` |
| 05 | Abstraction names plus two order questions | Empty prompt rejected |
| 06 | Summaries for `ORD-1001` and `ORD-1002` | Unknown `ORD-9999` returns `404` |
| 07 | Embeddings for `SKU-TEA` and `SKU-MUG` | Empty text rejected |
| 08 | Advice for `ORD-1001` and `ORD-1002` | Unknown `ORD-9999` returns `404` |
| 09 | Two streamed packing notes | Empty prompt `400` |
| 10 | Two conversation turns | Empty message `400`, unknown conversation `404` |
| 11 | Structured JSON for `ORD-1001` and `ORD-1002` | Unknown `ORD-9999` returns `404` |
| 12 | Function-calling totals for `ORD-1001` and `ORD-1002` | Unknown `ORD-9999` returns `404` |
| 13 | Default provider and explicit Ollama | Unknown provider error, empty prompt `400` |
| 14 | Hosted reply for `ORD-1001` | Invalid hosted key falls back to Ollama, empty prompt rejected |
| 15 | Two calls with different prompt sizes | Missing usage prints `0` |

## Recommended learning sequence

Follow the labs in the order listed above. Provider labs come before the abstraction labs so you can see what `IChatClient` hides. Run each lab with the happy-path Northwind request, then repeat the corner cases in the verification section.
