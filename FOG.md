# FOG

We are going to be installing FOG on out centos machine.

Basic stuff first:

Create a named root user and password. 

Assign an IP, hostname, and search domain.

make sure you can query your dns server.

### configuring drive

Now we are going to configure the second drive we added so we can install FOG onto it.

**fdisk -l**

to show the current partitions (and our unconfigured drive)

![image](https://user-images.githubusercontent.com/47860616/95391324-df6ce500-08c4-11eb-8030-b305e9386745.png)

The drive /dev/sdb is what we are looking for here.

we then want to configure that drive with

**fdisk /dev/sdb**

enter n, choose primary partition, and defaults, enter w when prompted with 'command'

![image](https://user-images.githubusercontent.com/47860616/95391715-8b163500-08c5-11eb-992e-a596a188b4e6.png)

Now format the new partition

**mkfs.ext4 /dev/sdb1**

Once this is finished we need to add a line to /etc/fstab **At the Bottom**

**/dev/sdb1    ext4   defaults   0 0**

Make a new directory called images

**mkdir /images**

and mount it

**mount -a**

### FOG install

make a new directory called foginstall

**mkdir foginstall** (im doing this is my named user home directory)

in that directory, we are going to clone the FOG git repo. (so install git)

![image](https://user-images.githubusercontent.com/47860616/95393188-23adb480-08c8-11eb-9708-869882b84360.png)

then, navigate to fogproject/bin and run the installer

./installfog.sh

I am going to disable SELinux but not my FW, we will add these FW rules ourselves.

Final settings:

![image](https://user-images.githubusercontent.com/47860616/95394209-fb26ba00-08c9-11eb-8f24-f7de317753d9.png)

before finalizing everything, ssh in from another machine so we can add the firewall rules.

![image](https://user-images.githubusercontent.com/47860616/95396235-77230100-08ce-11eb-852e-7da9356f7bd9.png)

to add these simply ues the firewall-cmd command

**firewall-cmd --add-service=(service) --permanent**

You should also change ownership of the images directory so that fog can write to it

**chown -R root:fogproject /images**

Once all that is settled browse to the url provided at the end of the fog install

Click Install/Update now

Press enter to continue the install.

Once finished go back to the browser and login with the default username and password which we need to change asap because they are awful.

This can be found under users --> list all users --> fog--> change password




