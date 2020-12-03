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

### Docker Install

Now we are going to install docker on our new server.

https://docs.docker.com/engine/install/ubuntu/

This is the docker guide for install, we will follow this with a few changes because we are using the .10 version of ubuntu-server.

first run  _sudo apt-get update_

Then we are going to intall a few packages with this command:

_sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common_

Once done we need to add docker's offial key

_curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -_

then

_sudo apt-key fingerprint 0EBFCD88_

(You may get a depricated error, this is fine)

Finally, before we actually install the docker package we need to do this

_sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu **focal** stable"_ (This is the .10 change)

Now we install the docker engine packages.

_sudo apt-get update_

_sudo apt-get install docker-ce docker-ce-cli containerd.io_

Once installed you should be able to test it with 

_sudo docker run hello-world_

![image](https://user-images.githubusercontent.com/47860616/100940546-2393f480-34c6-11eb-927f-12665b629785.png)

### Docker Compose

Simple few commands here

_sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose_

_sudo chmod +x /usr/local/bin/docker-compose_

_sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose_

You can check your version and installation with

docker-compose -v

![image](https://user-images.githubusercontent.com/47860616/100941626-efb9ce80-34c7-11eb-89e8-61b117d8e05f.png)

### SSHFS

Now we are going to setup sshfs between an xubuntu box and our server. We first want to get our git repo cloned and setup on our new server.

Once we have this setup we need to install sshfs on xubuntu with

sudo apt-get install sshfs

Once installed we need to make a mount directory, this is where we will access our files on the remote server.

mkdir super2-mount

then using a directory on the remote server, we create a connection with

sshfs ben-adm@super2:path/to/directory super2-mount

and thats it, now everythig in that remote directory, should show up on the local mount and vice versa. 

This basically means we can modify our remote git repo via our visual studio code application, even though its stored on a non-gui server.
