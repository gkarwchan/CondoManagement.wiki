# Setup environment:

Setup environment has two stages:

1. setup your machine: Although you can automate everything from DevOps, but you for sure need to do manual check, or manual fixing for some issues, so better to prepare your machine.
2. Prepare Azure DevOps To communicate with Azure: DevOps CI/CD will deploy to specific resource group, and give permission to DevOps to deploy to your Azure subscription. 3. Prepare Azure: Prepare Azure means create the resource group that will host your application. Although you can still automate this step from DevOps, but because this step run only once, so better to run it from your machine.  


* [Setup your machine](setup_machine)
* [Setup DevOps](setup_devops)
* [Prepare Azure](setup_azure)
