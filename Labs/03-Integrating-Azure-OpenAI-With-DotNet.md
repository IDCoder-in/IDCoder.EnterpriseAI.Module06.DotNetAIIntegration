# Lab 03 – Integrating Azure OpenAI with .NET

## 1. Context

Module 05, Lab 07 showed *how to reach* Azure OpenAI. This lab is about doing it **the .NET way**: settings from configuration, checks at startup, and dependency injection. Nothing you need from that lab is assumed here.

Azure OpenAI needs an **endpoint** (your resource), a **deployment name** (the name you gave to a deployed model) and a way to **sign in** (a key, or your Microsoft Entra identity).

> **Concept – configuration layers.** .NET reads settings from several places, one on top of the other. A later layer replaces values from an earlier one:
>
> ```text
> appsettings.json  <  user secrets  <  environment variables  <  command line
> (defaults)           (your laptop)     (server)                  (one run)
> ```
>
> The same program can therefore run on a laptop, in test and in production without a code change.

> **Concept – options pattern.** Instead of reading `config["AzureOpenAI:Endpoint"]` in many places (one typo gives you `null`), you fill **one C# class** with all settings and validate it once.

## 2. Goal

- Compare hard-coded settings with layered configuration.
- Validate the settings before the first request.
- Choose key or keyless sign-in from configuration.
- Hide Azure behind `IChatClient`, so that the rest of the application does not know about it.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- For the real call in part 4 only: an Azure OpenAI resource with a chat deployment

Parts 1–3 run without Azure and always print the same result. This lab stands alone.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module06\Lab03
cd C:\LearnPath\Module06\Lab03
dotnet new console -n AzureInDotNet -f net10.0
cd AzureInDotNet
dotnet add package Azure.AI.OpenAI --version 2.1.0
dotnet add package Azure.Identity --version 1.13.2
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Extensions.Hosting --version 10.0.1
dotnet add package Microsoft.Extensions.Options.DataAnnotations --version 10.0.1
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

### Step 2 – Settings in layers

**Create:** `Layers.cs`

```csharp
using Microsoft.Extensions.Configuration;

public static class Layers
{
    public static Task RunAsync()
    {
        // WITHOUT layers: to use another deployment you must change the code and publish again.
        const string hardCoded = "support-chat";
        Console.WriteLine($"Hard-coded          : {hardCoded}");

        // WITH layers. Two in-memory layers stand in for appsettings.json and environment variables.
        Dictionary<string, string?> appSettings = new()
        {
            ["AzureOpenAI:Endpoint"] = "https://dev-ai.openai.azure.com/",
            ["AzureOpenAI:Deployment"] = "support-chat"
        };
        Dictionary<string, string?> production = new() { ["AzureOpenAI:Endpoint"] = "https://prod-ai.openai.azure.com/" };

        IConfiguration laptop = new ConfigurationBuilder().AddInMemoryCollection(appSettings).Build();
        IConfiguration server = new ConfigurationBuilder().AddInMemoryCollection(appSettings).AddInMemoryCollection(production).Build();

        Console.WriteLine($"Laptop endpoint     : {laptop["AzureOpenAI:Endpoint"]}");
        Console.WriteLine($"Server endpoint     : {server["AzureOpenAI:Endpoint"]}   <- replaced");
        Console.WriteLine($"Server deployment   : {server["AzureOpenAI:Deployment"]}   <- kept from the first layer");
        Console.WriteLine($"Typo in the name    : '{server["AzureOpenAI:Deploymnet"]}'   <- no error, just empty");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Layers.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Hard-coded          : support-chat
Laptop endpoint     : https://dev-ai.openai.azure.com/
Server endpoint     : https://prod-ai.openai.azure.com/   <- replaced
Server deployment   : support-chat   <- kept from the first layer
Typo in the name    : ''   <- no error, just empty
```

**Read the output.** The server layer replaced only the value it contains. The last line shows the weakness of reading settings by name: a typo is silent. The next step fixes that.

As an environment variable, `AzureOpenAI:Endpoint` is written with **two underscores**: `AzureOpenAI__Endpoint`.

### Step 3 – Validate at startup

**Create:** `AzureOptions.cs`

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Options;

public sealed class AzureOptions
{
    [Required, Url] public string Endpoint { get; set; } = "";
    [Required] public string Deployment { get; set; } = "";
    public string? ApiKey { get; set; }                   // empty = keyless sign-in
}

public static class Validation
{
    public static AzureOptions Load(IConfiguration config)
    {
        ServiceCollection services = new();
        services.AddOptions<AzureOptions>()
            .Bind(config.GetSection("AzureOpenAI"))       // fill the class
            .ValidateDataAnnotations();                   // check the attributes
        return services.BuildServiceProvider().GetRequiredService<IOptions<AzureOptions>>().Value;
    }

    public static Task RunAsync()
    {
        (string Label, string? Endpoint, string? Deployment)[] cases =
        [
            ("correct", "https://dev-ai.openai.azure.com/", "support-chat"),
            ("deployment missing", "https://dev-ai.openai.azure.com/", null),
            ("both wrong", "dev-ai", null)
        ];
        foreach (var (label, endpoint, deployment) in cases)
        {
            IConfiguration config = new ConfigurationBuilder().AddInMemoryCollection(new Dictionary<string, string?>
            {
                ["AzureOpenAI:Endpoint"] = endpoint, ["AzureOpenAI:Deployment"] = deployment
            }).Build();
            try
            {
                Console.WriteLine($"[{label}] ready: {Load(config).Deployment}");
            }
            catch (OptionsValidationException ex)
            {
                Console.WriteLine($"[{label}] cannot start:");
                foreach (string failure in ex.Failures) Console.WriteLine("   - " + failure);
            }
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Validation.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
[correct] ready: support-chat
[deployment missing] cannot start:
   - DataAnnotation validation failed for 'AzureOptions' members: 'Deployment' with the error: 'The Deployment field is required.'.
[both wrong] cannot start:
   - DataAnnotation validation failed for 'AzureOptions' members: 'Endpoint' with the error: 'The Endpoint field is not a valid fully-qualified http, https, or ftp URL.'.
   - DataAnnotation validation failed for 'AzureOptions' members: 'Deployment' with the error: 'The Deployment field is required.'.
```

**With or without validation?** Without it, the application starts normally and the *first customer* sees an error. With it, the application refuses to start and names every wrong setting. In a web application, add `.ValidateOnStart()` so that the check runs at startup and not at first use.

### Step 4 – Key or keyless

> **Concept.** With **keyless** sign-in there is no secret in your configuration. `DefaultAzureCredential` tries several identities: on your laptop your `az login`, on Azure the app's *managed identity*. The account needs the role **Cognitive Services OpenAI User**.

**Create:** `AzureClientFactory.cs`

```csharp
using System.ClientModel;
using Azure.AI.OpenAI;
using Azure.Identity;
using Microsoft.Extensions.AI;

public static class AzureClientFactory
{
    public static string SignInMethod(AzureOptions o) => string.IsNullOrWhiteSpace(o.ApiKey) ? "keyless" : "API key";

    public static IChatClient Create(AzureOptions o)
    {
        Uri endpoint = new(o.Endpoint);
        AzureOpenAIClient azure = string.IsNullOrWhiteSpace(o.ApiKey)
            ? new(endpoint, new DefaultAzureCredential())
            : new(endpoint, new ApiKeyCredential(o.ApiKey));
        return azure.GetChatClient(o.Deployment).AsIChatClient();
    }

    public static Task RunAsync()
    {
        foreach (string? key in new[] { "secret-key", null })
        {
            AzureOptions options = new() { Endpoint = "https://dev-ai.openai.azure.com/", Deployment = "support-chat", ApiKey = key };
            IChatClient client = Create(options);          // creating a client does not call Azure yet
            ChatClientMetadata? info = client.GetService<ChatClientMetadata>();
            Console.WriteLine($"{SignInMethod(options),-8} -> {info?.ProviderUri} model: {info?.DefaultModelId}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await AzureClientFactory.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
API key  -> https://dev-ai.openai.azure.com/ model: support-chat
keyless  -> https://dev-ai.openai.azure.com/ model: support-chat
```

Both variants return the same type, `IChatClient`. The class that uses it cannot see how you signed in.

### Step 5 – Use it with dependency injection

> **Concept – dependency injection (DI).** A class does not create the things it needs. It asks for them in its constructor, and one central place decides what it gets.

**Create:** `WithInjection.cs`

```csharp
using Microsoft.Extensions.AI;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

// Business code: no Azure, no key, no endpoint.
public sealed class TeaAdvisor(IChatClient chat)
{
    public async Task<string> AdviseAsync(string wish) =>
        (await chat.GetResponseAsync($"Suggest one tea for this wish. Reply with the name only. Wish: {wish}")).Text.Trim();
}

public static class WithInjection
{
    public static async Task RunAsync()
    {
        IConfiguration config = new ConfigurationBuilder().AddEnvironmentVariables().Build();
        if (string.IsNullOrWhiteSpace(config["AzureOpenAI:Endpoint"]))
        {
            Console.WriteLine("Skipped: set AzureOpenAI__Endpoint and AzureOpenAI__Deployment to call Azure.");
            return;
        }

        ServiceCollection services = new();
        services.AddChatClient(AzureClientFactory.Create(Validation.Load(config)));   // the only line that knows Azure
        services.AddSingleton<TeaAdvisor>();
        TeaAdvisor advisor = services.BuildServiceProvider().GetRequiredService<TeaAdvisor>();

        foreach (string wish in new[] { "something calming before sleep", "something strong in the morning" })
            Console.WriteLine($"{wish} -> {await advisor.AdviseAsync(wish)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WithInjection.RunAsync();
```

```powershell
dotnet run -- 4
```

Output **without** Azure settings:

```text
Skipped: set AzureOpenAI__Endpoint and AzureOpenAI__Deployment to call Azure.
```

With an Azure OpenAI resource, set your values and run part 4 again. You should see one tea for each wish.

```powershell
$env:AzureOpenAI__Endpoint = "https://<resource>.openai.azure.com/"
$env:AzureOpenAI__Deployment = "<deployment-name>"
$env:AzureOpenAI__ApiKey = "<your-key>"      # leave this out for keyless, and run: az login
dotnet run -- 4
```

This lab was tested without an Azure subscription, so check this last call on your own resource.

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await Layers.RunAsync();
if (only is "all" or "2") await Validation.RunAsync();
if (only is "all" or "3") await AzureClientFactory.RunAsync();
if (only is "all" or "4") await WithInjection.RunAsync();
```

## 6. Expected Output

| | Without the pattern | With the pattern |
|---|---|---|
| Another environment | Change the code | Change a setting |
| Missing setting | Error for the first customer | Clear message at startup |
| Secret | In the source code | Outside the code, or no secret at all |
| Business class | Knows Azure | Knows only `IChatClient` |

## 7. Verification

1. Part 1: the server replaced the endpoint and kept the deployment.
2. Part 2: "both wrong" lists two problems at once.
3. Part 3: two sign-in methods, one return type.
4. **Try it.** Add `[Range(1, 100)] public int MaxQuestions { get; set; } = 10;` to `AzureOptions`, and test the value 500.
5. **Think.** What must you change in `TeaAdvisor` to use Ollama instead of Azure? (Nothing.)

**Key takeaways**

- Settings live in configuration, are validated once, and never contain secrets in source control.
- Prefer keyless sign-in on Azure.
- Keep Azure in one place, and give the rest of the application an `IChatClient`.

Next: [Lab 04 – Integrating Local LLMs Using Ollama](04-Integrating-Local-LLMs-Using-Ollama.md)
