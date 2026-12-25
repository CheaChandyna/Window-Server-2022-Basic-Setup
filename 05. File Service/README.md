# How to Set Up a File Service

This guide creates a network shared folder that domain users and groups can access.

## Step 1: Install the File Server Role
1. Open **Server Manager**
2. Click **Manage** -> **Add Roles and Features**
3. Select **Role-based or feature-based installation**
4. Select your server
5. Expand **File and Storage Services**
6. Expand **File and iSCSI Services**
7. Check **File Server**
8. Click **Next** -> **Install**
9. Restart the server

## Step 2: Create a Shared Folder
1. Open **File Explorer**
2. Create a folder on a local drive or a separate data drive

Example:
```text
D:\Shares
```

You can create subfolders inside it for each department or purpose.

Example:
```text
D:\Shares\HR
D:\Shares\IT
D:\Shares\Public
```

## Step 3: Share the Folder
1. Right click the folder
2. Select **Properties**
3. Open the **Sharing** tab
   - Click **Advanced Sharing**
   - Check **Share this folder**
   - Enter a share name (or Leave defualt)
7. Click **Permissions**
   - Click **Add...**
   - Enter name of User or Group in **Enter the object names to select**
   - Click **Check Name** it will show a pop up of Users or Group that contain those name
   - Click **Ok** -> **Add** -> **Apply**
8. Ciick On User or Group to Edit set it permission
   - **Read** for viewing and opening files
   - **Change** for reading, creating, editing, and deleting files
   - **Full Control** only for administrators or trusted users
7. Click **Apply** -> **OK**

The share is then available using:
```text
\\<server-name>\Share
```

Example:
```text
\\MYSERVER\Share
```

## Step 5: Configure NTFS Permissions
Share permissions and NTFS permissions both apply. The more restrictive permission is used.

1. Right click the folder
2. Select **Properties**
3. Open the **Security** tab
4. Click **Edit**
5. Click **Add**
6. Enter a domain user or group
7. Click **Check Names** -> **OK**
8. Select the required permissions
9. Click **Apply** -> **OK**

Recommended permissions:
- Administrators: Full Control
- Department group: Modify or Read
- Domain Users: Read only if everyone needs access
- Do not give **Everyone** or **Domain Users** write access unless it is intentionally required

## Step 6: Test Access from a Client
1. On a client computer, open **File Explorer**
2. In the address bar, enter:
   ```text
   \\MYSERVER\Share
   ```
3. Sign in with a domain account if prompted
4. Create or open a test file

The access result should match the user or group permissions.