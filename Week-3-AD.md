# Week 3 AD

## Getting started

We are going to be creating a base image for a windows10 AD server.

As with any new VM, we need to upload our iso from the share

![image](https://user-images.githubusercontent.com/47860616/94051221-3ba01700-fda5-11ea-8e53-c3ca0fea9d6f.png)

For more detail on this process see week 1: [Bare Metal ISOs](https://github.com/Benjamin-Whitcomb/SYS-480-01-SEC-480-01-NET-480-01/wiki/Bare-Metal#isos-vswitch-and-vm-configuration)

Create a new vm using the ISO. Again refer to [Bare-Metal VMs](https://github.com/Benjamin-Whitcomb/SYS-480-01-SEC-480-01-NET-480-01/wiki/Bare-Metal#vms)

### Install and base image setup 

Install windows as normal, following the prompts until you reach the admin password prompt.

Here, we need to press CTRL + SHIFT + F3 (You may need to use the on screen keyboard to make this work)

You should see this if it works.

![image](https://user-images.githubusercontent.com/47860616/94054088-27f6af80-fda9-11ea-8246-3a3334a0230e.png)

(Its rebooting)

You should now be in sysprep mode with this box on your screen.

![image](https://user-images.githubusercontent.com/47860616/94054236-67bd9700-fda9-11ea-99d4-51a7d183b768.png)

Dont mind this for now, use power shell to enter sconfig mode with command 'sconfig'

![image](https://user-images.githubusercontent.com/47860616/94054414-a2bfca80-fda9-11ea-9611-ae8b408c96b7.png)

Use this menu to change the Time Zone, change updates to manual, and install all updates. This will take some time.

### Making a user 

Now that everything is updated, we need to create a deployer user through powershell

The commands for this are as follows:

$Password = Read-Host -AsSecureString

(enter your password)

'New-LocalUser -Name "deployer" -Password [password]'

to add new user to admin group

Add-LocalGroupMember -Group "Administrators" -Member "deployer"

### SSH

Now we want to setup ssh access.

install ssh with this command

![image](https://user-images.githubusercontent.com/47860616/94066053-ee7a7000-fdb9-11ea-91a1-bfcd88e8e871.png)

![image](https://user-images.githubusercontent.com/47860616/94065789-917eba00-fdb9-11ea-8e0e-65b531d4fb0d.png)

Use these three commands to start, enable on startup, and enable user credentials to be accepted through the command line.

Use this command to make powershell the default for ssh connections

![image](https://user-images.githubusercontent.com/47860616/94066877-13231780-fdbb-11ea-93e5-e27273116a3a.png)

### Final cleanup

Now we just want to use the disk cleanup tool, check everything and let it run.

![image](https://user-images.githubusercontent.com/47860616/94067297-a9573d80-fdbb-11ea-8790-9db436ad1556.png)

You may have some system restore and shadow copies to remove so double check that in the disck cleanup tool.

Finally we are going to generalize the system and shutdown. In the box we didnt touch do as shown and hit ok.

![image](https://user-images.githubusercontent.com/47860616/94067446-ddcaf980-fdbb-11ea-85a3-eef3825249cb.png)

If you get this

![image](https://user-images.githubusercontent.com/47860616/94067592-1cf94a80-fdbc-11ea-8862-d5a802c85a84.png)

Reboot and try the same thing again.

Once the system shuts down, make sure to unmount any remote ISOs and create a snapshot of the system similar to how we made snapshots in the past

### Actual AD

We are going to be doing most of our config through ssh however we need to get the system on the network first.

Change the network adapter to WAN and spin it up.

Once logged in, change the network settings as such.

![image](https://user-images.githubusercontent.com/47860616/94070960-1b7e5100-fdc1-11ea-89f5-65834ae58ca3.png)

From this point forward we can use ssh from our xubuntu VM.

Use the command 'ssh administrator@10.0.17.4' and enter your password.

once logged into your ssh session we will start setting up Active Directory proper.

### Setting NTP servers

stop the time service with 'net stop w32time'

w32tm /config /syncfromflags:manual /manualpeerlist:"0.us.pool.ntp.org,1.us.pool.ntp.org,2.us.pool.ntp.org,3.us.pool.ntp.org"

### DHCP

**Install-WindowsFeature DHCP -IncludeManagementTools**

create dhcp security groups

**netsh dhcp add securitygroups**

Then restart the dhcp server with

restart-service dhcpserver

create a new dhcp scope

![image](https://user-images.githubusercontent.com/47860616/94085369-e3353d80-fdd5-11ea-98a5-0ba1bf19c32c.png)

Set the router and dns server for the new scope

![image](https://user-images.githubusercontent.com/47860616/94085540-69518400-fdd6-11ea-8f14-4eb5a9326011.png)

### Adding DNS records

we need to create a reverse lookup zone for the forest we made earlier.

Add-DnsServerPrimaryZone -NetworkID "10.1.0.0/24" -ReplicationScope "Forest"

then add the A record

![image](https://user-images.githubusercontent.com/47860616/94085811-1deba580-fdd7-11ea-925b-8ac0b2f48d2a.png)





