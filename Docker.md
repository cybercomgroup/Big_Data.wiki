Cloudera and Docker

Installing Docker on Linux

In Ubuntu $ sudo apt-get install docker.io will install docker.
In Red Hat $ yum install -y docker.io is the equivalent but I have not tried it, read this insted.

Docker should now be installed. $ sudo docker run hello-world should be able to pull an image and run it. (In at least Ubuntu, docker always need sudo.) If that does not happen please reinstall docker using this page for your corresponding Linux Distro.

Installing Cloudera using Docker

Since I've only installed Cloudera and Docker using Ubuntu, this will follow ubuntu. Just translate to your distros equivalent and it should work fine.

Firstly we need to get the cloudera docker image using $ sudo docker pull cloudera/quickstart:latest.

Secondly $ sudo docker images will show you all the current images you have. $ sudo docker ps will show you the current running Docker containers and $ sudo docker ps -a will show all the containers.

Starting the Cloudera docker image: sudo docker run --hostname=quickstart.cloudera --privileged=true -t -i -p 8888:8888 -p 80:80 -p 7180:7180 cloudera/quickstart /usr/bin/docker-quickstart. This starts Cloudera in a new docker container. If you in your browser go to localhost you will arrive at the guided tutorial. localhost:8888 to Hue and localhost:7180 to Cloudera Manager. The shell will also be overtaken by docker.

To start cloudera manager in docker: $ /home/cloudera/cloudera-manager --express

For more information please read this.

Exiting Docker and Saving

Assuming you have a docker container still running and you want to save it, this is how we do: Open a new terminal. Run $ sudo docker ps to see all the running containers. Copy the CONTAINER ID and run $ sudo docker commit -p <copied-container-id> <new-image-name>. You can then exit docker using the exit command if docker is still attached to the shell.

To run the saved image do: $ sudo docker run --hostname=quickstart.cloudera --privileged=true -t -i -p 8888:8888 -p 80:80 -p 7180:7180 <image-name> /usr/bin/docker-quickstart

Copying file from Local Machine to Docker system

$ sudo docker cp <path-to-source> <container-id>:<path-to-destination> It is also possible to copy from docker machine to local using: $ sudo docker cp <container-id>:<path-to-source> <path-to-destination>.

Issues

We had issues with hue, solved it by going to cloudera manager and ignore host clock offset issue fixed this.