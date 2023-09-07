# Stage1 : Network Setup
In Stage1 you will build out the network infrastructure for the small business environment.
The client requested a LAN, Guest, and DMZ network.
Your group will build these networks on a FortiNet firewall (a FortiGate).
## Stage Overview:
Add new devices to the lab workspace, and link them up.
Configure the LAN network on the firewall through the CLI over the console interface.
Add a Win10 workstation to the LAN network.
Connect to the firewall GUI from the Win10 workstation.
Complete the network setup through the firewall GUI.
## Lab workspace:
During this stage you will add a FortiNet firewall, two Ethernet switches, and a Win10 workstation to the lab workspace.

## Step 1 : Network Setup
### Configure the LAN network

### Instructions:
Start the firewall in GNS3, and then double click it to connect through the console interface.
The first time you start the firewall it will take a minute or two to setup.
Once setup is complete, you will see the login screen.
Note: You may have to tap enter to get the console screen to refresh.

![alt text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/Stage1.drawio.png?raw=true)

## Login to the console:
```
  username = admin
  password = none, just hit enter
```
## Create a new password:
```
  Passw0rd!
```
## Configure the LAN interface:
Refer to FortiNet Cookbook: [Configure an interface in the CLI](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/574723/interface-settings).

On a physical firewall the LAN interface is usually preconfigured. On a virtualized firewall you usually have to manually configure it. Once the LAN interface has been configured you will be able to access the firewall GUI from a device on the LAN.

Per the clients request you will configure 10.128.0.0/24 as the LAN network.
The LAN gateway will be 10.128.0.1/24.
The LAN interface is named port2 on the FortiGate firewall.
 ```
  conf sys int
      edit port2
          set allowaccess ping http https ssh
          set ip 10.128.0.1/24
      end
```

Verify the configuration is correct:
```
  show sys int port2
```

## Configure the DHCP server for the LAN interface:

Enable the DHCP sever on the LAN interface.
The firewall will perform DHCP services for devices on the LAN network.
Set the DHCP pool scope to 10.128.0.[100-199].

Note: There is no particular reason for the [100-199] range, it just sets boundaries to work within. In a production environment it is much easier to expand a DHCP range that in is to contract.
```
  conf sys dhcp server
      edit 1
          set default-gateway 10.128.0.1
          set netmask 255.255.255.0
          set interface port2
          config ip-range
              edit 1
                  set start-ip 10.128.0.100
                  set end-ip 10.128.0.199
              next
          end
      next
  end
```

Verify the configuration is correct:
```
  show sys dhcp server 1
```
## Step 2 : Add a Win10 workstation

### Instructions:
Refer to the GNS3 Guide [Starting and Stopping devices in the lab workspace](http://ntt-wiki.dvg.local/doku.php?id=starting-and-stopping-devices-in-the-lab-workspace).
Start the Win10 workstation in GNS3, and then double click it to connect through VNC.
The first time you start Win10 it will take a minute or two to setup.
Click-and-hold the background image and drag up to show the login prompt.

### Login with the default credentials:
Note: The username is already selected, you only need to enter the password.
Note: Close the OneDrive popup. You can ignore it, or disable it.
```
  username: IEUser
  password: Passw0rd!
```
### Check the network settings:
Refer to the Microsoft guide [Change TCP/IP settings](https://support.microsoft.com/en-us/windows/change-tcp-ip-settings-bd0a07af-15f5-cd6a-363f-ca2b6f391ace#WindowsVersion=Windows_10) for Windows 10.
Refer to the Microsoft guide [Troubleshoot problems on the DHCP client](https://docs.microsoft.com/en-us/windows-server/troubleshoot/troubleshoot-problems-on-dhcp-client).

Verify the Win10 workstation has leased a DHCP address from the LAN network.
```
  valid IP range: 10.128.0.[100-199]/24
  gateway: 10.128.0.1
  DHCP server: 10.128.0.1
```
![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/gns3-ntt-lab-stage1-instructions-add-win10-1.png?raw=true)
### Test network connectivity:
Ping remote destinations to test LAN, WAN, and DNS network connectivity.
```
  LAN - 10.128.0.1
  WAN - 8.8.8.8
  DNS - google.com
```
LAN access should work.
WAN and DNS should fail.
![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/gns3-ntt-lab-stage1-instructions-add-win10-2.png?raw=true)

## Step 3 : Connect to the firewall GUI

### Instructions:
Connect to the GUI
Open the web browser on the Win10 workstation and connect to the firewall GUI.
```
  http://10.128.0.1/
```  
![alt-text](https://raw.githubusercontent.com/Gh0stSlayer/NTT-LAB/341a53a42262537356b1af1752224ef79de4d909/firewall%20gui1.png)

Login with the credentials you used when you logged into the firewall CLI.
```
  admin
  Passw0rd!
```
Select “Later” on the FortiGate Setup prompt, and you will be directed to the Dashboard.
![alt-text](https://raw.githubusercontent.com/Gh0stSlayer/NTT-LAB/341a53a42262537356b1af1752224ef79de4d909/firewall%20gui2.png)



### Make system changes
 - Set the hostname and timezone.
 - Enable the NTP server service. This will allow LAN and DMZ devices to sync time with the firewall.
 - Set idle logout to 60 minutes. By default the GUI will auto logout after 5 minutes of inactivity, for the lab environment you should increase this to 60 minutes to avoid having to constantly log back into the GUI.
 - Enable auto file system check. This tells the firewall to run a system check during boot up. Enabling this prevents a nagging warning message that pops up during login after an unclean shutdown (powerloss/forced reboot/etc). Instead of sending a warning message, the firewall checks the system itself. In a production environment you might leave this disabled if you were concerned about peak performance for boot up.

Go to System > Settings.
Make the following changes:
```
  hostname = firewall
  timezone = GMT -6:00 Central Time (US & Canada)
  setup device as local NTP server = enabled
      list on interfaces = port2, port4
  idle timeout = 60
  auto file system check = enabled
```
Apply the changes.

### Backup the configuration
Click admin in the upper right corner of the GUI to take a backup of the firewall configuration.
Save the backup.
This will save to the Downloads folder on Win10.

Note: It's a best practice to take a backup of a config after making changes.
![alt-text](https://raw.githubusercontent.com/Gh0stSlayer/NTT-LAB/341a53a42262537356b1af1752224ef79de4d909/firewall%20gui3.png)


### Reboot the firewall.
From the same admin menu in the upper right of the GUI, reboot the firewall.
![alt-text](https://raw.githubusercontent.com/Gh0stSlayer/NTT-LAB/341a53a42262537356b1af1752224ef79de4d909/firewall%20gui4.png)

### Step 4 : Complete the network setup

#### Instructions:
Refer to the [FortiNet Cookbook](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/954635/getting-started) for FortiGate firewall documentation.
This is the last step in Stage1, and it's a long one.

 - Connect to the GUI
 - Backup the firewall Config
 - Configure network interfaces
   - port1 WAN
   - port2 LAN
   - port3 GUEST
   - port4 DMZ
 - Enable DNS
 - Configure the firewall system DNS
 - Configure Network DNS
   -LAN DNS
   - GUEST DNS
   - DMZ DNS
 - Create Service Objects
   - LAN services
   - DMZ services
 - Configure firewall Rules
   - LAN-to-WAN policy
   - DMZ-to-WAN policy
   - LAN-to-DMZ policy
   - DMZ-to-LAN policy
   - WAN-to-DMZ policy
 - Backup the firewall Config
### Connect to the GUI
Open the web browser on the Win10 workstation and connect to the firewall GUI.
```
  http://10.128.0.1/
```
### Backup the firewall Config
Backup the firewall config as described in the [Connect to the firewall GUI](http://ntt-wiki.dvg.local/doku.php?id=stage1-instructions-connect-to-fw-gui) instructions.
Note: It's a best practice to take a backup of a config before making changes.

### Configure network interfaces

Per the clients request you need to configure:

 - 10.128.0.0/24 as the LAN network
 - 10.128.99.0/24 as the GUEST network
 - 10.128.10.0/24 as the DMZ network
This will provide each network with 254 available addresses: X.X.X.[1-254]
The “dot 1 address” X.X.X.[1] will be the firewall's address for each interface.

Edit the network interfaces under: Network > Interfaces

#### port1 WAN
```
      edit port1
          alias = WAN
          role = WAN
      #APPLY-THE-CHANGES
```
Note: Alias is a “friendly name” or a “vanity name”.
Note: Role is a classification. Not all firewall vendors have this type of feature. On the FortiGate, changing the role affects the information available for editing on the interface screen.

#### port2 LAN
```
      edit port2
          alias = LAN
          role = LAN
          create address object matching subnet = enabled
          administrative access = https, http, ping, ssh
          dns server = same as interface IP
          expand advanced
              ntp server = local
      #APPLY-THE-CHANGES
```
Note: An address object is like a variable that holds information. Instead of referring to an IP address, you can name the address and then refer to it by name. This isn't similar to DNS though, this object is only present on the firewall config. In this case, “create address object” tells the firewall to automatically create an object for the LAN subnet. The firewall will name this object “port2 address”. You will use this object later when you setup firewall policies.

Note: Administrative access tells the firewall to listen for the selected services on this interface. For example, you are connected to the firewall over this interface using HTTP. If you disabled HTTP on this interface the firewall would stop responding when you reloaded the webpage, and you would lose access to the GUI. You would need to fix the config through the CLI to restore GUI access.

Note: DNS server “same as interface IP” tells the firewall to use this interface's IP address as the DNS server IP address when it hands out DHCP addresses to clients on this network. This setting doesn't create the DNS server though, you will create the DNS server in a future step.

Note: NTP server is the same as DNS server, but for NTP instead of DNS.

#### port3 GUEST
```
      edit port3
          alias = GUEST
          role = LAN
          ip/network mask = 10.128.99.1/24
          create address object matching subnet = enabled
          administrative access = ping, ssh
          dhcp server = enabled
          dns server = same as interface IP
          expand advanced
              ntp server = local
      #APPLY-THE-CHANGES
```
Note: DHCP server tells the firewall to run a DHCP server on this interface.

#### port4 DMZ
```
      edit port4
          alias = DMZ
          role = DMZ
          ip/network mask = 10.128.10.1/24
          create address object matching subnet = enabled
          administrative access = ping
      #APPLY-THE-CHANGES
```
#### Enable DNS
For some firewall vendors you must enable a feature before the settings for that feature show up in the GUI.
Enable DNS under: System > Feature Visibility
```
  dns database = enabled
  #APPLY-THE-CHANGES
```
#### Configure the firewall system DNS
Configure DNS settings under: Network > DNS
```
  dns servers = specify
  primary dns server = 8.8.8.8
  secondary dns server = 1.1.1.1
  #APPLY-THE-CHANGES
```
Note: This tells the firewall to use this DNS servers for it's own DNS requests.
Note: 8.8.8.8 (google) and 1.1.1.1 (cloudflare) are just [well-known public DNS servers](https://gist.github.com/mutin-sa/5dcbd35ee436eb629db7872581093bc5).

#### Configure Network DNS
In the “Configure network interfaces” section, you set the DNS server for each network, as that interface's IP.
```
dns server = same as interface IP
```
In this section, you will create the DNS server for each interface.

Configure Network DNS settings under: Network > DNS Servers

#### LAN DNS
```
  Create New
  interface = LAN(port2)
  mode = recursive
  #APPLY-THE-CHANGES
```
#### GUEST DNS
```
  Create New
  interface = GUEST(port3)
  mode = recursive
  #APPLY-THE-CHANGES
```
#### DMZ DNS
```
  Create New
  interface = DMZ(port4)
  mode = recursive
  #APPLY-THE-CHANGES
```
Note:[Recursive vs Iterative DNS Server](https://www.youtube.com/watch?v=W3wXkHAv3qo&t=52s) primer.

#### Create Service Objects
Configure Service Objects under: Policy & Objects > Services

Note: Address objects were covered in the “Configure network interfaces” section. A Service Object is the same as an address object, but it refers to a service instead. You will use these objects later when you setup firewall policies.
#### LAN services
```
  Create New > Service Group
  name = LAN-services-group
  members = ALL_ICMP, NTP, RDP, SSH, Web Access, Windows AD
```
Note: These members are pre-built service objects, but you could create custom service objects as well. Service objects map to protocol+port for example HTTP is TCP+80. Most firewall vendors have a feature similar to this.

#### DMZ services
```
  Create New > Service Group
  name = DMZ-services-group
  members = ALL_ICMP, FTP, RDP, SSH, Web Access
```
#### Configure firewall Rules
Configure firewall rules under: Policy & Objects > IPv4 Policy

Firewalls evaluate traffic by matching the information in the traffic to a firewall rule. The firewall evaluates the rules in numeric order, starting at the lowest number rule, continuing until a match is found, up to the highest numbered rule, or if no matching rule is found, the traffic will hit the default rule.

Firewalls come in two flavors: [Default Allow-All](https://www.reddit.com/r/meraki/comments/4oiagk/mx_firewall_default_rule/) or [Default Deny-All](https://docs.netgate.com/pfsense/en/latest/firewall/best-practices.html#:~:text=A%20default%20deny%20strategy%20for,built%20into%20pfSense%C2%AE%20software.)

For a default allow-all firewall, like Meraki, you create firewall rules to block specific traffic. All other traffic is allowed.
For a default deny-all firewall, like the FortiGate, you create firewall rules to allow specific traffic. All other traffic is denied.
Note: The default policies above are referring to outbound traffic. All vendors are default deny-all for inbound traffic.

For the FortiGate, all traffic is blocked by default. You need to create firewall rules to allow the traffic required to meet the client's request.

Refer to the [FortiNet Cookbook](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/705240/firewall-policy-parameters) for firewall policy parameters.

#### LAN-to-WAN policy
```
  Create New
  name = LAN-to-WAN
  incoming interface = LAN
  outgoing interface = WAN
  source = port2 address
  destination = all
  service = all
  NAT = enabled
  #APPLY-THE-CHANGES
```  
Note: NAT is enabled for outbound traffic.

#### DMZ-to-WAN policy
```
  Create New
  name = DMZ-to-WAN
  incoming interface = DMZ
  outgoing interface = WAN
  source = port4 address
  destination = all
  service = all
  NAT = enabled
  #APPLY-THE-CHANGES
```
Note: NAT is enabled for outbound traffic.

#### LAN-to-DMZ policy
```
  Create New
  name = LAN-to-DMZ
  incoming interface = LAN
  outgoing interface = DMZ
  source = port2 address
  destination = port4 address
  service = DMZ-services-group
  NAT = disabled
  #APPLY-THE-CHANGES
```
Note: The service group that was created earlier. Instead of individually adding ALL_ICMP, NTP, RDP, SSH, Web Access, Windows AD, it's much easier to just add the service group; and the service group can be edited and updated without needing to make changes to the firewall rule.
Note: NAT is disabled for local traffic.

#### DMZ-to-LAN policy
```
  Create New
  name = DMZ-to-LAN
  incoming interface = DMZ
  outgoing interface = LAN
  source = port4 address
  destination = port2 address
  service = LAN-services-group
  NAT = disabled
  #APPLY-THE-CHANGES
```
Note: NAT is disabled for local traffic.

#### WAN-to-DMZ policy
```
  Create New
  name = WAN-to-DMZ
  incoming interface = WAN
  outgoing interface = DMZ
  source = all
  destination = port4 address
  service = DMZ-services-group
  NAT = disabled
  #APPLY-THE-CHANGES
```
Note: NAT is disabled for inbound traffic.

#### Backup the firewall Config

Backup the firewall config as described in the [Connect to the firewall GUI](http://ntt-wiki.dvg.local/doku.php?id=stage1-instructions-connect-to-fw-gui) instructions.
Note: It's a best practice to take a backup of a config after making changes.
