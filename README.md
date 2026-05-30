# Deploying-JML-workflow-to-Azure-Automation-Runbook
Deploying JML workflow to Azure Automation Runbook

*Running scripts manually is a security risk and prone to human error. Instead, we use **Azure Automation Runbooks
   *To do this securely, we will use a **System-Assigned Managed Identity**.
   
Phase 1: Create the Azure Automation Account
1. Log in to the Azure Portal
2. Search for **Automation Accounts** in the top search bar and select it.
3. Click **Create**.
* **Name:** `IAM-Lifecycle-Automation`
* **Region:** EastUS.
* **System assigned Managed Identity:** Ensure this is checked/enabled.
4. Click **Review + Create**, then **Create**.
5. Once deployed, go to the resource. Under **Account Settings** on the left menu, click **Identity**.
6. Copy the **Object (principal) ID** to your clipboard. You will need this in the next step. ( 35b2de15-3a47-4b47-8493-33e0a88a4fe3 )

 <img width="975" height="332" alt="image" src="https://github.com/user-attachments/assets/6394a0e6-8b9a-404b-99a4-1869e8538f27" />


Phase 2: Grant Permissions to the Managed Identity

1. Connect as an Administrator
Connect-MgGraph -Scopes "AppRoleAssignment.ReadWrite.All", "Application.Read.All"

2. Define your Managed Identity Object ID
$ManagedIdentityId = "35b2de15-3a47-4b47-8493-33e0a88a4fe3"

3. Find the Microsoft Graph Service Principal
$GraphApp = Get-MgServicePrincipal -Filter "AppId eq '00000003-0000-0000-c000-000000000000'"

4. Find the specific roles needed for JML (User Management)
$UserRole = $GraphApp.AppRoles | Where-Object Value -eq "User.ReadWrite.All"
$DirectoryRole = $GraphApp.AppRoles | Where-Object Value -eq "Directory.ReadWrite.All"
 5. Assign the roles to your Automation Account's Identity
New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $ManagedIdentityId -PrincipalId $ManagedIdentityId -ResourceId $GraphApp.Id -AppRoleId $UserRole.Id
New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $ManagedIdentityId -PrincipalId $ManagedIdentityId -ResourceId $GraphApp.Id -AppRoleId $DirectoryRole.Id

Write-Host "Success: Managed Identity can now manage users in Entra ID!" -ForegroundColor Green

Phase 3: Install Graph Modules in Azure Automation
* Azure Automation does not have the Microsoft Graph modules installed by default. We need to add them so the cloud environment understands your script commands.

1. In your Automation Account, scroll down the left menu to **Shared Resources** and click **Modules**.
2. Click **Add a module** > **Browse from gallery**.
3. Search for and install **`Microsoft.Graph.Authentication`** (Runtime version 5.1).
4. Wait for it to finish installing.
5. Search for and install **`Microsoft.Graph.Users`** (Runtime version 5.1).
 
<img width="975" height="431" alt="image" src="https://github.com/user-attachments/assets/ce4779f4-57ea-46bf-ac33-b974d7e374f2" />



Phase 4: Create and Modify the Runbook

1. Under **Process Automation** on the left menu, click **Runbooks**.
2. Click **Create a runbook**.
* **Name:** `Invoke-JMLLifecycle`
* **Runbook type:** PowerShell
* **Runtime version:** 5.1
3. Modify the Runbook
4. **CRITICAL SCRIPT CHANGE:** Replace the original `Connect-MgGraph` line at the very top of the script with this:
Write-Output "Authenticating to Microsoft Graph via Managed Identity..."
Connect-MgGraph -Identity

 <img width="975" height="419" alt="image" src="https://github.com/user-attachments/assets/44b2666d-4015-4968-b786-0cf8ff4b0830" />

6. Click **Save**, then click the **Test pane** icon.
8. If the test succeeds, close the Test Pane and click **Publish**.

Phase 5: Schedule the Automation
*In real world scenario, this runbook could run hourly to catch any HR changes. We can fetch HR records for any changes by connecting to the actual HR API endpoint such as WorkDay, WorkBrain and so on.
Example: $HRChanges = Invoke-RestMethod -Uri "https://hr.company.com/api/changes?since=$OneHourAgo" -Method Get

1. In your published `Invoke-JMLLifecycle` runbook, click **Schedules** on the left menu.
2. Click **Add a schedule** > **Link a schedule to your runbook** > **Add a schedule**.
3. Name it `Hourly-JML-Sync`.
4. Set it to **Recurring**, every **1 Hour**.
5. Click **Create** and then **OK**.

 <img width="297" height="493" alt="image" src="https://github.com/user-attachments/assets/22c14e87-41ec-470f-a204-b6bd93b1a6e6" />

