## Checkout branch (optional)
You can continue working on the branch where you currently are. In case of difficulties, you can start from the following branch:
`git checkout feature/logic-apps`

## Configure Sendgrid.

Go to the Sendgrid resource and click "Configure Account now".

![Configure account](https://i.ibb.co/4YdRD5V/send1.png)

In case you see an error that says you need administrator approval, then open a new window in Accenture contex, copy the link and login. You should finally see Sendgrid's landing page.

![Landing page](https://i.ibb.co/rwFbTpq/send2.png)

Create a single sender, you should receive a verification e-mail. Once you get it, click the "Verify Single Sender" button.

![Email](https://i.ibb.co/F7JRgHH/send3.png)

Now obtain an API Key, go to API Keys and click "Create API Key".

![API Key](https://i.ibb.co/5YBzdWp/send4.png)

Put any name of the key, you can select "Full Access", and click "Create & View". You should see the key now, please make sure you have copied it, there will be no chance to see it again!

![](https://i.ibb.co/Bzwyppk/send5.png)

Let's save the key in the Key Vault. The Key Vault resource is located in your Resource Group. When you open it, find "Secrets".

![](https://i.ibb.co/wpBYckw/kv1.png)

Create a new secret and call it: "sendgridApiKey". We use this name in the app, so we want to name exactly: "sendgridApiKey". Save it and check if the list of secrets is just like in the picture below.

![](https://i.ibb.co/8P6vLKZ/kv2.png)

Last step in the part is to create a Sendgrid template. Under Email API -> Dynamic Template section select "Create a Dynamic Template" and provide the template name.

![](https://i.ibb.co/c6RtmzQ/dt1.png)

Then select "Add version". From the design selection choose **Blank Template** and as a editor we pick **Code Editor**.

![](https://i.ibb.co/wRK2zys/dt2.png)

Replace default HTML code with the following:

	<html>
	<head>
	  <title>Player Card: {{fullName}}</title>
	  <style>
		body {
			display: flex;
			align-items: center;
			justify-content: center;
		}
		.card {
		  box-shadow: 0 4px 8px 0 rgba(0,0,0,0.2);
		  transition: 0.3s;
		  width: 250px;
		  
		}
		.card:hover {
		  box-shadow: 0 8px 16px 0 rgba(0,0,0,0.2);
		}
		.container {
		  padding: 2px 16px;
		}
		img {
			object-fit: fill;
			background: blue;
			width: 250px;
			height: 200px
		}
	  </style>
	</head>
	<body>
		<div class="card">
			<img src="{{{ imageUrl }}}" alt="Avatar">
			<div class="container">
				<h4><b>{{ fullName }}</b></h4>
				<p>Position: {{position}}</p>
				<p>Number: {{number}}</p>
			</div>
		</div>
	</body>
	</html>

In order to preview your template you can also add the following json to the **Test Data** tab:

	{
		"fullName": "John Doe",
		"imageUrl": "https://th.bing.com/th/id/R.3f28b642568815dd3ddd79ad2238be92?rik=v6pQnCJSQ0%2fXUA&pid=ImgRaw&r=0",
		"position": "MF",
		"number": 10
	}

**Remember to save your changes!** You've probably noticed the template id displayed under your template details. Save that to use in the next step.

## Consume message and send an email

Add this code to **Avanade.AzureWorkshop.Topics** project, Functions.cs

        private const string NewsletterTriggerName = "Newsletter";

        public async Task ProcessNewsletter([ServiceBusTrigger(NewsletterTriggerName, SubscriptionName, Connection = "AzureWebJobsServiceBus")] ServiceBusReceivedMessage message, TextWriter textWriter)
        {
            await ProcessMessage(textWriter, new BaseMessageModel(), async (scope, model) =>
            {
                var newsletterService = scope.Resolve<NewsletterService>();
                await newsletterService.SendNewsletter();
            });
        }

Open **SendgridService** from Services directory. Put your email (from and to) and the template id (mentioned in the previous step).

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

Create the **NewsletterService** in the BusinessLogic directory.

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

Register the new service in Autofac for both, **WepApp** and **Topics**. Look for Global.asax.cs and IocConfig.cs files.

        builder.RegisterType<NewsletterService>();


Redeploy the app.

## Create Azure Logic App

Go to Portal Azure and add a new resource.

![](https://i.ibb.co/m8y5yLG/Create1.png)

Select the type **Logic App**.

![](https://i.ibb.co/DQXJhM4/Create2.png)

Fill in the unique name, select the right region and the plan.

![](https://i.ibb.co/TLhrtHh/logicapp1.png)

Click "Review and Create" and then "Create". When the resource is created, you can click "Go to resource".

![](https://i.ibb.co/pLzPch3/logicapp2.png)

We will use visual designer to add steps to the workflow. Click "Recurrence".

![](https://i.ibb.co/y0t5nvQ/logicapp3.png)

The workflow will be run every **5** minutes (you can set any other interval, in the picture you can see 2 minutes).

![](https://i.ibb.co/G0KZfSR/Work4.png)

Add another step which sends a message to the Service Bus.

![](https://i.ibb.co/zSJP8sz/logicapp4.png)

Set the correct topic name and add **Content** parameter and set some value there.

![](https://i.ibb.co/8skGjPx/logicapp5.png)

Save changes. Test connection by running the trigger manually or wait for it. Open Web Jobs logs to check if the message has arrived.

![Run history](https://i.ibb.co/yhPLtzf/logicapp6.png)

You can always check web job logs. Open web app and find **WebJobs**. Click **Logs**.

![](https://i.ibb.co/gTY6gt8/webjob1.png)

## Obstacles

If you do not receive e-mails, please go to [https://security.microsoft.com/](https://security.microsoft.com/) and release messages that are on quarantine.