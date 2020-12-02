### Install

We need to mount the new iso in place of our esxi iso.

To do this we need to go all the way back to our super-ipmi interface.

![image](https://user-images.githubusercontent.com/47860616/100930525-3521d000-34b7-11eb-83e0-3d484f2559da.png)

Here simply change the path of the iso to the new ubuntu server iso and click unmount, then mount. 

Click save, then go ahead and move to remote control and then html5.

Once here, power cycle the machine.

On reboot press f11 to enter boot and choose the virtual disk we just mounted to begin installation of Ubuntu server.

Follow the installer and create a deployer user. 

Once it goes through the process it will need to reboot.

After reboot you should be all set.


