# How to Create and Use Group Policy

Group Policy is used to manage users and computers from the Domain Controller.

## Step 1: Open Group Policy Management
1. Click **Tools**
2. Select **Group Policy Management**
    - In the left pane, expand: **Forest: `myserver.local`** -> **Domains** -> **`myserver.local`**
3. Right Click on **Group Policy Object** -> **New**
4. Enter GPO **Name**
5. Click **Ok**

## Step 2: Edit a Group Policy
1. Right click the new GPO
2. Click **Edit**
3. The **Group Policy Management Editor** will open
4. Expand:
    - **Computer Configuration** for settings that apply to computers
        - e.g, for password rules, **Computer Configuration** -> **Policies** -> **Window Settings** -> **Security Settings** -> **Account Policies** -> **Password Policy**. And define rules
    - **User Configuration** for settings that apply to users

## Step 3: Link a GPO to a Domain or OU
1. In **Group Policy Management**, right click the domain or OU
2. Select **Link an Existing GPO**
3. Select the GPO
4. Click **OK**

The policy will apply to all users or computers inside the linked domain or OU that match the GPO settings.

## Step 4: Update Group Policy on a Client
1. On the client computer, open **Command Prompt** or **PowerShell**
2. Run:
   ```text
   gpupdate /force
   ```
3. Restart the client computer if the policy requires it

## Step 5: Verify the Applied Policy
1. On the client computer, open **Command Prompt** or **PowerShell**
2. Run:
   ```text
   gpresult /r
   ```
3. Check the **Applied Group Policy Objects** section