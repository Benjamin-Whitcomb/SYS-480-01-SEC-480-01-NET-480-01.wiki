## Docker Networking, Containers, and Volumes

First thing we need to do is actually make a few containers, for this we are going to be making four nginx containers named nginx1-4

To create a container we use this command

_docker container run --interactive -tty --detach --name nginx1 nginx:alpine_

Repeat this command 3 more times, changing the nginx number.

We can see all our containers with

_docker container ls_

![image](https://user-images.githubusercontent.com/47860616/101784183-2ba4f300-3ac9-11eb-8b05-ac02921ce136.png)

Now we want to create a new bridged network

_docker network create --driver bridge 480-bridge_

we can see the details of this new network with

_docker network inspect 480-bridge_

Now we need to spin up one more nginx container on the new network.

_docker container run -it -d --name nginx5 ---network 480-bridge nginx:alpine_

To enter an interactive shell with your containers you can use

_docker container exec -it nginx5 ash_

Now we need to move all our containers to the new network 

_docker network disconnect bridge nginx1_

_docker network connect 480-bridge nginx1_

