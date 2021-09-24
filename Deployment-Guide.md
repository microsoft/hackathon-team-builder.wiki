Please go through the steps outlined below for a fresh deployment.

**Prerequisites**

To begin, you will need:

* [Hackathon Database](https://github.com/microsoft/NurseHackAPIs/tree/main/NH4H_2021) to authenticate and store Team data
* [HackAPI](https://github.com/microsoft/NurseHackAPIs) to interface with Hackathon Database
* [GraphQL](https://github.com/microsoft/NH4H-GraphQL) to interface with API/Hackathon Database
* Visual Studio Code with [Teams Toolkit Extension](https://marketplace.visualstudio.com/items?itemName=TeamsDevApp.ms-teams-vscode-extension) to provision app in Azure and to Deploy app to Teams
* Administrative access to Azure Active Directory
* Teams Admin access to promote Teams App after publishing
* Node Modules: 
1. npm install prettier@1.19.0
2. npm install @stardust-ui/docs-components

Update Configuration settings in *config.js*:  
- GRAPHQL_ENDPOINT: 'https://[ENDPOINT].azurewebsites.net/api/hack'
- HACKAPI_ENDPOINT: 'https://[ENDPOINT].azurewebsites.net/api'
- HACKAPI_SCOPE: 'api://[SCOPE_ID]/user_impersonation'    

### Step 0: Configuration

Since you'll be working with an existing application, this repository contains a folder **.fx** that is used to store configuration parameters. In order to deploy your Teams applications, you need access to an Azure account as well as an M365 account. The VS Code/Teams Toolkit extension provides a way for you to enter this information interactively. Currently this is the easiest way to provide this information. You can use the CLI and provide the username/passwords but it requires that MFA is turned off which is not recommended.

Under the **Accounts** section of your VS Code/Teams Toolkit extension, log in to both your Azure and M365 accounts.

[[images/teamfx-team-builder-accounts.png]]

In the **.fx\env.default.json** file, make sure you provide the correct tenantId information before proceeding.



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

### Step 3: Publish to Teams (2 Parts: Deploy to Teams & Publish)

**Deploy**

1. To deploy the application to Teams, select Publish to Teams from the Teams Toolkit menu.

[[images/PublishToTeams.png]]

2. Select Install for your organization

[[images/PublishToTeams1.png]]

_Note: VS Code will display the following message to indicate that the Application is being installed._

[[images/PublishToTeams2.png]]

**Publish**

1. Open [Teams Admin Portal](https://admin.teams.microsoft.com/) and [Manage Apps](https://admin.teams.microsoft.com/policies/manage-apps) from the Teams Admin menu.  

2. Locate the Team Builder application just deployed, click the name of the App to open the details page.  

[[images/TeamsAdmin-ManageApps1.png]]

3. Change the Publishing Status to Published.

[[images/TeamsAdmin-ManageApps2.png]]

[[images/TeamsAdmin-ManageApps3.png]]

[[images/TeamsAdmin-ManageApps4.png]]

4. You should now see the App published in the Teams App store for your organization.

[[images/TeamsAdmin-AppStore.png]]