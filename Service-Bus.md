## Checkout branch (optional)
You can continue working on the branch where you currently are. In case of difficulties, you can start from the following branch:
`git checkout feature/service-bus`

## Azure Service Bus send message and add a web job

It is a time to add a web job to the project. Right click on **WebApp** project and add **New Azure WebJob Project**.

![](https://image.ibb.co/eD1J4c/add_webjob.png)

**Important!** Make sure that newly created project is in the same .Net Framework version. They should be for instance 4.8 like in our example:

![](https://i.ibb.co/RcbRhM8/bindings.png)

Install necessary packages. You can copy the following content to the **packages.config** file:
<details>
  <summary>packages.config</summary>
  
  ```xml
<?xml version="1.0" encoding="utf-8"?>
<packages>
  <package id="Autofac" version="6.4.0" targetFramework="net48" />
  <package id="Azure.Core" version="1.24.0" targetFramework="net48" />
  <package id="Azure.Core.Amqp" version="1.2.0" targetFramework="net48" />
  <package id="Azure.Identity" version="1.6.0" targetFramework="net48" />
  <package id="Azure.Messaging.ServiceBus" version="7.8.1" targetFramework="net48" />
  <package id="Azure.Security.KeyVault.Secrets" version="4.3.0" targetFramework="net48" />
  <package id="Azure.Storage.Blobs" version="12.12.0" targetFramework="net48" />
  <package id="Azure.Storage.Common" version="12.11.0" targetFramework="net48" />
  <package id="Microsoft.ApplicationInsights" version="2.20.0" targetFramework="net48" />
  <package id="Microsoft.Azure.Amqp" version="2.5.12" targetFramework="net48" />
  <package id="Microsoft.Azure.KeyVault.Core" version="3.0.5" targetFramework="net48" />
  <package id="Microsoft.Azure.Storage.Blob" version="11.2.3" targetFramework="net48" />
  <package id="Microsoft.Azure.Storage.Common" version="11.2.3" targetFramework="net48" />
  <package id="Microsoft.Azure.WebJobs" version="3.0.33" targetFramework="net48" />
  <package id="Microsoft.Azure.WebJobs.Core" version="3.0.33" targetFramework="net48" />
  <package id="Microsoft.Azure.WebJobs.Extensions" version="4.0.1" targetFramework="net48" />
  <package id="Microsoft.Azure.WebJobs.Extensions.ServiceBus" version="5.5.1" targetFramework="net48" />
  <package id="Microsoft.Azure.WebJobs.Host.Storage" version="4.0.4" targetFramework="net48" />
  <package id="Microsoft.Bcl.AsyncInterfaces" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Data.Edm" version="5.8.5" targetFramework="net48" />
  <package id="Microsoft.Data.OData" version="5.8.5" targetFramework="net48" />
  <package id="Microsoft.Data.Services.Client" version="5.8.5" targetFramework="net48" />
  <package id="Microsoft.Extensions.Azure" version="1.2.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Configuration" version="6.0.1" targetFramework="net48" />
  <package id="Microsoft.Extensions.Configuration.Abstractions" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Configuration.Binder" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Configuration.CommandLine" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Configuration.EnvironmentVariables" version="6.0.1" targetFramework="net48" />
  <package id="Microsoft.Extensions.Configuration.FileExtensions" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Configuration.Json" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Configuration.UserSecrets" version="6.0.1" targetFramework="net48" />
  <package id="Microsoft.Extensions.DependencyInjection" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.DependencyInjection.Abstractions" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.FileProviders.Abstractions" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.FileProviders.Physical" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.FileSystemGlobbing" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Hosting" version="6.0.1" targetFramework="net48" />
  <package id="Microsoft.Extensions.Hosting.Abstractions" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Logging" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Logging.Abstractions" version="6.0.1" targetFramework="net48" />
  <package id="Microsoft.Extensions.Logging.Configuration" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Logging.Console" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Logging.Debug" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Logging.EventLog" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Logging.EventSource" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Options" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Options.ConfigurationExtensions" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Extensions.Primitives" version="6.0.0" targetFramework="net48" />
  <package id="Microsoft.Identity.Client" version="4.44.0" targetFramework="net48" />
  <package id="Microsoft.Identity.Client.Extensions.Msal" version="2.21.0" targetFramework="net48" />
  <package id="Microsoft.IdentityModel.Abstractions" version="6.19.0" targetFramework="net48" />
  <package id="Microsoft.IdentityModel.JsonWebTokens" version="6.19.0" targetFramework="net48" />
  <package id="Microsoft.IdentityModel.Logging" version="6.19.0" targetFramework="net48" />
  <package id="Microsoft.IdentityModel.Tokens" version="6.19.0" targetFramework="net48" />
  <package id="Microsoft.NETCore.Platforms" version="6.0.3" targetFramework="net48" />
  <package id="Microsoft.NETCore.Targets" version="5.0.0" targetFramework="net48" />
  <package id="Microsoft.Rest.ClientRuntime" version="2.3.24" targetFramework="net48" />
  <package id="Microsoft.Rest.ClientRuntime.Azure" version="3.3.19" targetFramework="net48" />
  <package id="Microsoft.Web.WebJobs.Publish" version="17.1.361" targetFramework="net48" />
  <package id="Microsoft.WindowsAzure.ConfigurationManager" version="3.2.3" targetFramework="net48" />
  <package id="NCrontab.Signed" version="3.3.2" targetFramework="net48" />
  <package id="Newtonsoft.Json" version="13.0.1" targetFramework="net48" />
  <package id="System.Buffers" version="4.5.1" targetFramework="net48" />
  <package id="System.ComponentModel.Annotations" version="5.0.0" targetFramework="net48" />
  <package id="System.Diagnostics.DiagnosticSource" version="6.0.0" targetFramework="net48" />
  <package id="System.Diagnostics.TraceSource" version="4.3.0" targetFramework="net48" />
  <package id="System.IdentityModel.Tokens.Jwt" version="6.19.0" targetFramework="net48" />
  <package id="System.IO" version="4.3.0" targetFramework="net48" />
  <package id="System.IO.Hashing" version="6.0.1" targetFramework="net48" />
  <package id="System.Memory" version="4.5.5" targetFramework="net48" />
  <package id="System.Memory.Data" version="6.0.0" targetFramework="net48" />
  <package id="System.Net.Http" version="4.3.4" targetFramework="net48" />
  <package id="System.Numerics.Vectors" version="4.5.0" targetFramework="net48" />
  <package id="System.Private.Uri" version="4.3.2" targetFramework="net48" />
  <package id="System.Runtime" version="4.3.1" targetFramework="net48" />
  <package id="System.Runtime.CompilerServices.Unsafe" version="6.0.0" targetFramework="net48" />
  <package id="System.Runtime.InteropServices.RuntimeInformation" version="4.3.0" targetFramework="net48" />
  <package id="System.Security.Cryptography.Algorithms" version="4.3.1" targetFramework="net48" />
  <package id="System.Security.Cryptography.Encoding" version="4.3.0" targetFramework="net48" />
  <package id="System.Security.Cryptography.Primitives" version="4.3.0" targetFramework="net48" />
  <package id="System.Security.Cryptography.ProtectedData" version="6.0.0" targetFramework="net48" />
  <package id="System.Security.Cryptography.X509Certificates" version="4.3.2" targetFramework="net48" />
  <package id="System.Spatial" version="5.8.5" targetFramework="net48" />
  <package id="System.Text.Encodings.Web" version="6.0.0" targetFramework="net48" />
  <package id="System.Text.Json" version="6.0.4" targetFramework="net48" />
  <package id="System.Threading.Tasks.Dataflow" version="6.0.0" targetFramework="net48" />
  <package id="System.Threading.Tasks.Extensions" version="4.5.4" targetFramework="net48" />
  <package id="System.ValueTuple" version="4.5.0" targetFramework="net48" />
</packages>
  ```
</details>

- Autofac 6.4.0
- Azure.Messaging.ServiceBus 7.8.1
- Azure.Security.KeyVault.Secrets 4.3.0
- Microsoft.Azure.KeyVault.Core 3.0.5
- Microsoft.Azure.WebJobs.Extensions 4.0.1
- Microsoft.Azure.WebJobs.Extensions.ServiceBus 5.5.1
- Microsoft.Extensions.Configuration 6.0.1
- Microsoft.Extensions.Configuration.EnvironmentVariables 6.0.1
- Microsoft.Extensions.Configuration.UserSecrets 6.0.1
- Microsoft.Extensions.Hosting 6.0.1
- Microsoft.Extensions.Logging 6.0.0
- Microsoft.Extensions.Logging.Configuration 6.0.0
- Microsoft.Identity.Client.Extensions.Msal 2.21.0
- Newtonsoft.Json 13.0.1

Add reference to **Avanade.AzureWorkshop.WebApp**.


Create a new class **IocConfig** in the main project directory and add this content:

    using Autofac;
    using Avanade.AzureWorkshop.WebApp.BusinessLogic;
    using Avanade.AzureWorkshop.WebApp.Services;

    namespace Avanade.AzureWorkshop.Topics
    {
        public class IocConfig
        {
            private static IContainer _container;

            public IocConfig()
            {
                var builder = new ContainerBuilder();

                builder.RegisterType<GamesService>();
                builder.RegisterType<PlayersService>();
                builder.RegisterType<TeamsRepository>();
                builder.RegisterType<ImagesService>();
                builder.RegisterType<BinaryFilesRepository>();
                builder.RegisterType<SendgridService>();
                builder.RegisterType<TelemetryService>();

                _container = builder.Build();
            }

            public IContainer GetConfiguredContainer()
            {
                return _container;
            }
        }
    }

Create a new class **DelayedConfigurationSource** in the main project directory and add this content:

    public class DelayedConfigurationSource : IConfigurationSource
    {
        private IConfigurationProvider Provider { get; } = new DelayedConfigurationProvider();
        public IConfigurationProvider Build(IConfigurationBuilder builder) => Provider;
        public void Set(string key, string value) => Provider.Set(key, value);

        private class DelayedConfigurationProvider : ConfigurationProvider
        {
            public override void Set(string key, string value)
            {
                base.Set(key, value);
                OnReload();
            }
        }
    }


Paste the following code to **Program.cs** file:

    internal class Program
    {
        public static IContainer Container { get; private set; }

        static async Task Main()
        { 
            var container = new IocConfig();
            Container = container.GetConfiguredContainer();

            var delayedConfigurationSource = new DelayedConfigurationSource();

            var builder = new HostBuilder()
                .ConfigureHostConfiguration(configurationBuilder =>
                {
                    configurationBuilder.Add(delayedConfigurationSource);
                });
            builder.UseEnvironment(Environments.Development);
            builder.ConfigureLogging((context, b) =>
            {
                b.AddConsole();
            });
            builder.ConfigureWebJobs(b =>
            {
                b.AddAzureStorageCoreServices();
                b.AddServiceBus();
            });
            var host = builder.Build();
            using (host)
            {
                var manager = new SecretsManager();
                manager.Initialize();

                delayedConfigurationSource.Set("ConnectionStrings:AzureWebJobsServiceBus", GlobalSecrets.ServiceBusConnectionString);
                delayedConfigurationSource.Set("ConnectionStrings:AzureWebJobsDashboard", GlobalSecrets.StorageAccountConnectionString);
                delayedConfigurationSource.Set("ConnectionStrings:AzureWebJobsStorage", GlobalSecrets.StorageAccountConnectionString);

                await host.RunAsync().ConfigureAwait(false);
            }
        }
    }

And the following code to **Functions.cs** file:

    public class Functions
    {
        private const string SubscriptionName = "webjobssubscription";

        public async Task ProcessGameMessage([ServiceBusTrigger(nameof(GameMessageModel), SubscriptionName, Connection = "AzureWebJobsServiceBus")] GameMessageModel message, TextWriter textWriter)
        {
            await ProcessMessage(textWriter, message, async (scope, model) =>
            {
                var gamesService = scope.Resolve<GamesService>();
                var telemetryService = scope.Resolve<TelemetryService>();
                await gamesService.SaveGameResult(message);
                await WriteMessage(message.CorrelationId, textWriter);
                telemetryService.Log("Succesfully saved game result", message.CorrelationId);
            });
        }

        private static async Task ProcessMessage<TMessage>(TextWriter textWriter, TMessage message, Func<ILifetimeScope, TMessage, Task> action)
            where TMessage : BaseMessageModel
        {
            using (var scope = Program.Container.BeginLifetimeScope())
            {
                await WriteMessage($"Processing topic message {typeof(TMessage).Name}. Body: {JsonConvert.SerializeObject(message)}", textWriter);

                try
                {
                    await action(scope, message);
                }
                catch (Exception ex)
                {
                    textWriter.WriteLine($"Unexpected error {ex.Message} {ex.StackTrace} {ex.InnerException}");
                    throw;
                }

            }
        }

        private static async Task WriteMessage(string message, TextWriter writer)
        {
            await writer.WriteLineAsync(message);
        }
    }

## Configure application settings

App.config (**Topics** project)
> Copy your KeyVault URI and paste it to the KeyVaultUri app setting.
> ![](https://user-images.githubusercontent.com/7040799/174672808-c66e9bdf-7b59-4980-b07e-3ec9556a7315.PNG)

You should add whole **appSettings** section.

```xml
<appSettings>
    <add key="KeyVaultUri" value="" />
    <add key="StorageConnStrSecretName" value="storageConnectionString" />
    <add key="ServiceBusConnStrSecretName" value="serviceBusConnectionString" />
    <add key="SendgridApiKeySecretName" value="sendgridApiKey" />
</appSettings>
```

Check if all compiles and publish the app. At this point you should be able to consume messages.

Now, you can play a game, simply click "play a game" link under group stadings. Open Web Jobs logs to check logs.

![](https://image.ibb.co/nnZp47/webJobs.png)

At this commit you get a logic that saves played game when the message is processed. Play some games, analyze the code and see which teams advance to the next stage of championships.

## Obstacles

Please check that option `Always On` is set to `On` in application settings.

![](https://i.ibb.co/NF8bkcj/always-on.png)

If you cannot see new logs, please restart the application.