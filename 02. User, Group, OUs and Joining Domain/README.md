# How to Create Organizational Units, Group, User, and Joining Window Server Domain

This process of creating User, group And OUs is called "Prestaging".

## Step 1: Create Organizational Units
1. Open Server Manager:
2. Click **Tools** in the top right
3. Select **Active Directory Users and Computers**
4. Create OUs
    - In **Active Directory Users and Computers** Window
    - Right click on your domain name (e.g, `myserver.local`)
    - Go to **New** -> **Organizational Units**
    - In **New Object** window, enter OUs name and click **Ok**

## Step 2: Create Group
1. Go into OUs where you want to create **Group**
2. Right Click inside, **New** -> **Group**
3. In **New Object** window,
    - Enter **Group name**
    - the **Group name (pre-Windows 2000)** can just leave the same as **Group name**
    - Select **Group scope** (or leave default)
    - Select **Groupt type** Choose Security for groups used to assign permissions.

## Step 3: Create User
1. Similar process as creating group
    - Right Click inside, **New** -> **User**
    - In **New Object** window, fill user infomations
    - **User logon name** is username for user to login in client computer
2. Create password
    - Click **Next**
    - Enter **Password** for new **User**
    - Select or Unselect options below if needed
    - Click **Next** -> **Finish**

## Step 4: Add User to Group
1. Navigate to where created group
2. Right click on the **Group** -> **Properties**
3. Go to **Member** Tab -> **Add**
    - Enter name of user in **Enter the object names to select**
    - Click **Check Name** it will show a pop up of users that contain those name
    - Click **Ok** -> **Add** -> **Apply** -> **Ok**

## Step 5: Joining Window Server Domain
1. Go to OUs where you want computer be create
2. Right Right Click inside, **New** -> **Computer**
3. In **New Object** window
    - enter **Computer Name** (e.g, `PC01`)
    - Click **Ok**

4. Joining Domain
    - In Client Computer with local admin right
    - **Setting** -> **System** -> **About**
    - At **Relate setting** section Click **Rename this PC (Advance)**
3. System Properties
    - Click **Change** warning will pop up, **Ok**
4. Computer Name/Domain Change
    - Enter **Computer name** (e.g, `PC01`)
    - Change **Member of** to **Domain** and enter window server name (e.g, myserver.local)
    - Click **Ok** -> **Apply** -> **OK** 
    - Restart the PC

## Step 6: Verify Client on Computer
1. Login use created user credientail
  - **Other User** (You Should see **Sign in to: `MYSERVER`**)
  - Enter the user credentail
  - Press Enter