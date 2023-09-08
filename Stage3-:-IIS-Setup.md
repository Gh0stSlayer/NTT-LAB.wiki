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