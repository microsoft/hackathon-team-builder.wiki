Please go through the steps outlined below for a fresh deployment.

**Prerequisites**

To begin, you will need:

* [Hackathon Database](https://github.com/microsoft/NurseHackAPIs/tree/main/NH4H_2021) to authenticate and store Team data
* [HackAPI](https://github.com/microsoft/NurseHackAPIs) to interface with Hackathon Database
* Visual Studio Code with [Teams Toolkit Extension](https://marketplace.visualstudio.com/items?itemName=TeamsDevApp.ms-teams-vscode-extension) to provision app in Azure and to Deploy app to Teams
* Administrative access to Azure Active Directory
* Teams Admin access to promote Teams App after publishing

### Step 0: Configuration

Since you'll be working with an existing application, this repository contains a folder **.fx** that is used to store configuration parameters. In order to deploy your Teams applications, you need access to an Azure account as well as an M365 account. The VS Code/Teams Toolkit extension provides a way for you to enter this information interactively. Currently this is the easiest way to provide this information. You can use the CLI and provide the username/passwords but it requires that MFA is turned off which is not recommended.

Under the **Accounts** section of your VS Code/Teams Toolkit extension, log in to both your Azure and M365 accounts.

<img src="images/teamfx-team-builder-accounts.png"/>

In the **subscriptionInfo.json** file, make sure you provide the correct subscription/tenantId information before proceeding.


### Step 1: Provision Team Builder Resources in Azure

1. Open Visual Studio Code.

2. Select the Teams Toolkit from the sidebar by selecting the Teams icon.

3. Select Provision in the Cloud.

[[images/provisioning-commands.png]]

4. If required, select a subscription to use for the Azure resources.

5. A dialog warns you that costs may be incurred when running resources in Azure. Press Provision.

[[images/provision-warning.png]]

### Step 2: Deploy to the Cloud

After the Provisioning process is complete and all resources have been created in Azure, select Deploy to the Cloud from the Teams Toolkit menu.  This will deploy the application to the azure resources that were created.  Note: If you need to update the application, you will use this process to re-deploy the update.

### Step 3: Publish to Teams

1. To deploy the application to Teams, select Publish to Teams from the Teams Toolkit menu.

1. Open [Teams Admin Portal](https://admin.teams.microsoft.com/) and [Manage Apps](https://admin.teams.microsoft.com/policies/manage-apps) from the Teams Admin menu.  

1. Locate the Team Builder application just deployed, click the name of the App to open the details page.  

1. Change the Publishing Status to Published.