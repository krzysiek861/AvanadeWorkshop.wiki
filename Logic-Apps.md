## Available tags
`logic-apps`

## Configure Sendgrid.

Go to the Sendgrid resource and click "Configure Account now".

![Configure account](https://i.ibb.co/4YdRD5V/send1.png)

In case you see an error that says you need administrator approval, then open a new window in Accenture contex, copy the link and login. You should finally see Sendgrid's landing page.

![Landing page](https://i.ibb.co/rwFbTpq/send2.png)

Create a single sender, you should receive a verification e-mail. Once you get it, click the "Verify Single Sender" button.

![Email](https://i.ibb.co/F7JRgHH/send3.png)

Now obtain an API Key, go to API Keys and click "Create API Key".

![API Key](https://i.ibb.co/5YBzdWp/send4.png)

Put any name of the key, you can select "Full Access", click "Create & View". You should see the key now, please make sure you have copied it, there will be no chance to see it again!

![](https://i.ibb.co/Bzwyppk/send5.png)

Let's save the key, so go to the Key Vault. The Key Vault resource is located in your Resource Group. When you open it, find "Secrets".

![](https://i.ibb.co/wpBYckw/kv1.png)

Create a new secret a call it: "sendgridApiKey". We use this name in the app, so we want to name exactly: "sendgridApiKey". Save it and check if the list of secrets is just like in the picture below.

![](https://i.ibb.co/8P6vLKZ/kv2.png)

Last step in the part is to create a Sendgrid template.

## Azure Logic Apps consume message

`git checkout service-bus-process-message`

Add this code to **Topics** project, Functions.cs

        private const string NewsletterTriggerName = "Newsletter";

        public async Task ProcessNewsletter([ServiceBusTrigger(NewsletterTriggerName, SubscriptionName)] BrokeredMessage message, TextWriter textWriter)
        {
            await ProcessMessage(textWriter, new BaseMessageModel(), async (scope, model) =>
            {
                var newsletterService = scope.Resolve<NewsletterService>();
                await newsletterService.SendNewsletter();
            });
        }

Go to Portal Azure and add a new resource of the type of **Logic App**.

![](https://i.ibb.co/xYcF6Fd/add-logic-app.png)

Choose recurring trigger.

![](https://i.ibb.co/pxs32kC/start-with.png)

Set the frequency of the trigger.

![](https://i.ibb.co/G7ZGW5S/set-trigger.png)

Add another step which sends a message to the Service Bus.

![](https://i.ibb.co/xMy24XG/send-message.png)

Add **Content** parameter and set some value there.

![](https://i.ibb.co/FJrCyrs/send-message-content.png)

Test connection by running the trigger manually or wait for it. Open Web Jobs logs to check if the message has arrived.

## Azure Logic Apps send email

Open SendgridService in Services. Put your email and the template id.

    public class SendgridService
    {
        private readonly PlayersService _playersService;

        public SendgridService(PlayersService playersService)
        {
            _playersService = playersService;
        }

        public async Task<HttpStatusCode> SendEmail()
        {
            var apiKey = GlobalSecrets.SendgridApiKey;
            var client = new SendGridClient(apiKey);
            var from = new EmailAddress("from@example.com", "From Name");
            var to = new EmailAddress("to@example.com", "To Name");
            var templateId = "";

            var playerDetails = _playersService.GetRandomPlayerDetails();
            var msg = MailHelper.CreateSingleTemplateEmail(from, to, templateId,
                new
                {
                    fullName = playerDetails.FullName,
                    imageUrl = playerDetails.Images.FirstOrDefault(),
                    position = playerDetails.Position,
                    number = playerDetails.Number
                });
            msg.Subject = $"Player Card: {playerDetails.FullName}";

            var response = await client.SendEmailAsync(msg);

            return response.StatusCode;
        }
    }

Create NewsletterService in BusinessLogic.

    public class NewsletterService
    {
        private readonly SendgridService _sendgridService;

        public NewsletterService(SendgridService sendgridService)
        {
            _sendgridService = sendgridService;
        }

        public async Task SendNewsletter()
        {
            await _sendgridService.SendEmail();
        }
    }

Register new services in Autofac for both, **WepApp** and **Topics**. Look for Global.asax.cs and IocConfig.cs files.

            builder.RegisterType<GamesService>();
            builder.RegisterType<TeamsService>();
            builder.RegisterType<PlayersService>();
            builder.RegisterType<SendgridService>();
            builder.RegisterType<NewsletterService>();
            builder.RegisterType<TeamsRepository>();
            builder.RegisterType<ImagesService>();
            builder.RegisterType<BinaryFilesRepository>();