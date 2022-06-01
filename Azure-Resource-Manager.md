## Available tags

`rm-template`

## Deployment

`git checkout rm-template`

Open **azuredeploy.parameters.json** file and edit line 6. Set some custom value of the parameter avanadeAppEnvironment. The parameter should be at least 3 characters long. The value should be unique among learners, perhaps you can use your nickname.

![Code](https://image.ibb.co/bResCn/code.png)

Open PowerShell window from the following directory:

`\avanade-azure-workshop\src\Avanade.AzureWorkshop\Avanade.AzureWorkshop.ResourceGroup`.

Type:

`az login`

Provide your credentials and continue.

Check if you have more than one subscription:

`az account list --output table`

![List of subscriptions](https://i.ibb.co/wNgSLmc/az-list.png)

If so, then select one you wish to use:

`az account set --subscription <subscription_id>`

Run template deployment:

`.\deploy.ps1 -ResourceGroupLocation "westeurope" -UploadArtifacts`

The script should run and new resource groups should be created. One contains script files, the other the resources.

## Obstacles

In case of Powershell execution policy error, allow untrusted script to be run:

`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`