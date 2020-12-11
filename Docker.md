### Docker Networking, Containers, and Volumes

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

### Exposing Ports

So we are going to spin up a new nginx container for this, so we can remove all our old ones with

_docker container rm -f nginx1 nginx2 nginx3 nginx4 nginx5_

Now we want to add a new container, this time with port 80 exposed, we are also going to put it on our 480-bridge network.

_docker container run -it -d --name nginx-exposed --publish 80:80 --network 480-bridge nginx:alpine_

We can also do this using the host network

_docker container run -it -d --name nginx-exposed  --network host nginx:alpine_

### Wordpress

So we are going to remove everything we have done so far, delete your containers manually as above, then we use

_docker system prune -a_

Once thats done we need to create a new bridge network called 480-wordpress.

_docker network create --driver bridge 480-wordpress_

Now we need to create a mysql container

_docker container run --detach --tty --interactive --name mysql1 --network 480-wordpress --env MYSQL_ROOT_PASSWORD=password --env MYSQL_DATABASE=wordpress --env MYSQL_USER=wordpress --env MYSQL_PASSWORD=password mysql:5.7_

and now wordpress

_docker container run --detach --tty --interactive --name wp1 --network 480-wordpress --publish 80:80 --env WORDPRESS_DB_HOST=mysql1:3306 --env WORDPRESS_DB_NAME=wordpress --env WORDPRESS_DB_USER=wordpress --env WORDPRESS_DB_PASSWORD=P@ssword! wordpress_

### Docker-Compose

My docker compose file is available in the repo

to execute it simply type

_docker-compose up -d_

### Bind mounts

First we need to make a directory, I called mine bind-mount

In this directory, make a simple html document.

Once that is all set we want to back out a directory and run a docker container

_docker container run --detach --name apache1 --publish 80:80 -v /home/ben-adm/bind-mount:/usr/local/apache2_

