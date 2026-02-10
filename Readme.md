## Docker Container 
So Docker is like the container which when used make an copy of the app and thier dependencies 
so that anyy guy on other machine dont face an error while runing the app 
"It works on my Machine" this happens no more 
## Docker Image
Not like an actual image but an executable file that is used to run the docker conatiners 
# Docker Commands
1. docker pull IMAGE_NAME
2. docker images // to check all the images 
3. docker run IMAGE_NAME  //to convert any image to an containner 
4. docker run -it IMAGE_NAME //to run in an interactive mode for the input/output mode 
5. docker ps -a // to check all of your containers 
6. docker ps //to check the running container 
7. docker start CONT_NAME or CONT_ID  //to run an existing container 
8. docker stop CONT_NAME or CONT_ID // to stop the container 
9. docker rmi IMAGE_NAME     // to remove an image //to delete an image we need to delete its container first 
10. docker rm IMAGE_NAME   // to remove an container 
11. docker pull IMAGE_NAME:VERSION     //to download an specific versison of an image 
// by default it downloads the latest version 

## Docker image layers 
   1. Container       -> when we create a new container n new writable layer is addded on top of the rest of the layers 

   2. layer 2

   3. layer 1

   4. Base layer      -> small size linux based layer 

the only changable layer is the conatiner layer other layers are just read only 

## Port Binding 
docker run -p8080:3306 IMAGE_NAME

just go and check the running conatiner port ,well that port is not your machine port ,
thats the port of the conatiner itself 
we have the option to Bind it with an local host port that is the command just above 

two containers can have same conatiner port 
but two container cant have two local ports 

## Troubleshoot Commands 
1. docker logs CONT_ID    // helps us to see the logged file which tells us everything 
2. docker exec -it CONT_ID /bin/bash    -> runs the container in an interactive mode
3. docker exec -it CONT_ID /bin/sh

## Docker V/S VirtualMachine 
lets firstly talk about the OS fundamentals 
    Application Layer  -> the layer in which we use the applications
    Host OS kernel   ->the os after Hardware
    Hardware   -> hardware 

1. so docker takes only the application layer while the VM takes the kernel and app. layer 
2. docker is lightweight as compared to the VM 
3. VM is compatiable for every os while docker majorly works on linux kernel 
## developing With Docker 