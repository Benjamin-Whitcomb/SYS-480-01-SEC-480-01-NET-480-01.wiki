# Fog capture

### dhcp settings

before we do anything we should add a few dhcp option. 

On your AD server, go to dhcp manager and navigate to your already existent scope.

find scope options and right click to add new options. 

we need option 66 and 67 to like this.

![image](https://user-images.githubusercontent.com/47860616/95401802-2fa37180-08dc-11eb-9ab9-a85ce112d4e4.png)

### capture

we are going to create a new linked clone of our xubuntu system called xubuntu.fog.capture.target

once we have done this we need to force bios setup in edit settings --> vm settings --> boot options (there is a check box)

Back on our fog dashboard we need to create an image.

Under images, create new image.

Name it and change the partition type to 

![image](https://user-images.githubusercontent.com/47860616/95400742-675cea00-08d9-11eb-936b-df47c8387662.png)

Now boot your fog target clone and navigate to boot --> boot from VMWare

press + to move that to the top and then press f10 to save and exit

you should now boot into the dhcp address you specified (fog)

make sure you make as soon as the screen shows so it doesnt skip registration.

choose quick registration and be ready to power the machine off as soon as it reboots.

Once powered off, go back and recheck the bios boot option.

Your new host should be visible under all hosts.

click on the new host and set the image to be our xubuntu image and update

![image](https://user-images.githubusercontent.com/47860616/95403400-23b9ae80-08e0-11eb-80dc-1dc269179a26.png)

Now, in tasks, list all hosts and we are going to click the orange up arrow to capture the host.

Now we boot our VM and it should do its thing.

Once this is done we can deploy the new capture.

Make a new VM and do everything as you normally would but dont chose and image.

Force bios boot again and start the VM

Once we reach the FOG dhcp menu we are going to choose deploy

choose the image we just made.

this will take a few minutes

wait and let it pass the menu and you should be in your VM.

