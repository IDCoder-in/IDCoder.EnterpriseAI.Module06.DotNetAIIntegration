# Lab 03 – Integrating Azure OpenAI with .NET

## 1. Context

Some Northwind Retail workloads must stay in an Azure subscription. Azure OpenAI hosts a chat deployment behind:

- `AZURE_OPENAI_ENDPOINT`
- `AZURE_OPENAI_API_KEY`
- `AZURE_OPENAI_DEPLOYMENT`

`AzureOpenAIClient` creates a `ChatClient` for that deployment. `AsIChatClient()` then exposes the same `IChatClient` used by Groq and OpenAI labs.

This lab hosts Azure OpenAI behind `POST /api/chat`.

## 2. Goal

Create a .NET 10 Web API named `AzureChatApi`.

When the three Azure variables are set and the API is running, `POST /api/chat` must return HTTP 200 and a non-empty reply.

When a required variable is missing, the API must fail at startup with an error that names the missing variable.

## 3. Prerequisites

- .NET 10 SDK
- An Azure OpenAI resource, key, and chat deployment
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
$env:AZURE_OPENAI_ENDPOINT = "https://<resource>.openai.azure.com/"
$env:AZURE_OPENAI_API_KEY = "<your-key>"
$env:AZURE_OPENAI_DEPLOYMENT = "<deployment-name>"
```

Never commit the key. This lab is self-contained apart from the Azure resource.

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

### Step 3 – Register the Azure chat client

Replace `Program.cs`:

```csharp
using Azure;
using Azure.AI.OpenAI;
using Microsoft.Extensions.AI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

string endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT")
    ?? throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is required.");
string apiKey = Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY")
    ?? throw new InvalidOperationException("AZURE_OPENAI_API_KEY is required.");
string deployment = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT")
    ?? throw new InvalidOperationException("AZURE_OPENAI_DEPLOYMENT is required.");

AzureOpenAIClient azureClient = new(new Uri(endpoint), new AzureKeyCredential(apiKey));
ChatClient chatClient = azureClient.GetChatClient(deployment);
builder.Services.AddSingleton(chatClient.AsIChatClient());

var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 4 – Create ChatController

Create `Controllers\ChatController.cs`:

```csharp
using AzureChatApi.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace AzureChatApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ChatController(IChatClient chatClient) : ControllerBase
{
    [HttpPost]
    public async Task<ActionResult<ChatReply>> Post(ChatRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Prompt))
        {
            return BadRequest(new { message = "Prompt is required." });
        }

        ChatResponse response = await chatClient.GetResponseAsync(request.Prompt, cancellationToken: cancellationToken);
        return Ok(new ChatReply("AzureOpenAI", response.Text ?? string.Empty));
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5302
```

Create `chat.json`:

```json
{
  "prompt": "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence."
}
```

```powershell
curl.exe -i -X POST http://localhost:5302/api/chat -H "Content-Type: application/json" --data-binary "@chat.json"
```

## 6. Expected Output

The reply text varies. The response must look similar to:

```text
HTTP/1.1 200 OK

{"provider":"AzureOpenAI","reply":"Order ORD-1001 for Northwind Retail totals 32.08."}
```

If a required Azure variable is missing, startup throws an error that names that variable.

## 7. Verification

1. Confirm startup fails when `AZURE_OPENAI_ENDPOINT` is missing.
2. Set valid Azure values and confirm `POST /api/chat` returns a non-empty reply.
3. Confirm the provider is `AzureOpenAI`.
4. Clear the key from the current terminal after the lab.
