# Setup DevOps

Create a project called "CondoManagement" in Azure DevOps.  
We need a `Service Principla` to allow the Azure DevOps to deploy and provision services on Azure.  
Before we create the service principal, we need to create somewhere to store the credietials to use it in the future and in the deployment. We will use `Key Vault` to store those credentials, but we will store that key vault in a resource group that won't be deleted.  

The script is called `setup_devops.ps1`, and you can see the full code is in file: [setup azure devops](../scripts/setup_azure_devops.ps1).  

### 2. Create a Service Principal
1. Install or make sure you have [Azure Powershell](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell?view=azps-12.1.0) installed

2. Make sure to login to your Azure subscription and get a `context:

If you are not logged in, run the following command: 

```pwsh
Connect-AzAccount
```

After login, and you have multiple subscriptions, setup your context.
 

```pwsh
Get-AzContext # to get the current active context session
Get-AzContext -ListAvailable # to get all available
```

If you have multiple subscriptions/tenats, use the following command to chose the correct one

```pwsh
# to set the active context run one of the following:
Set-AzContext -Context (Get-AzContext -Name <put here your desired context name>) 
Set-AzContext -Name <put here your desired context name>
```
