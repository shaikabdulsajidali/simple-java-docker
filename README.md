# simple-java-docker
A simple java app that runs on docker 


## Docker Setup in linux (ec2)
1. system update
    ```
        sudo apt update
        sudo apt-get update
    ```

2. installation of docker
    ```
        sudo apt-get install docker.io
    ```
3. check docker version
    ```
        docker -v
    ```
4. sudo systemctl status docker
5. docker
6. sudo usermod -aG docker $USER
7. newgrp docker


## login docker account
1. docker login -u <username>
2. enter password or create and use a passkey instead



## basic 
1. Getting started with docker 
2. Goal is to create a Dockerfile that runs a simple java file
3. Starting with creating a simple java file with just hello world printed.
4. Create a file name `Dockerfile`
5. build it ,run it

### To run 
1. open docker desktop
2. navigate to the folder where files are present.
    ```
        cd simple-java-docker
    ```
3. use below commands

    1. to build docker image
    ```  
        docker build -t java-app:01 .
    ```
    2. list images
    ```
        docker images
    ```
    3. to run container using image
    ```
        docker run java-app:01
    ```
    4. list containers 
    ```
        docker ps
    ```
    5. to remove container and image
    ```
        docker rm <container_id>
        docker rmi <image_id>
    ```