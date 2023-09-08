In Stage3 you will build a IIS webserver on a win2012r2 server, and join the server to the domain.

The client has requested the server name be: iis.widgets.localdomain

### Stage Overview:

1. Prepare a Win2012r2 server to join the domain.
2. Install the “Internet Information Services” server role.
3. Add a test webpage, and verify access over the LAN network.

### Lab workspace:

During this stage you will add a Win2012r2 server to the lab workspace.

## Step 1 : Prepare a Win2012r2 server

### Instructions:
Refer to the GNS3 Guide [Starting and Stopping devices in the lab workspace](http://ntt-wiki.dvg.local/doku.php?id=starting-and-stopping-devices-in-the-lab-workspace).

A note from your senior engineer:

> Team, Setup a win2012r2 server, just like you did for the DC. Give it 10.128.0.80 as a static IP. Set the dc IP as primary DNS, and the firewall LAN IP as secondary DNS. Sync NTP with dc.widgets.localdomain. Change the hostname to iis. After all that is done, go ahead and join the server to the widgets domain.
>
> –SE

#### Prep Info:
```
  hostname: iis
```
```
  ip address: 10.128.0.80
  subnet mask: 255.255.255.0
  default gateway: 10.128.0.1
  
  DNS1: 10.128.0.10
  DNS2: 10.128.0.1
```
```
  NTP sync with: dc.widgets.localdomain
```
```
  After all of the above, join to the widgets domain.
```

## Step 2 : Install the IIS role

### Instructions:
Refer to the Microsoft guide [Install IIS 8.5 for the first time in the Server Manager](https://docs.microsoft.com/en-us/iis/install/installing-iis-85/installing-iis-85-on-windows-server-2012-r2#install-iis-85-for-the-first-time-in-the-server-manager).

A note from your senior engineer:

> The IIS setup guide is pretty straight forward, so you shouldn't have any trouble with the setup, but you may have some trouble verifying the site is working. Internet Explorer, particularly on server, tried very hard to prevent you from doing things you want to do. Like for example, blocking access to a webserver you just built.
>
> After you've setup IIS, open Internet Explorer and add http://localhost/ to the Trusted Sites list. You should be able to verify the site is working after that.
>
> –SE

![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/iis.png?raw=true)

## Step 3 : Setup a test webpage on IIS

### Instructions:

A note from your senior engineer:

> Go ahead and create a test webpage on IIS and make sure you can access it through the browser on the win10 workstation.
>
> –SE

#### Create the HTML file

Open notepad and add the following text:
```
  <html>
  <head>
  <title> IIS test validation website</title>
  </head>
  <body>
  <p>test website validation completed</p>
  </body>
  </html>
```
Save the file to your documents folder:

```
  filename: test.html
```

Copy the file from your documents folder to:

```
  c:\inetpub\wwwroot\test.html
```

Test in the local browser on IIS.

```
  http://localhost/test.html
```  
![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/webiis-1.png?raw=true)

Then test from the win10 workstation:

  http://iis.widgets.localdomain/test.html
  
![alt-text](https://github.com/Gh0stSlayer/NTT-LAB/blob/main/webiis-2.png?raw=true)