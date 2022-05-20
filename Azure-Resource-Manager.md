## Available tags

`rm-template`

## Deployment

`git checkout rm-template`

Open **azuredeploy.parameters.json** file and edit line 6. Set some custom value of the parameter avanadeAppEnvironment. The value should be unique among learners.

![Code](https://image.ibb.co/bResCn/code.png)

Open PowerShell window from the following directory:

`\avanade-azure-workshop\src\Avanade.AzureWorkshop\Avanade.AzureWorkshop.ResourceGroup`.

Type:

`az login`

Provide your credentials and continue. Now, allow untrusted script to be run:

`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

Run template deployment:

`.\deploy.ps1 -ResourceGroupLocation "westeurope" -UploadArtifacts`