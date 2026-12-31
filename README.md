# Module 06 – AI Development with .NET

This module shows the .NET tools for AI applications. The main one is **Microsoft.Extensions.AI** with its interface `IChatClient`. With it, the same code works with Groq, OpenAI, Azure OpenAI and Ollama.

## How each lab works

Each lab is an **independent lesson about one topic**. It is not a part of a larger project, and you do not need code from any other lab. You can start with the lab that interests you.

Every lab follows the same path:

1. **Context** explains the idea in simple words, with an everyday comparison.
2. Each step starts with a **Concept** box. You read *what* and *why* before you write code.
3. You add **one small file per idea** and run only this part, for example `dotnet run -- 2`.
4. You compare: **without and with** the concept, or several inputs with the same code.
5. **Read the output** explains what you see, including mistakes that models make.
6. **Verification** has checks, small experiments (**Try it**) and the key takeaways.

> **Your output will look different.** Models do not always write the same words. The printed outputs come from real runs with the local model named below. Compare the *pattern*, not each word. Labs or parts that do not call a model are marked, and there your output should match.

## Learning objectives

- Make a model call from a console program and from an ASP.NET Core API.
- Keep keys and settings outside the code.
- Use, wrap and implement `IChatClient` and `IEmbeddingGenerator`.
- Stream answers, keep a conversation and get typed objects.
- Let a model call C# methods safely.
- Switch providers, handle failures and watch the costs.

## Prerequisites

- C# with `async`/`await`, interfaces and records.
- The basic ideas from Module 05: prompt, token, temperature.
- ASP.NET Core basics for Lab 02 only.

## Setup

You need the **.NET 10 SDK** and **one** model provider. The labs choose a provider in this order:

| Provider | Setting | Chat model |
|---|---|---|
| Groq (hosted) | `GROQ_API_KEY` | `openai/gpt-oss-20b` |
| OpenAI (hosted) | `OPENAI_API_KEY` | `gpt-4.1-mini` |
| Ollama (local, free) | nothing | `qwen2.5:3b` |

A few labs are about one provider or use another order. They say so in their prerequisites.

For the local way, install Docker Desktop and run this once:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b   # chat
docker exec learnpath-ollama ollama pull nomic-embed-text   # embeddings
docker exec learnpath-ollama ollama pull llama3.2:1b   # small model for comparisons
```

Later, `docker start learnpath-ollama` is enough. Without a graphics card, a short answer takes some seconds.

> **Why `qwen2.5:3b`?** The smaller `llama3.2:1b` is faster, but it often failed at classification and tool calls when we tested the labs. On a computer with little memory you can still use it: `$env:OLLAMA_MODEL = "llama3.2:1b"`.

Never write a real API key in a source file. Use environment variables or user secrets.

All example data is in memory. You do not need SQL Server or Redis for this module. Labs 06 and 14 work without any model. Only one part of Lab 03 needs an Azure subscription.

## Labs

| Lab | The question it answers | What you compare |
|---|---|---|
| 1. [Creating Your First AI Application Using .NET](Labs/01-Creating-First-AI-Application-Using-DotNet.md) | What is the smallest AI application? | Without and with your own data |
| 2. [Integrating OpenAI with ASP.NET Core](Labs/02-Integrating-OpenAI-With-ASPNETCore.md) | How do I offer AI in a web API? | Without and with dependency injection; good and bad input |
| 3. [Integrating Azure OpenAI with .NET](Labs/03-Integrating-Azure-OpenAI-With-DotNet.md) | How do I configure Azure in .NET? | Hard-coded and layered settings |
| 4. [Integrating Local LLMs Using Ollama](Labs/04-Integrating-Local-LLMs-Using-Ollama.md) | How do I use a local model from C#? | Two libraries; a small and a large context window |
| 5. [Understanding Microsoft.Extensions.AI](Labs/05-Understanding-Microsoft-Extensions-AI.md) | Why a common interface? | A real and a fixed client; without and with a cache |
| 6. [Implementing IChatClient](Labs/06-Implementing-IChatClient.md) | How do I write my own client? | Without and with a wrapper; the order of wrappers |
| 7. [Implementing IEmbeddingGenerator](Labs/07-Implementing-IEmbeddingGenerator.md) | How do I create embeddings in .NET? | Single and batch; real and fake generator |
| 8. [Creating a Provider-Independent AI Service](Labs/08-Creating-Provider-Independent-AI-Service.md) | How do I hide AI behind a service? | Prompts in each page and one service |
| 9. [Implementing Streaming AI Responses](Labs/09-Implementing-Streaming-AI-Responses.md) | How do I show text while it is written? | Without and with streaming |
| 10. [Implementing Conversation History](Labs/10-Implementing-Conversation-History.md) | How does a chat remember? | No history, all, the newest, a summary |
| 11. [Implementing Structured AI Responses](Labs/11-Implementing-Structured-AI-Responses.md) | How do I get C# objects? | Text patterns and typed responses |
| 12. [Implementing Function Calling in .NET](Labs/12-Implementing-Function-Calling-In-DotNet.md) | How does .NET call my methods? | Without and with automatic invocation; approval yes and no |
| 13. [Implementing AI Provider Switching](Labs/13-Implementing-AI-Provider-Switching.md) | How do I change the provider? | By configuration, by key, by rule |
| 14. [Implementing Retry, Timeout and Fallback](Labs/14-Implementing-Retry-Timeout-And-Fallback.md) | What if a call fails? | Without protection, retry, timeout, fallback |
| 15. [Monitoring Token Consumption and AI Costs](Labs/15-Monitoring-Token-Consumption-And-AI-Costs.md) | What does it cost? | Short and long prompts, models, monthly estimates |

Lab 02 is a web API on `http://localhost:5602`. All others are console programs.

## Recommended learning sequence

Start with Labs 01 and 05. After them, choose any topic you need. Labs 06 and 08 are for readers who want to structure larger applications.
