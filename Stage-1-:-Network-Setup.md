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


#### Reboot the firewall.
From the same admin menu in the upper right of the GUI, reboot the firewall.
![alt-text](https://raw.githubusercontent.com/Gh0stSlayer/NTT-LAB/341a53a42262537356b1af1752224ef79de4d909/firewall%20gui4.png)
