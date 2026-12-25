# How to set up Active Directory Domain Services

## Step 1: Change Server Name
1. Set Server Name:
    - In **Server Manager** Click **Local Server**
    - Click **Computer Name**, system properties should pop up
    - Click **Change** -> **OK**
    - Enter Server **Computer name**
    - Click **Ok** and **Apply**
    
## Step 2: Set Static IP for Window Server
1. Open Setting
    - Go to **Network & Internet** -> **Status** -> **Change adaptor option**
2. Network Connection
    - Right click on the network adaptor -> **Properties**
    - Select on **Internet Protocol Version 4 (TCP/IPv4)** and Click **Properties**
3. Config Static IP Address
    - Pick **Use the following IP Address**
    - Enter **IP Address**, **Subnet mask**, **Default gateway**. Ex:
      - IP Address:  192.168.1.100
      - Subnet mask: 255.255.255.0
      - Default gateway: 192.168.1.1 <--- (your router ip or broadcast)

    - At the bottom pick **Use the Following DNS server addresses**
    - Enter **Preferred DNS server** should be your window server ip address. Ex:
        - Preferred DNS server: 192.168.1.100
        - Alternate DNS sever: (can leave blank if u don't have one)

    - Click **Ok** and done.
---

## Step 3: Install Active Directory Domain Services
1. Open Server Manager:
2. Add Roles and Features:
    - Click **Manage** -> **Add Roles And Features**.
3. Select Installation Type:
    - Choose **Role-based or feature-based installation**
4. Server Selection
    - Pick your current server.
5. Select Server Roles
    - Pick **Active Directory Domain Services**.
6. Select Features:
    - Pick Service you need or just click next for now.
    - There will be a pop up. Click **Add Feature**.
7. Confirmation Installation:
    - Make sure to **Checked "Restart the destination server automatically if required"**. 
    - Click **Install**.
    - Wait a few minute for the installation to complete.
---

## Step 4: Promote the Server to a Domain Controller
1. Promote to Domain Controller:
    - Click on Flag icon in **Server Manager**.
    - Click the **Promote this server to a domain controller**.
    - The AD DS Configuration Wizard should pop up.
2. Deployment Configuration:
    - Choose **Add a new forest** option
    - Enter **Root domain name** (e.g, `myserver.local`)
    - And click **Next**
3. Domain Controller Options:
    - Ensure to check **Domain Name System (DNS) Server**.
    - Enter **Directory Services Restore Mode (DSRM) password**.
    - Click **Next**.
4. DNS Option:
    - There should be a warining that can be ignore.
5. Additional Option:
    - The **NetBios domain name** should be automatically generated.
6. Paths:
    - Specify these location if need or leave it to default.
7. Review Option
    - Review your configuration
    - Click **Next** will start the prerequisite check.
8. Prerequisite Check:
    - Click **Install** and the Server will restart when installation is completed.
---

## Step 5: Verify the AD DS Installation
1. Server Manager
    - Once the Sever is initallized you should see an option **AD DS** in the left menu.
---

## Conclusion
Now **Active Directory Domain Service**s is up and running. The server is now a **Domain Controller** capable of manage users, groups, permissions and security poliicies in your network.