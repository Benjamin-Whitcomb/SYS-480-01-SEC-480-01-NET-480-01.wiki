## Docker Networking, Containers, and Volumes

First thing we need to do is actually make a few containers, for this we are going to be making four nginx containers named nginx1-4

To create a container we use this command

_docker container run --interactive -tty --detach --name nginx1 nginx:alpine_

Repeat this command 3 more times, changing the nginx number.

We can see all our containers with

_docker container ls_

![image](https://user-images.githubusercontent.com/47860616/101784183-2ba4f300-3ac9-11eb-8b05-ac02921ce136.png)


