# Lab 03 – Integrating Azure OpenAI with .NET

## 1. Context

Some Northwind Retail workloads must stay in an Azure subscription. Azure OpenAI hosts a chat deployment behind:

- `AZURE_OPENAI_ENDPOINT`
- `AZURE_OPENAI_API_KEY`
- `AZURE_OPENAI_DEPLOYMENT`

`AzureOpenAIClient` creates a `ChatClient` for that deployment. `AsIChatClient()` then exposes the same `IChatClient` used by Groq and OpenAI labs.

This LearnPath also keeps a local path so the lab can run on a laptop. When the Azure variables are missing, the API uses Groq, OpenAI, or Ollama and prints `Provider: local-...`. Passing `--require-azure` forces Azure mode and throws if `AZURE_OPENAI_ENDPOINT` is missing.

This lab hosts chat behind `POST /api/chat` and asks two Northwind questions.

## 2. Goal

Create a .NET 10 Web API named `AzureChatApi`.

When Azure OpenAI is configured, `POST /api/chat` must return HTTP 200, provider `AzureOpenAI`, and a non-empty reply.

When Azure is not configured, the API must use a local fallback, print `Provider: local-...`, and still answer two questions.

When the API is forced into Azure mode with a missing endpoint, it must stop with an error that names `AZURE_OPENAI_ENDPOINT`.

An empty prompt must return HTTP 400.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b` for the local path
- Optional Azure OpenAI resource, key, and chat deployment
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
$env:GROQ_API_KEY = "<your-groq-key>"
$env:AZURE_OPENAI_ENDPOINT = "https://<resource>.openai.azure.com/"
$env:AZURE_OPENAI_API_KEY = "<your-key>"
$env:AZURE_OPENAI_DEPLOYMENT = "<deployment-name>"
```

If the Ollama container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

Never commit the key. Leave the Azure variables unset to use the local path. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module06\Lab03
cd C:\LearnPath\Module06\Lab03
dotnet new webapi -n AzureChatApi -f net10.0 --use-controllers
cd AzureChatApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\AzureChatApi.http
dotnet add package Azure.AI.OpenAI --version 2.1.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the models

Create `Models\ChatRequest.cs`:

```csharp
namespace AzureChatApi.Models;

public sealed record ChatRequest(string Prompt);
```

Create `Models\ChatReply.cs`:

```csharp
namespace AzureChatApi.Models;

public sealed record ChatReply(string Provider, string Reply);
```

### Step 3 – Register the chat client

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Azure;
using Azure.AI.OpenAI;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

string? endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT");
string? apiKey = Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY");
string? deployment = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT");
bool azureReady = !string.IsNullOrWhiteSpace(endpoint)
    && !string.IsNullOrWhiteSpace(apiKey)
    && !string.IsNullOrWhiteSpace(deployment);

if (args.Contains("--require-azure") && string.IsNullOrWhiteSpace(endpoint))
{
    throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is required.");
}

if (args.Contains("--require-azure") && !azureReady)
{
    throw new InvalidOperationException("Azure OpenAI settings are required.");
}

string provider;
IChatClient chatClient;
if (azureReady)
{
    AzureOpenAIClient azureClient = new(new Uri(endpoint!), new AzureKeyCredential(apiKey!));
    chatClient = azureClient.GetChatClient(deployment!).AsIChatClient();
    provider = "AzureOpenAI";
}
else
{
    (provider, chatClient) = CreateLocalChatClient();
}

builder.Services.AddSingleton(chatClient);
builder.Services.AddSingleton(new ProviderName(provider));
Console.WriteLine($"Provider: {provider}");

var app = builder.Build();
app.MapControllers();
app.Run();

static (string Provider, IChatClient Client) CreateLocalChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        ChatClient groq = new(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
        return ("local-Groq", groq.AsIChatClient());
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return ("local-OpenAI", new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient());
    }

    ChatClient ollama = new(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") });
    return ("local-Ollama", ollama.AsIChatClient());
}

public sealed record ProviderName(string Value);
```

HTTP is enough for this lab. Do not add HTTPS redirection.

### Step 4 – Create ChatController

Create `Controllers\ChatController.cs`:

```csharp
using AzureChatApi.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace AzureChatApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ChatController(IChatClient chatClient, ProviderName provider) : ControllerBase
{
    [HttpPost]
    public async Task<ActionResult<ChatReply>> Post(ChatRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Prompt))
        {
            return BadRequest(new { message = "Prompt is required." });
        }

        ChatResponse response = await chatClient.GetResponseAsync(request.Prompt, cancellationToken: cancellationToken);
        return Ok(new ChatReply(provider.Value, response.Text ?? string.Empty));
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

Local or Azure path:

```powershell
dotnet run --urls http://localhost:5302
```

In a second terminal:

```powershell
Set-Content -Path chat-ord1001.json -Value '{"prompt":"Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence."}'
Set-Content -Path chat-ord1002.json -Value '{"prompt":"Summarize order ORD-1002 for Contoso Cafe. Reply in one sentence."}'
Set-Content -Path chat-empty.json -Value '{"prompt":""}'

curl.exe -i -X POST http://localhost:5302/api/chat -H "Content-Type: application/json" --data-binary "@chat-ord1001.json"
curl.exe -i -X POST http://localhost:5302/api/chat -H "Content-Type: application/json" --data-binary "@chat-ord1002.json"
curl.exe -i -X POST http://localhost:5302/api/chat -H "Content-Type: application/json" --data-binary "@chat-empty.json"
```

Azure required-variable corner case. Stop the API first, leave `AZURE_OPENAI_ENDPOINT` unset, then run:

```powershell
dotnet run --urls http://localhost:5302 -- --require-azure
```

## 6. Expected Output

Local path startup:

```text
Provider: local-Groq
```

The provider line is `Provider: local-OpenAI` or `Provider: local-Ollama` when those fallbacks are selected. If Azure is configured, the line is `Provider: AzureOpenAI`.

The reply text varies. The first two responses must return HTTP 200 and a non-empty reply. The empty prompt must return:

```text
HTTP/1.1 400 Bad Request

{"message":"Prompt is required."}
```

If you pass `--require-azure` without `AZURE_OPENAI_ENDPOINT`, the application throws `AZURE_OPENAI_ENDPOINT is required.`

## 7. Verification

1. Run without Azure variables and confirm the local provider prints `Provider: local-...`.
2. Confirm both `ORD-1001` and `ORD-1002` return 200 and a non-empty reply.
3. Confirm the empty prompt returns HTTP 400.
4. Run `dotnet run --urls http://localhost:5302 -- --require-azure` with `AZURE_OPENAI_ENDPOINT` unset and confirm the named error.
5. If you have Azure OpenAI, set the three variables and confirm `Provider: AzureOpenAI`.
