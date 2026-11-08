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








