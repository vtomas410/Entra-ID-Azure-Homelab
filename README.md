# Azure/ Entra ID Homelab

***The employee identity lifecycle***

1. Joiner – User onboarding
   
    Import 20 cybersecurity contractors using a CSV file and PowerShell automation.
    
3. Identity organization

    Create dynamic groups based on department and job title.
    
5. Access provisioning
   
    Assign administrative roles and permissions based on job responsibilities.
    
7. Privileged access management
   
    Configure PIM, eligibility, activation requirements, and temporary access.
    
9. Application provisioning
    
    Create enterprise applications and automate application assignments.
    
11. Access governance
    
    Review group memberships and application access, approve or deny access.
    
13. Leaver – User offboarding
    
    Remove permissions, revoke sessions, disable accounts, and remove identities.

    ___

# **Activity 1: Bulk user onboarding and automation**

start by creating 20 fictional cybersecurity contractors.

Tools used:

- Microsoft Entra admin center
- PowerShell
- Microsoft Graph PowerShell SDK
- CSV spreadsheet


### Step 1: Access your Entra tenant

1. Go to Microsoft Entra admin center.
2. Sign in with your administrator account.
3. Open Microsoft Entra ID.
4. Explore the main sections:
    - Users
    - Groups
    - Devices
    - Enterprise applications
    - Roles and administrators
    - Monitoring and health
    - Protection

### Step 2: Create your fictional organization

Use a fictional company name such as:

`TomasHomelab Cybersecurity Services`

Your lab will simulate an organization with these departments:

- Security Operations
- Identity and Access
- Cloud Security
- Governance, Risk and Compliance
- Penetration Testing
- Threat Intelligence

  

### Step 3: Plan your test accounts

Create a spreadsheet with 20 fictional employees using Chat GPT.

### Step 4: Document your environment

Record:

- Tenant name and tenant type.
- Available Entra license.
- Administrator account used.
- Test accounts created.
- Features available or unavailable.

GitHub screenshots:

- `01-entra-dashboard.png`
- `02-tenant-overview.png`
- `03-lab-user-plan.png`

Verification: You can access your tenant and understand which features are available.

Use Microsoft Graph permissions (scopes) to authenticate and perform directory operations.

---

# Activity 2: Dynamic groups and identity organization

### 

Instead of manually adding each contractor to groups, uses dynamic membership rules.

create:

- Cybersecurity Contractors
- IAM Staff

The rules use employee attributes such as:

| Attribute | Example |
| --- | --- |
| Department | Security Contractors |
| Job title | Identity and Access Management Engineer |
| Job title | IAM Solutions Architect |
| Job title | IAM Analyst |

demonstrates operators such as:

- Equals
- Starts with
- AND
- OR

For example, users whose job titles start with IAM or Identity can automatically qualify for the IAM Staff group.

Then check the group membership and audit logs to verify that the users were added dynamically.

***Step 1: Create your CSV file***
Open Excel or Google Sheets and create these columns:
displayName,userPrincipalName,department,jobTitle

James Carter,james.carter@yourtenant.onmicrosoft.com,Security Operations,SOC Analyst

Sarah Miller,sarah.miller@yourtenant.onmicrosoft.com,Identity and Access Management,IAM Analyst

David Wilson,david.wilson@yourtenant.onmicrosoft.com,Cloud Security,Cloud Security Analyst

Emily Davis,emily.davis@yourtenant.onmicrosoft.com,Governance Risk and Compliance,GRC Analyst

***Step 2: Create accounts through the portal***
1. Open Microsoft Entra admin center.
2. Select Entra ID → Users → All users.
3. Select Bulk operations → Bulk create.
4. Download the CSV template.
5. Enter your fictional users using the template's required columns.
6. Upload the completed CSV.
7. Review the validation results.
8. Submit the bulk creation.
9. Open All users and verify the accounts exist.

***Step 3: Add user attributes***
Open a test user.
1. Select Properties.
2. Find the job title field.
3. Enter the department.
4. Enter the user's office location if applicable.
5. Save your changes.
Repeat for your remaining accounts if the CSV didn't populate all attributes.

***Step 4: Automate onboarding with PowerShell***
Once you've successfully created users manually, repeat the process using Microsoft Graph PowerShell.

Install the SDK:

"Install-Module Microsoft.Graph -Scope CurrentUser"

More Steps....

***Step 5: Verify onboarding***
1. Go to Users → All users.
2. Search for each account.
3. Confirm department and job title.
4. Confirm the accounts are enabled.
5. Review the audit logs for user creation events.

GitHub screenshots:
- 01-contractor-csv.png (use fake data)
- 02-bulk-user-creation.png
- 03-created-users.png
- 04-user-properties.png
- 05-powershell-results.png
Verification: Your fictional users exist, have the correct attributes, and can be found in the tenant.

---

# Module 3 — Dynamic security groups

**Objective:** Automatically organize users based on their department or job title.

Instead of manually adding every SOC analyst to a SOC group, Entra ID can evaluate user attributes and automatically manage membership.

**Step 1: Create your first group**
1. Go to Entra ID → Groups → All groups.
2. Select New group.
3. Choose Security as the group type.
4. Name it Cybersecurity Contractors.
5. Set Membership type to Dynamic User.
6. Select Add dynamic query.

**Step 2: Configure the rule**
For a group containing all your cybersecurity contractors, you could use:

(user.department -eq "Security Operations")

For your IAM group, use:

(user.department -eq "Identity and Access Management")

You could also create a broader group using multiple departments:

(user.department -eq "Security Operations") or
(user.department -eq "Identity and Access Management")

Use the rule editor's text mode if necessary.

**Step 3: Save and test**
1. Select Validate rules if available.
2. Test the rule against one of your fictional users.
3. Save the rule.
4. Create the group.
5. Open the group and check its membership.
6. Allow time for membership processing.
Step 4: Test automatic membership
1. Open a fictional user's profile.
2. Change their department from Security Operations to Cloud Security.
3. Save.
4. Return to the dynamic group.
5. Wait for membership to update.
6. Confirm that the user is removed from the SOC group.
This is a great demonstration of automated identity management.

GitHub screenshots:
- 01-dynamic-group-created.png
- 02-dynamic-rule.png
- 03-group-members.png
- 04-membership-change.png
Verification: Changing a user's attributes automatically changes their group membership.

Licensing note: Dynamic membership generally requires Entra ID P1 or an applicable qualifying license.

---

# Module 4 — Audit logs and sign-in investigations

**Objective:** Learn how to investigate identity activity. This is one of the most important modules for your future SOC analyst transition.

**Step 1: Open audit logs**
1. Go to Entra ID → Monitoring & health → Audit logs.
2. Set a time range that includes your recent activity.
3. Look for activities involving:
   - Create user
   - Update user
   - Add member to group
   - Remove member from group
   - Add application assignment
   - Update user properties

**Step 2: Investigate a user creation event**
1. Find an event associated with one of your newly created users.
2. Open the event.
3. Review:
   - Activity date and time.
   - Initiated by.
   - Target resources.
   - Activity name.
   - Result.
4. Record who created the account and whether the operation succeeded.

**Step 3: Open sign-in logs**
1. Go to Entra ID → Monitoring & health → Sign-in logs.
2. Filter by one of your test accounts.
3. Review the available sign-in records.
4. Open a record.

Look at:
<img width="532" height="350" alt="Screenshot 2026-11-08 at 9 43 41 AM" src="https://github.com/user-attachments/assets/a5cc7a19-fd0b-4061-aa71-9030b2e3e342" />

**Step 4: Generate test activity**
Using a test account:
1. Sign in successfully.
2. Sign out.
3. Attempt a login with an intentionally incorrect password.
4. Sign in successfully again.
5. Return to sign-in logs.
6. Compare the successful and failed events.

Don't repeatedly guess passwords or deliberately lock out accounts.

**Step 5: Write a SOC investigation report**
Create a report in GitHub:

Investigation: Failed Sign-In Activity

Account: test.soc@yourtenant.onmicrosoft.com

Event:
Failed sign-in attempt

Time:
[Insert observed timestamp]

Source IP:
[Insert observed IP]

Application:
[Insert observed application]

Result:
[Insert observed result]

Investigation:
[Explain what the logs show]

Conclusion:
[Explain whether the activity was expected or suspicious]

Recommended action:
[Explain what you would do next]

Don't label activity malicious just because a login failed. Explain what the evidence supports.

**GitHub screenshots:**
- 01-audit-logs.png
- 02-user-creation-event.png
- 03-successful-signin.png
- 04-failed-signin.png
- 05-signin-details.png

---

# Module 5 — Group ownership and administrative units

Objective: Learn how an organization delegates administrative responsibility without giving everyone full tenant privileges.
**Part A: Group ownership**
1. Go to Entra ID → Groups → All groups.
2. Open Cybersecurity Contractors.
3. Select Owners.
4. Select Add owners.
5. Choose a fictional senior employee.
6. Save.
7. Return to the group and verify the owner appears.


**Why this matters:** A group owner can help manage group membership without needing to be a Global Administrator.
**Part B: Create an administrative unit**
1. Go to Entra ID → Roles & admins → Administrative units.
2. Select Add.
3. Name it Security Operations.
4. Add a description.
5. Select Next.
6. Add your SOC test users as members.
7. Review and create the administrative unit.

   
**Part C: Assign a scoped role**
1. Open the administrative unit.
2. Select Roles and administrators.
3. Select Add assignments.
4. Choose a suitable role for your lab.
5. Select a test administrator.
6. Review the scope.
7. Complete the assignment.
For a practical exercise, investigate which administrative tasks that role can perform within the unit and which tasks it cannot perform elsewhere.

**GitHub screenshots:**
- 01-group-owner.png
- 02-administrative-unit.png
- 03-administrative-unit-members.png
- 04-scoped-role-assignment.png


Verification: You can identify the group owner, the administrative unit members, and the scope of the delegated role.

---

# Module 6 — Role-based access control (RBAC)

**Objective:** Give employees only the permissions needed for their jobs.

**Step 1: Understand the roles**
Start with these examples:
<img width="572" height="267" alt="Screenshot 2026-11-08 at 9 50 09 AM" src="https://github.com/user-attachments/assets/e3327a9c-bf82-408e-920e-bda84eb584eb" />
Avoid assigning Global Administrator unless absolutely necessary.

**Step 2: Create role assignments**
1. Go to Entra ID → Roles & admins.
2. Search for Security Reader.
3. Open the role.
4. Select Add assignments.
5. Select your fictional SOC analyst account.
6. Confirm the assignment.
7. Repeat for other roles using suitable test accounts.


**Step 3: Build a role assignment plan**
For example:
<img width="473" height="198" alt="Screenshot 2026-11-08 at 9 51 24 AM" src="https://github.com/user-attachments/assets/a5b66282-8613-4d01-84af-98c90221bb08" />

This is an example assignment plan, not a recommendation to grant these roles without checking the responsibilities.

**Step 4: Test the permissions**
1. Open a private/incognito browser window.
2. Sign in as your test administrator.
3. Attempt an action within that role's permissions.
4. Attempt an action outside that role's permissions, if safe to test.
5. Record what the account can and cannot do.
6. Return to your main administrator account and review the assignments.


**Step 5: Explore custom roles**
If your license and tenant support it:
1. Go to Roles & admins.
2. Select New custom role.
3. Name it SOC Analyst - Lab.
4. Add only appropriate read permissions.
5. Review the permissions carefully.
6. Create the role.
7. Assign it to your SOC test account.
8. Verify the resulting access.

A custom role should be based on specific permissions available in the portal, not just a job title.

**GitHub screenshots:**
- 01-roles-dashboard.png
- 02-security-reader-assignment.png
- 03-custom-soc-role.png
- 04-role-permission-test.png
---

# Module 7 — Privileged Identity Management (PIM)

Objective: Learn how to give administrators temporary access instead of leaving powerful permissions active all the time.

PIM introduces two important concepts:
- Active: The user currently has the role's permissions.
- Eligible: The user is allowed to activate the role when needed.

**Step 1: Open PIM**
1. Go to Microsoft Entra admin center.
2. Open ID Governance.
3. Select Privileged Identity Management.
4. Select Microsoft Entra roles.
5. Explore the role management dashboard.


**Step 2: Assign an eligible role**
1. Open Microsoft Entra roles → Roles.
2. Select Add assignments.
3. Choose Security Administrator or another suitable lab role.
4. Select a fictional administrator account.
5. Select Next.
6. Under assignment type, choose Eligible.
7. Set a start and end date if available.
8. Select Assign.

**Step 3: Configure activation settings**
1. In PIM, open Microsoft Entra roles.
2. Find Settings or Role settings.
3. Select the role you assigned.
4. Review the activation settings.
5. Configure available requirements, such as:
   - Require MFA.
   - Require justification.
   - Require approval.
   - Set maximum activation duration.
6. Save your configuration.
The exact options depend on the tenant and licensing.

**Step 4: Activate the role**
1. Sign in as the eligible test administrator.
2. Open PIM.
3. Select My roles → Microsoft Entra roles.
4. Find the eligible role.
5. Select Activate.
6. Complete any required verification.
7. Enter a reason, such as:
Investigating a simulated security incident in the lab.
8. Submit the activation.
9. Verify the role becomes active for the configured period.
    
**Step 5: Deactivate and verify**
1. Return to My roles.
2. Find the active role.
3. Select Deactivate, if available.
4. Confirm the role is no longer active.
5. Review the PIM audit history.
   
**GitHub screenshots:**
- 01-pim-dashboard.png
- 02-eligible-role.png
- 03-role-activation-settings.png
- 04-activation-request.png
- 05-active-role.png
- 06-deactivated-role.png
Verification: You can demonstrate an eligible role, activate it with a reason, and remove the active privilege.

---

# Module 8 — Enterprise applications

**Objective:** Learn how Entra ID manages which users can access applications.

For this lab, you'll create fictional application entries representing tools used by different cybersecurity departments.

**Step 1: Plan your applications**
<img width="558" height="228" alt="Screenshot 2026-11-08 at 10 19 18 AM" src="https://github.com/user-attachments/assets/62956658-014b-4ee9-855e-eb7a135146eb" />
These are simulated applications. Creating an enterprise application entry does not give you a real Sentinel, Defender, or other paid product subscription.

**Step 2: Create an application entry**
1. Go to Entra ID → Enterprise apps → All applications.
2. Select New application.
3. Select Create your own application.
4. Enter SOC Investigation Portal.
5. Select the option to integrate an application not found in the gallery.
6. Select Create.
Repeat for the other fictional applications.

**Step 3: Configure application properties**
1. Open the application you created.
2. Select Properties.
3. Review the available settings.
4. Set Enabled for users to sign in? to Yes.
5. Set Assignment required? to Yes.
6. Set Visible to users? according to your lab's needs.
7. Save.

**Step 4: Assign users**
1. Open the application.
2. Select Users and groups.
3. Select Add user/group.
4. Select the appropriate test user or group.
5. Select a role if the application offers one.
6. Select Assign.
7. Verify the assignment appears.

**Step 5: Test access**
1. Sign in as an assigned test account.
2. Open the My Apps portal if the application is visible there.
3. Check whether the application appears.
4. Repeat with a user who has not been assigned.
5. Record what happens in each case.

Remember: a placeholder application might not have a working application sign-in page. Your test here is the Entra assignment and access configuration, not a real connection to a third-party service.

GitHub screenshots:
- 01-enterprise-applications.png
- 02-soc-app-created.png
- 03-application-properties.png
- 04-user-assignment.png
- 05-my-apps-portal.png

---

# Module 9 — Automate application assignments with PowerShell

Objective: Automatically assign the correct applications to users based on their departments.

This is a good IAM portfolio project because it demonstrates automation and reduces manual access-management work.

**Step 1: Create an application assignment CSV**
Create application-assignment-map.csv.

Department,Application

Security Operations,SOC Investigation Portal

Identity and Access Management,IAM Management Portal

Cloud Security,Cloud Security Dashboard

Governance, Risk and Compliance,GRC Compliance Portal

Threat Intelligence,Threat Intelligence Portal

Make sure the department values match the actual values in your user accounts.

**Step 2: Understand the assignment process**
Your script should:
1. Connect to Microsoft Graph.
2. Read your CSV.
3. Retrieve users.
4. Check each user's department.
5. Find the matching application service principal.
6. Assign the user to the application.
7. Record successful and unsuccessful assignments.

**Step 3: Connect to Microsoft Graph**
For a manual lab exercise, start with (input this):

Install-Module Microsoft.Graph -Scope CurrentUser

Connect-MgGraph -Scopes `
    "User.Read.All",
    "Application.Read.All",
    "AppRoleAssignment.ReadWrite.All"

These are examples of delegated permissions to investigate, not a blanket recommendation to grant them all. Review the minimum permissions required for the exact operations you implement.

**Step 4: Retrieve your users**

$Users = Get-MgUser -All -Property `
    "DisplayName,UserPrincipalName,Department,JobTitle"


Review the returned users:

$Users | Select-Object DisplayName, UserPrincipalName, Department

**Step 5: Retrieve your enterprise applications**

$Apps = Get-MgServicePrincipal -All -Property `
    "DisplayName,Id,AppRoles"

Review the applications:

$Apps | Select-Object DisplayName, Id

**Step 6: Build the assignment logic**
Before writing the final automation script, manually assign one test user to one application using Module 8.

Then use Microsoft Graph's New-MgUserAppRoleAssignment operation to automate assignments. You need the user's object ID, the application's service principal ID, and the appropriate app role ID. For an application using only default access, the assignment details differ from an application with defined app roles.

**Step 7: Log the results**
Your script should export:

UserPrincipalName
Department
Application
AssignmentStatus
Date
Error

For example, a successful result might look like:

james.carter@yourtenant.onmicrosoft.com
Security Operations
SOC Investigation Portal
Success
[Observed date]

Don't fill the report with assumed successes. Use the actual output of your script.

GitHub screenshots:
- 01-assignment-csv.png
- 02-graph-connected.png
- 03-application-service-principals.png
- 04-script-output.png
- 05-assignment-results.csv
Verification: Your script assigns the correct application to the correct user and creates a record of what happened.

---

# Module 10 — Group access reviews

Objective: Periodically check whether users still need access to a group.

Imagine your company has 20 cybersecurity contractors. Some contracts end, some employees change departments, and some no longer need access to sensitive groups.

Access reviews help catch outdated permissions.

**Step 1: Open Access Reviews**
1. Go to Entra ID → ID Governance → Access Reviews.
2. Select New access review.
3. Select Teams + Groups or the relevant group review option.
4. Choose the group you want to review.
For this exercise, use Cybersecurity Contractors if it is supported by your tenant's access-review feature. If your dynamic group isn't selectable, create a separate assigned-membership security group for the review exercise.

**Step 2: Configure the review**
1. Name it Cybersecurity Contractor Quarterly Review.
2. Add a description.
3. Select the users to review.
4. Choose a reviewer, such as your fictional SOC Lead.
5. Set a review duration, such as 7 days.
6. Enable justification if available.
7. Configure notifications and reminders if available.
8. Review the settings and create the review.

**Step 3: Perform the review**
1. Sign in as the reviewer.
2. Open the access review.
3. Review each person.
4. Examine their job title and department.
5. Decide whether they still need access.
6. Approve or deny each user.
7. Add a justification for each decision.
Example:
<img width="572" height="154" alt="Screenshot 2026-11-08 at 10 42 29 AM" src="https://github.com/user-attachments/assets/fd6a7ce9-a4a0-49c9-a3d2-f5092bfdc6ae" />

These are example decisions; use your actual test accounts and explain the reason for each decision.

**Step 4: Apply the results**
1. Return to the access review as an administrator.
2. Review the decisions.
3. Stop or complete the review when appropriate.
4. Apply the results.
5. Verify that denied users have the expected access removed.

**GitHub screenshots:**
- 01-access-review-created.png
- 02-review-settings.png
- 03-reviewer-decisions.png
- 04-review-results.png
- 05-access-removal.png
    
---

# Module 11 — Application access reviews

Objective: Review who has access to your enterprise applications, not just who belongs to your groups.

**Step 1: Open Access Reviews**
1. Go to ID Governance → Access Reviews.
2. Select New access review.
3. Select Applications as the resource type.
4. Choose your SOC Investigation Portal.
5. Select the users whose assignments should be reviewed.

**Step 2: Configure the reviewer**
1. Select your fictional SOC Lead as reviewer.
2. Set the review duration.
3. Require a justification if available.
4. Enable notifications and reminders if available.
5. Review the configuration.
6. Create the access review.

**Step 3: Review application assignments**
The reviewer should consider:
- Does this user still work in the department?
- Does their job require this application?
- Is their current access appropriate?
- Has the user changed departments?
- Is the user still an active contractor?


**Step 4: Apply the review results**
1. Approve users who still require access.
2. Deny users who no longer require access.
3. Complete the review.
4. Apply the results.
5. Return to the enterprise application.
6. Check whether denied users' assignments have been removed.

**GitHub screenshots:**
- 01-application-review.png
- 02-reviewer-decisions.png
- 03-application-access-results.png
- 04-removed-application-assignment.png
Verification: You can demonstrate an application access review and show what happened to denied assignments.

---

# Module 12 — User offboarding

**Objective:** Securely remove a contractor's access when they leave the organization.

This is an important IAM skill because former employees should not retain access to company resources.

**Step 1: Select a test contractor**
Choose a fictional account such as:

james.carter@yourtenant.onmicrosoft.com

Before offboarding, document:
- Group memberships.
- Enterprise application assignments.
- Administrative roles.
- Whether the user has active sessions.

**Step 2: Block sign-in**
1. Go to Entra ID → Users → All users.
2. Open the test contractor.
3. Find Block sign-in or the account-enabled setting.
4. Set the account to blocked/disabled.
5. Save.
6. Verify the account is disabled.


**Step 3: Revoke active sessions**
1. Open the user's profile.
2. Find Revoke sessions.
3. Select it.
4. Confirm the action.
5. Record the result.
This invalidates refresh tokens and requires reauthentication, but don't assume every existing application session terminates immediately.

**Step 4: Remove group memberships**
1. Open the user profile.
2. Select Groups.
3. Review the group memberships.
4. Remove the user from applicable assigned-membership groups.
For dynamic groups, update the attributes or conditions that control membership. You cannot manually remove a user from a dynamic membership group while they still satisfy its rule.

**Step 5: Remove application assignments**
1. Open Enterprise applications.
2. Open each application assigned to the contractor.
3. Select Users and groups.
4. Find the contractor.
5. Remove their assignment.

**Step 6: Remove administrative roles**
1. Open Roles and administrators or the relevant PIM assignment area.
2. Search for the contractor.
3. Remove any permanent or eligible administrative role assignments.
4. Verify the assignments are gone.


**Step 7: Verify offboarding**
Return to the user account and confirm:
- Sign-in is blocked.
- Sessions have been revoked.
- Relevant group access is removed.
- Application assignments are removed.
- Administrative roles are removed.

For your lab, leave the account disabled for a while so you can inspect the results and audit trail. You don't need to delete it immediately.

GitHub screenshots:
- 01-offboarding-user.png
- 02-account-disabled.png
- 03-sessions-revoked.png
- 04-group-access-removed.png
- 05-application-access-removed.png
- 06-role-assignments-removed.png
Verification: You can demonstrate a complete offboarding process and explain the difference between disabling an account and deleting it.

---

# Bonus Module 14 — MFA and Conditional Access

Objective: Require users to prove their identity using more than just a password.

This is particularly valuable for your SOC goals because compromised passwords are a common way attackers attempt to access accounts.

We'll build this in three parts:
1. Configure Microsoft Authenticator.
2. Require MFA using Conditional Access.
3. Investigate MFA activity through sign-in logs.

**Step 1: Open authentication methods**
1. Go to Microsoft Entra admin center.
2. Open Entra ID → Authentication methods → Policies.
3. Find Microsoft Authenticator.
4. Open its configuration.

**Step 2: Enable Microsoft Authenticator**
1. Enable the method if it is disabled.
2. Under Target, choose the users or group you want to include.
3. For your first test, select a small test group or one test user.
4. Review the available configuration options.
5. Save.

**Step 3: Register your test user**
1. Open a private browser window.
2. Sign in using your fictional test account.
3. Navigate to Microsoft Security Info.
4. Select Add sign-in method.
5. Choose Microsoft Authenticator.
6. Follow the registration instructions.
7. Scan the QR code using the Authenticator app.
8. Complete the verification.
9. Confirm the method appears in the user's security information.

For a test account, you can use an authenticator device you control. Don't register a real employee's personal device without permission.

**Step 4: Verify registration**

Return to the Entra admin center and inspect the user's authentication methods.

Capture:
- Authentication methods policy.
- Microsoft Authenticator enabled.
- Test user's registration.
- Successful verification.

**Create a Conditional Access policy**

Objective: Require MFA when selected users access selected applications.

Conditional Access works like an if/then rule:

If a user tries to access a resource, then require MFA before granting access.

**Step 1: Open Conditional Access**
1. Go to Entra ID → Conditional Access → Policies.
2. Select New policy.
3. Name the policy:
CA001 - Require MFA for Cybersecurity Contractors

**Step 2: Select users and groups**
1. Open Users or workload identities.
2. Under Include, select Select users and groups.
3. Select your contractor test group.
4. Under Exclude, exclude your emergency access account.
5. Save the selections.
Do not apply this policy to every account while you're still learning. Keep a separate emergency access account outside the policy to avoid locking yourself out.

**Step 3: Select target resources**
1. Open Target resources.
2. Select the resources you want to protect.
3. For your first test, choose an appropriate supported cloud application.
4. Save your selection.
You can expand the scope later after testing.

**Step 4: Configure access controls**
1. Open Access controls → Grant.
2. Select Grant access.
3. Select Require multifactor authentication.
4. Confirm the selection.
5. Save.
Step 5: Enable report-only mode

At the bottom of the policy:
1. Select Report-only.
2. Review the policy.
3. Select Create.
Report-only lets you evaluate the policy's effect before enforcing it.

**Step 6: Test the policy**
1. Sign in as your test contractor.
2. Attempt to access the selected resource.
3. Open the sign-in logs.
4. Find the sign-in event.
5. Review the Conditional Access tab.
6. Check whether the policy was evaluated and what result it produced.
If the results look correct and you've verified that you won't lock yourself out, you can switch the policy to On and test again.

Important: Conditional Access generally requires Microsoft Entra ID P1 or a qualifying license. If you don't have access, document the policy design and licensing limitation rather than claiming it was enforced.

**Investigate MFA sign-in activity**

Objective: Investigate whether users successfully completed MFA and identify suspicious authentication behavior.

This is where your IAM project starts becoming a SOC analyst project.

**Step 1: Generate test sign-ins**

Using your test account:
1. Sign in normally.
2. Complete the MFA prompt.
3. Sign out.
4. Sign in again and generate another test event.
5. If appropriate, test a failed authentication scenario using a controlled test.

**Step 2: Open sign-in logs**
1. Go to Entra ID → Monitoring & health → Sign-in logs.
2. Filter by your test account.
3. Select a recent event.
4. Open Authentication Details.
5. Review the Conditional Access tab.
Step 3: Investigate the authentication details

Look for:
<img width="580" height="311" alt="Screenshot 2026-11-08 at 10 52 50 AM" src="https://github.com/user-attachments/assets/3aa972d0-49f3-4e65-a486-47b9c9c117f9" />

**Step 4: Create a simulated investigation**

Use this report in GitHub:

Investigation: MFA Authentication Activity

User:
[Insert test account]

Date and time:
[Insert observed timestamp]

Source IP:
[Insert observed IP]

Application:
[Insert application]

MFA required:
[Yes / No]

MFA result:
[Successful / Failed / Interrupted / Not satisfied]

Conditional Access:
[Applied / Not applied]

Investigation findings:
[Describe what happened]

Conclusion:
[Expected activity / Suspicious activity / Inconclusive]

Recommended response:
[Explain your next steps]


**Step 5: Investigate a suspicious scenario**

Imagine a contractor reports that they did not attempt to sign in.

Your investigation should include:
1. Review recent sign-in history.
2. Identify unfamiliar IP addresses or locations.
3. Check authentication details.
4. Look for repeated failures.
5. Determine whether MFA was completed.
6. Review other activity around the same time.
7. Recommend appropriate action, such as blocking sign-in, revoking sessions, and resetting credentials if compromise is suspected.
Don't treat an unfamiliar location or failed MFA prompt as proof of compromise. Correlate multiple pieces of evidence.

**GitHub screenshots:**
- 01-authentication-methods.png
- 02-authenticator-registration.png
- 03-conditional-access-policy.png
- 04-report-only-results.png
- 05-successful-mfa-signin.png
- 06-failed-mfa-signin.png
- 07-mfa-investigation.png















