## Checkout branch
If you wish to start from this step, you can checkout the following branch:
`git checkout feature/service-bus`

## Azure Service Bus send message and add a web job

It is a time to add a web job to the project. Right click on **WebApp** project and add **New Azure WebJob Project**.

![](https://image.ibb.co/eD1J4c/add_webjob.png)

**Important!** Make sure that newly created project is in the same .Net Framework version. They should be for instance 4.8 like in our example:

![](https://image.ibb.co/eXdX7S/web_App_Version.png)![](https://image.ibb.co/d7XEMn/topic_Version.png)

It would be better if you add NuGet packages by managing them in whole solution context, so you are sure all packages are at the same version across all projects. Add **Autofac** and **Microsoft.Azure.WebJobs.ServiceBus** NuGet to **Topics** project.

![](https://image.ibb.co/hKzhVH/install_servicebus.png)

**Important!** Check if other packages such as `Newtonsoft.Json` and `WindowsAzure.Storage` are at same versions across other projects. To do so, right click on the solution, then go to "Manage NuGet Packages for solution..."

![](https://image.ibb.co/fn4VSS/Newtonsoft.png)![](https://image.ibb.co/hDuVSS/Windows_Azure_Storage.png)![](https://i.imgur.com/0scCklo.png)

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

Add reference to **Avanade.AzureWorkshop.WebApp**, check if all compiles and publish the app. At this point you should be able to consume messages.

**STOP!!!**, a task for you! Using Storage Explorer, create a **games** table.

Now, you can play a game, simply click "play a game" link under group stadings. Open Web Jobs logs to check if the message has arrived.

![](https://image.ibb.co/nnZp47/webJobs.png)

You should be able to see which group has played a game.

![](https://image.ibb.co/kKwmj7/web_Jobs_Logs.png)

At this commit you get a logic that saves played game when the message is processed. Play some games, analyze the code and see which teams advance to the next stage of championships.

## Obstacles

Please check that option `Always On` is set to `On` in application settings.

![](https://i.ibb.co/NF8bkcj/always-on.png)