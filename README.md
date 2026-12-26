# Module 06 – AI Development with .NET

This module teaches production-style AI integration in .NET. You will call OpenAI, Groq, Azure OpenAI, and local models from ASP.NET Core, then use Microsoft.Extensions.AI abstractions so the application can switch providers, stream tokens, keep conversation history, call functions, and survive timeouts.

## Learning objectives

- Build a first AI application in .NET.
- Integrate OpenAI, Groq, Azure OpenAI, and Ollama with ASP.NET Core.
- Use `Microsoft.Extensions.AI`, `IChatClient`, and `IEmbeddingGenerator`.
- Create a provider-independent AI service.
- Stream responses and keep conversation history.
- Return structured output and execute function calls.
- Switch providers and add retry, timeout, and fallback.
- Measure token consumption and estimated cost.

## Prerequisites

- ASP.NET Core Web API experience.
- Generative AI concepts from Module 05, or equivalent knowledge of prompts, tokens, and chat completions.

## Required software and technology

- .NET 10 SDK
- Git
- An OpenAI API key or a Groq API key for hosted chat labs
- Azure OpenAI resource, where the lab requires it
- Ollama, where the lab requires a local model or local embeddings

Store keys in environment variables or user secrets. Do not place real keys in source files.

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

## Recommended learning sequence

Follow the labs in the order listed above. Provider labs come before the abstraction labs so you can see what `IChatClient` hides.
