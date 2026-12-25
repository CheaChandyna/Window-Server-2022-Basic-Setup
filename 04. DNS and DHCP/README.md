# How to Set Up DNS and DHCP

The DNS and DHCP server should normally use a static IP address.

## Part 1: Install DNS and DHCP

### Step 1: Add Roles and Features
1. Open **Server Manager**
2. Click **Manage** -> **Add Roles and Features**
3. Select **Role-based or feature-based installation**
4. Select your server
5. Check:
    - **DNS Server**
    - **DHCP Server**
6. Click **Next** for the features
7. Confirm the installation
8. Click **Install**

## Part 2: Configure DNS

### Step 1: Open DNS Manager
1. Open **Server Manager**
2. Click **Tools**
3. Select **DNS**

### Step 2: Check the Forward Lookup Zone
1. In **DNS Manager**, expand the server name
2. Expand **Forward Lookup Zones**
3. Check that the domain zone exists, (e.g `myserver.local`)

If the zone does not exist:
4. Right click **Forward Lookup Zones**
5. Select **New Zone**
    - Choose **Primary zone**
    - Enter the domain name, for example `myserver.local`
    - Leave the remaining options at their defaults 
    - Click **Finish**

### Step 3: Create a DNS Host Record
1. Expan the **forward Lookup Zone** pane
2. Right click domain zone (e.g `myserver.local`)
    - Select **New Host (A or AAAA)**
    - Enter the host name 
    - Enter the IP address (e.g, `192.168.1.120`)
    - Check **Create associated pointer (PTR) record** if a reverse lookup zone exists
    - Click **Add Host**

### Step 4: Create a Reverse Lookup Zone
1. Right click **Reverse Lookup Zones**
    - Select **New Zone**
    - Choose **Primary zone**
    - Select **IPv4 Reverse Lookup Zone**
    - Enter the network ID, (e.g, `192.168.1`)
    - Click **Finish**

### Step 5: Verify DNS
On a client computer, open **Command Prompt** and run:
```text
nslookup myserver.local
nslookup <server-ip-address>
```

The commands should return the correct server name and IP address.

## Part 3: Configure DHCP

### Step 1: Open the DHCP Console
1. In **Server Manager**, Click **Tools**
2. Select **DHCP**

### Step 2: Complete DHCP Post-Install Configuration
1. In **Server Manager**, click the notification flag
2. Select **Complete DHCP configuration**
3. Continue through the wizard
4. Use a domain administrator account if requested

### Step 3: Create an IPv4 Scope
1. Expand the server name
2. Right click **IPv4**
    - Select **New Scope**
    - Enter a scope name
    - Enter the starting IP address and ending IP address
    - Enter the subnet mask
    - Add excluded IP addresses if needed
    - Set the lease duration
    - Choose **Yes, I want to activate this scope now**
    - Click **Finish**

Example range:
- Starting IP: `192.168.1.160`
- Ending IP: `192.168.1.190`
- Subnet mask: `255.255.255.0`
- Lease duration: `8 days`

Do not include the Domain Controller, router, printer, or server addresses in the automatic range.

A reservation gives one device the same IP address each time.

### Step 4: Verify DHCP
On a client computer:
1. Open **Command Prompt**
2. Run:
   ```text
   ipconfig /renew
   ipconfig /all
   ```
3. Check that the client received:
    - An IP address from the DHCP scope
    - The correct default gateway
    - The Domain Controller IP address as the DNS server