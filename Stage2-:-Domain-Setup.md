In Stage2 you will build Windows domain for the small business environment.
The client has requested the domain name be: widgets.localdomain
Your group will build the domain on Windows Server 2012r2.
#### Stage Overview:
1. Add new devices to the lab workspace, and link them up.
2. Prepare a Win2012r2 server for the “Active Directory Domain Services” server role.
3. Install the “Active Directory Domain Services” server role.
4. Create new AD user accounts.
5. Prepare Win10 to join the domain.
6. Join Win10 to the widgets.localdomain domain.
7. Set the desktop background on win10 with group policy from the dc.
#### Lab workspace:
During this stage you will add a Win2012r2 server to the lab workspace.

## Step 1 : Prepare a Win2012r2 server

#### Instructions:
Refer to the GNS3 Guide [Starting and Stopping devices in the lab workspace](http://ntt-wiki.dvg.local/doku.php?id=starting-and-stopping-devices-in-the-lab-workspace).

Start the Win2012r2 server in GNS3, and then double click it to connect through VNC.
The first time you start Win2012r2 it will take a minute or two to setup.
Once setup is complete, you will see a prompt to select keyboard layout.
Click NEXT then I accept on the license agreement.
Create a password:
```
  Passw0rd!
```  
Login:
Use the “Send Crtl+Alt+Del” macro to login.
```
  username: administrator
  password: Passw0rd!
```
![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_1.png?raw=true)

#### Set a static IP address:
Refer to the Microsoft guide [How to change the IP address of a network adapter](https://docs.microsoft.com/en-us/troubleshoot/windows-server/networking/change-ip-address-network-adapter).
```
  ip address: 10.128.0.10
  subnet mask: 255.255.255.0
  default gateway: 10.128.0.1
  
  DNS1: 127.0.0.1
  DNS2: 10.128.0.1
```  
![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_2.png?raw=true)
![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_3.png?raw=true)
![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_4.png?raw=true)

#### Test network connectivity:
Ping remote destinations to test LAN, WAN, and DNS network connectivity.
```
  LAN - 10.128.0.1
  WAN - 8.8.8.8
  DNS - google.com
```
All 3 should work.
#### Configure NTP:
Refer to the Microsoft guide [Windows Time service tools and settings](https://docs.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings).
Set timezone and sync with the LAN interface IP on the firewall.
```
  10.128.0.1
```
Note: At the end of the instructions when you click “Update now”, it will take several (3-5) attempts before it syncs successfully.

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_5.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_6.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_7.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_8.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_9.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_10.png?raw=true)

#### Change the hostname:
Change the hostname to “dc”. This is short for domain controller.

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win_ser_1_11.png?raw=true)

After you click change, set the name to “dc” on the next screen, and then reboot the server.

## Step 2 : Install Active Directory

#### Instructions:

Refer to the Microsoft guide [Building Your First Domain Controller on 2012 R2](https://social.technet.microsoft.com/wiki/contents/articles/22622.building-your-first-domain-controller-on-2012-r2.aspx).

A note from your senior engineer:

> Sorry team, I didn't have time to write up a custom guide to install the AD service. I've attached the official guide from Microsoft. I trust you can follow it. Just remember, you've already set the hostname, the static IP, DNS entries, and synced NTP. If sections of the guide touch on those topics, ignore those sections. Also remember, our client wants their domain to be named widgets.localdomain. Let me know when you've finished, and I'll come check your work. –SE

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/AD-1.png?raw=true)

## Step 3 : Create new AD users

#### Instructions:
A note from your senior engineer:

> Hey Team,
>
> We'll need to manage this environment in the future, so go ahead and create a domain user account and a domain admin account for each member of your team (including me, set my password to Passw0rd!). In a Windows Domain environment policies are applied based on user information, so it's important that we have a regular user account to troubleshoot user issues.
>
> Use this format for the accounts:
>
> example user: Ashley Williams
> user account: u-awilliams
> admin account: a-awilliams
>
> Once you've created the accounts, add the admin accounts to the “domain admins” security group.
>
> Login with your accounts and make sure they work, and let me know when you are ready for me to login with my accounts.
>
> –SE

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ADuser-1.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ADuser-2.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ADuser-3.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ADuser-4.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ADuser-5.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ADuser-6.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ADuser-7.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ADuser-8.png?raw=true)

## Step 4 : Prepare Win10 to join the domain

#### Instructions:
A note from your senior engineer:

> Team,
>
> We need to join the Win10 workstation to the domain. Go ahead and get the workstation prepared first.
>
> Change the hostname to win10, then reboot.
> Change the primary DNS server to the IP for the DC.
> Set NTP to sync with dc.widgets.localdomain
>
> –SE
Note: Login to Win10 with the default account: IEUser/Passw0rd!

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win10dom-1.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win10dom-2.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win10dom-4.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/win10dom-5.png?raw=true)

## Step 5 : Join Win10 to the widgets.localdomain domain

#### Instructions:
Refer to the Microsoft guide [Join a Computer to a Domain](https://docs.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/join-a-computer-to-a-domain).

Join win10 to the domain with your domain admin account, and then login with your domain user account.

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/join-1.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/join-2.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/join-3.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/join-4.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/join-5.png?raw=true)

## Step 6 : Set the desktop background with GPO

#### Instructions:

Refer to the guide [Deploy Desktop Background Wallpaper using Group Policy](https://www.prajwaldesai.com/deploy-desktop-background-wallpaper-using-group-policy/).

A note from your senior engineer:

> Lets set a background for domain user accounts.
>
> –SE

##### Edit the Default Domain Policy
On the dc, login and open the Group Policy Management Console, edit the Default Domain Policy.

Set the desktop image to:

```
  c:\windows\web\wallpaper\windows\img0.jpg
```
Close the Group Policy Management Editor when you are done.

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/background-1.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/background-2.png?raw=true)
 
##### Check the background on win10
Logout of win10, and then log back in. The background should be updated.
Note: You can use gpupdate and gpresult to troubleshoot GPO issues.

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/background-3.png?raw=true)