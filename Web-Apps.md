## Checkout branch

`git checkout feature/web-app`

This is a starter branch for the workshop.

## Configure application settings

1. Web.config (WebApp project)

> Copy your KeyVault URI and paste it to the KeyVaultUri app setting.
> ![](https://user-images.githubusercontent.com/7040799/174672807-233bfe1e-423f-4aa4-ac66-d7d6bc89df05.PNG)

## Deployment

In the Visual Studio 2022 right click the WebApp project and select "Publish..." option. Follow the configuration wizard to generate your publish profile.

![](https://user-images.githubusercontent.com/7040799/174670123-c004272c-fa4b-4e67-bdd4-c5c510e4f226.png)
![](https://user-images.githubusercontent.com/7040799/174670125-d4b4abfe-dec5-4b40-baa1-7e5fdbde3829.png)
![](https://user-images.githubusercontent.com/7040799/174670129-cc0eabc1-a31e-4db6-ab0e-83f4eeade848.png)
![](https://user-images.githubusercontent.com/7040799/174670131-a97bfa27-f6a6-4308-8aa7-9e93856880c2.png)

When the publish configuration is complete, the Publish button is available in the right top corner. Don't be shy and click it ;) Once the deployment is finished the browser tab should open with the app you just deployed.

## Alerts

Open `Web.config` file and observe `system.webServer` section.

Open `Alerts` tab for Web App.

![](https://user-images.githubusercontent.com/7040799/186642467-e7e7033f-258a-47f8-bde4-3f644f8a4f6b.png)

Add new alert for Web App (not for App Service Plan) where Data Out is greater than 5MB for the last 5 minutes. 

Deploy your Web Application.

Try to open `Music` tab and watch the video.

Navigate back to alerts tab. Observe the results.

You should be able to see that the event has happened.

## Scaling (optional)

Run the app locally (requires "az login" command in Power Shell, leave console open) and observe footer value. 

Deploy your application and observe footer value.

Observe the footer

Open `App Service --> Settings --> Configuration --> General Settings` and switch Platform to 32-bit and turn off 'Always On` setting

Go to `Scale up (App Service plan)` tab and choose `Dev/test: Shared infrastructure` tier.

![](https://i.imgur.com/ksNfVhq.png)

Refresh the website and observe footer value.

Open `DevController.cs` and then navigate to `/Dev` on your Azure deployment.

Go to `Scale up (App Service plan)` tab and choose `Dev/test: B1` tier.

![](https://i.imgur.com/6vk0yIU.png)

Go to `Scale out (App Service plan)` tab and increase the number of instances (using slider).

Go to `Scale up (App Service plan)` tab and choose `Production S1` tier. Apply the change.

![](https://i.imgur.com/iL23TPF.png)

Go to `Scale out (App Service plan)` tab.

Add two autoscaling rules:

1. Increase the number of VMs by 1 each time when memory usage exceeds 90% for at least one hour
2. Set the number of instances to 6 for weekends and to 8 for evenings (20-24) during workdays

NOTE: use `+ Add a scale condition` on the bottom for each rule

## Working with App Settings

Observe `web.config` `appSettings` section and `_Layout.html` file. 

Deploy your application.

Open 'Application settings` tab.

![](https://user-images.githubusercontent.com/7040799/186643349-bee5ac5f-10f2-4ea2-a165-f4fe008f3307.png)

Add new entry in `Application settings` section setting key to `githubUrl` and value to your github account homepage.

Save the settings and refresh the page.

You should be navigated to your github homepage when you click the link in page's footer

## Cleanup
* Make sure you have Production: S1 pricing tier selected `Scale up (App Service Plan)`.
* Remove any custom scaling rules `Scale out (App Service Plan)`.
* Set instance count back to 1 `Scale out (App Service Plan)`.