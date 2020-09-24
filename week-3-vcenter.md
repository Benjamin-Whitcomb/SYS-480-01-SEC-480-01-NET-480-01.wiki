# vCenter

we are now going to install vcenter.

As usual, pull down your vcenter VCSA all iso from you storage location. foster synology for us.

instead of creating a VM like we usually do however, we need to power our xubuntu machine off, and mount the new iso to that OS.

![image](https://user-images.githubusercontent.com/47860616/94094278-1636fb80-fded-11ea-8eaa-e344d46ca8e9.png)

browse to your new iso, and connect it before powering the machine back on.

once powered on, you should see this on your desktop

![image](https://user-images.githubusercontent.com/47860616/94094364-4ed6d500-fded-11ea-87dc-6a8b417d1969.png)

Open the new media and navigate here and run the installer

![image](https://user-images.githubusercontent.com/47860616/94094410-6c0ba380-fded-11ea-9923-49548bf7be8d.png)

Follow defaults on the installer, and fill out the required information. Be sure the FQDN matches your DNS record made in the previous milestone.

Double check settings and finish.

Click continue when the install finishes.

You can point the time settings to an ntp server as such

![image](https://user-images.githubusercontent.com/47860616/94094757-4a5eec00-fdee-11ea-8e53-95c21873fdac.png)

We arent going to join our domain yet, so use vsphere.local as the sso domain name and give it a password.

go through the rest of the setup and click finish, and let it install. This takes time.

Once the install is finished. Copy and paste the address given at the end into you xubuntu browser, and choose html5

Login as administrator@vpshere.local with the password you just made.

Once logged in, we are going to make a new datacenter

![image](https://user-images.githubusercontent.com/47860616/94096086-34065f80-fdf1-11ea-9123-7ec84cdf11f5.png)

we will name it 480-ben 

Then, within the datacenter, we need to add a host.

Point it to your esxi server

![image](https://user-images.githubusercontent.com/47860616/94096248-9c554100-fdf1-11ea-8976-d51ae58a70fa.png)

Enter your username and password and keep the rest default.

finish and wait a few moments, and your host should show up with all your VMs attached.

![image](https://user-images.githubusercontent.com/47860616/94096510-43d27380-fdf2-11ea-97eb-9d64b32f8f7f.png)







