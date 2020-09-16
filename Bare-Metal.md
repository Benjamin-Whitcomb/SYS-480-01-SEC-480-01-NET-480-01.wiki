# 9/15/12

## Mount esxi iso and install esxi.

### How to access your server

To do this, connect to your supermicro using your ip or hostname and login with the credentials assigned (for this class) to you or that you configured on installation.

![image](https://user-images.githubusercontent.com/47860616/93371948-2a915c00-f821-11ea-9040-8dd6c905a54a.png)

### Mounting the iso

Make your way to the 'virtual media' and 'cd-rom image' section and point the server to the esxi iso. In this case it is pointing to an iso stored on a share used by cyber.local.

![image](https://user-images.githubusercontent.com/47860616/93372172-83f98b00-f821-11ea-9b3f-547c36ef8262.png)

Click mount, and device 1 should change from "no device" and look like what is pictured below

![image](https://user-images.githubusercontent.com/47860616/93372513-fcf8e280-f821-11ea-87e3-ecc207f8951d.png)

### Installation

Now that we have mounted the iso, we can install esxi. To do this, we will use the built in html5 remote terminal.

![image](https://user-images.githubusercontent.com/47860616/93372712-434e4180-f822-11ea-848b-edb9cdaddaa3.png)

Launch the console, and restart the system. When prompted, mash F11 to enter the boot menu and boot from your newly mounted iso. Follow the installation prompts until you reach this page.

![image](https://user-images.githubusercontent.com/47860616/93372965-a6d86f00-f822-11ea-8bdc-02e818eb5546.png)

Once here, you can do minor configuration by pressing F2.
![image](https://user-images.githubusercontent.com/47860616/93373072-d1c2c300-f822-11ea-81ee-b24a2f5d3978.png)

Use this to configure your networking, change the hostname, and restart the network.

You should now be able to manage esxi directly via the hostname you set, or the ip address you chose. (I set mine to super2)

![image](https://user-images.githubusercontent.com/47860616/93373283-236b4d80-f823-11ea-9237-0edb83946184.png)

# 9/16/20

## ESXI Config

For now all we are going to do is set up our datastores. Add and configure your datastores based on how many disks you have and name them appropriately. (it is important to mention which server each datastore is tied to if you plan on adding more servers to esxi in the future.)  

![image](https://user-images.githubusercontent.com/47860616/93373414-4bf34780-f823-11ea-8a50-bd5f1c41e641.png)

## ISOs, vSwitch, and VM configuration

Open your main storage datastore (datastore 2 in my case, datastore1 is mostly being used for the os at this point) and click datastore browser

![image](https://user-images.githubusercontent.com/47860616/93374087-37637f00-f824-11ea-8fe6-884c631c246b.png)

Here, we will create a new directory named isos

![image](https://user-images.githubusercontent.com/47860616/93374280-7d204780-f824-11ea-951f-1eeefe3116a0.png)

Once created, click upload and navigate to your isos. Again I will be grabbing one from the cyber.local share

![image](https://user-images.githubusercontent.com/47860616/93375400-1ac84680-f826-11ea-9c3b-7dc1d54cc992.png)

For now all we need is our firewall os (vyos) and a host os (xubuntu).


## Virtual Machines! (and vSwitches)

Now that we have our isos uploaded, lets use them.

### vSwitches

We need to make two new vSwitches, one for the vWAN and one for the vLAN.

Go to the networking tab > Virtual Switches.

Here, create two new vSwitches named LAN and WAN.

We dont want any uplinks, so click the x to remove the default one.

![image](https://user-images.githubusercontent.com/47860616/93376860-3b919b80-f828-11ea-82b4-79f84a4b1e64.png)

Once these are created we need to create and connect some new port groups as well.
Simply create a new port group for each new vSwitch, and tie them together.

![image](https://user-images.githubusercontent.com/47860616/93377129-9fb45f80-f828-11ea-87e9-b7ef5ff389d1.png)

Port groups should look like this

![image](https://user-images.githubusercontent.com/47860616/93377218-bbb80100-f828-11ea-81cc-503311e4d0bc.png)

### VMs

Under the Virtual Machines tab, click Create/Register VM and choose create a new vm.

We will do our firewall first, so choose an appropriate name.
We will choose esxi 6.5 for compatibility, and our version of vyos is based on debian 10, getting this wrong will throw errors, which are annoying but probably wont break the system. Still good to get it right however. 

![image](https://user-images.githubusercontent.com/47860616/93378076-e9ea1080-f829-11ea-91e4-944179669183.png)

Use the second datastore you created earlier.

![image](https://user-images.githubusercontent.com/47860616/93378252-2c135200-f82a-11ea-9a4b-d803d0b95724.png)

The defaults are way too high for our purposes so lower the memory, and disk usage to about half the defaults. I went with 1024mb of memory and 8GB of hard disk space. **Be sure to expand the hard disk drop down and select Thin provisioned, this will save considerable hard disk space and speed up any cloning you need to do**

![image](https://user-images.githubusercontent.com/47860616/93378639-ba87d380-f82a-11ea-9b5d-ef73b909009c.png)

Now add two new network adapters and make sure your adapters look similar to this.

![image](https://user-images.githubusercontent.com/47860616/93378823-fa4ebb00-f82a-11ea-8afd-f2d6f03b36a2.png)

Chose datastore ISO file for the CD/DVD drive and find your vyos iso we recently downloaded.

![image](https://user-images.githubusercontent.com/47860616/93378991-2ff3a400-f82b-11ea-9672-14ac5ba17ca9.png)

Double Check your settings and click next > finish.

Now spin up your vm and install vyos.

## vyos snapshot config 

login to your new VM. 
Vyos defaults
login:    vyos
password: vyos

You now need to install the image. Type install image and type yes to continue, follow the prompts to install (defaults should work, choose a good password as well.)

You will need to reboot manually after install using 'reboot'

### Removing MAC addresses for cloning

'Configure > sh int' to show interfaces and check for hw-id

![image](https://user-images.githubusercontent.com/47860616/93380304-0c315d80-f82d-11ea-9e92-8867177171f8.png)

We want to delete this hw-ids

**REMEMBER YOU MUST 'COMMIT' AND 'SAVE' AFTER MAKING CHANGES IN VYOS**

'delete interfaces ethernet eth(0-2) hw-id'

![image](https://user-images.githubusercontent.com/47860616/93380529-51ee2600-f82d-11ea-92f7-c1312e0e0f39.png)

also set eth0 to use dhcp

'set int eth eth0 address dhcp'

commit

save

'sh int'should look like this.

![image](https://user-images.githubusercontent.com/47860616/93380862-d0e35e80-f82d-11ea-88b8-607c81060b86.png)

Now we want to power this VM off ungracefully to avoid new hw-ids being set automatically. 

![image](https://user-images.githubusercontent.com/47860616/93380971-fec8a300-f82d-11ea-96d8-c27470569866.png)

Once Powered off, take a snapshot and name it base.

This time when we power back on we should pick up an IP. Double check with 'sh int'

![image](https://user-images.githubusercontent.com/47860616/93381529-ce353900-f82e-11ea-803a-af96361bd5f0.png)

## basic vyos config

Now we need to do a few things

###  Delete eth2

Power off the VM 'sudo shutdown now' and remove it through edit settings tab in esxi and power back on.

![image](https://user-images.githubusercontent.com/47860616/93381959-67fce600-f82f-11ea-8626-97476f383691.png)

enter configure mode

'configure' after login

### Configure Interfaces

**'Set interfaces ethernet [interface] description ["description"]'**

Sets the description of interface

eth0: vyos gateway/vm

eth1: vyos-480-wan

**'Set interfaces ethernet [interface] address [IP Address/subnet]'**

Set the ip address of the specific interface

eth0: 192.168.3.42 (IP of vyos on existing network)

eth1: 10.0.17.2 (to be gateway of virtual network)

**'Delete interfaces ethernet [interface] address dhcp'**

Remove dhcp from the interface

only needed on eth0 because we added it earlier.

### Set System Gateway

**'set protocols static route 0.0.0.0/0 next-hop [Gateway] distance [1]'***

Setting the gateway address

ex: 192.168.3.250 (gateway of already existing network)

### Set System DNS servers

**'Set system name-server [address]'**

Setting the dns server address

ex: 192.168.4.4, 192.168.4.5 (your local dns servers)

### Create NAT source rules

**'Set nat source rule [any number] description ["description"]'**

Giving description to the rule. Can be any number, unique to the box, not to network.
  
ex: 1 and NATfromWAN 

**'Set nat source rule [any number] outbound-interface [interface]'**

This is usually the interface that holds the gateway of the network/subnet

ex: 1 and eth0

**'Set nat source rule [any number] source address [ip address range of the subnet]'**

Sets the source address of the subnet that is trying to get out or will be NATed

ex: 10.0.17.0/24

**'Set nat source rule [any number] translation address masquerade'**

This is the nat part. 

ex: 1

### Listen for DNS on WAN 

**'Set service dns forwarding allow-from [internal network address]'**

Dns forwarding to the specific interface

ex: 10.0.17.0/24

**'Set service dns forwardind listen-address [Gateway of internal network]'**

ex: 10.0.17.2

Your Vyos should be all set now, time for ubuntu

## Xubuntu

Now we need to create a new VM for ubuntu using similar settings to these. Again use skinny partitions.

![image](https://user-images.githubusercontent.com/47860616/93390649-0727da80-f83c-11ea-830c-5b1861271382.png)

Install with defaults and reboot.

Update your OS if you need to.

### Snapshot prep

install git

git clone as user (not root) in user home directory

https://github.com/gmcyber/480share

execute ubuntu-sealer as root. Remove cloned directory, and shutdown.

Once your VM is shutdown you can take a snapshot and use that to dupelicate your VM in the future.

### OS Config

Before restarting, make sure to change the network adapter to 480-WAN.

All we need to do at this point is network configuration.

Top right

click > network > edit connections > ethernet > wired connection 1 > click the gear in the bottom left.

From here navigate to the ipv4 section and set the addresses as such, customized to your environment.

![image](https://user-images.githubusercontent.com/47860616/93396921-84584d00-f846-11ea-94be-3ed38e3be0a8.png)

Now you should be able to reach the internet.




 




 
 









































