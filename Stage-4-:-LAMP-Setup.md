In Stage4 you will build a LAMP webserver on Ubuntu server on the DMZ network.
The client has requested the server name be: [www.widgets.localdomain](http://www.widgets.localdomain/)

### Stage Overview:
1. Prepare the Ubuntu server.
2. Install DokuWiki.
3. Configure DokuWiki.
4. Setup a VIP for the public side of the webserver on the firewall.
### Lab workspace:
During this stage you will add a Ubuntu server to the lab workspace.

## Step 1 : Prepare a Ubuntu server

### Instructions:
Refer to the GNS3 Guide [Starting and Stopping devices in the lab workspace](http://ntt-wiki.dvg.local/doku.php?id=starting-and-stopping-devices-in-the-lab-workspace).

### Start Ubuntu
Start Ubuntu and login with the default credentials:

```
  username = gns3
  password = gns3
```

Ubuntu doesn't have a network connection yet because it can't lease a DHCP address. There is no DHCP server for the DMZ network, so we'll need to set a static address.

### Configure the network settings

```
  ip = 10.128.10.80
  netmask = 255.255.255.0
  gateway = 10.128.10.1
  
  dns = 10.128.0.10,10.128.10.1
```
![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ubuntu-1.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ubuntu-2.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ubuntu-3.png?raw=true)


Update the hosts file
Open Terminal and change to root and edit the hosts file:

```
  127.0.0.1 localhost.localdomain localhost
  10.128.10.80 www.widgets.localdomain www
```

Note: The format here is IP FQDN HOSTNAME.

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ubuntu-4.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ubuntu-5.png?raw=true)

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ubuntu-6.png?raw=true)



#### Set hostname with hostnamectl

```
  hostnamectl set-hostname www
  hostnamectl
```

#### Update the packages on the server
```
  apt update -y
  apt upgrade -y
  apt dist-upgrade -y
  apt autoremove -y
  apt autoclean -y
  systemctl reboot
```

Note: The “apt upgrade -y” command will take a long time to complete, probably 30+ minutes.

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/ubuntu-7.png?raw=true)