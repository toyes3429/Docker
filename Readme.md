## Docker Container 
So Docker is like the container which when used make an copy of the app and thier dependencies 
so that any guy on other machine dont face an error while runing the app 
"It works on my Machine" this happens no more 
## Docker Image
Not like an actual image but an executable file that is used to run the docker conati ners 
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
12. docker network ls    //show all the networks that are available
13. docker network create _NAME    //create an network named _NAME
14. 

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
## Developing With Docker 

### Docker network
if we want that two container of the docker interact with themselves 
then we can create an network between them 
we dont need any machine port and any docker port for that 

#### setting up mongo and mongo express 
1. we have to pull the mongo in detach mode -d
2. we have to bind the 27017 port sepcifically  
3. we have to give a name to it 
4. we haev to specify the network in whichnwe are using it 
5. we have to setup the root username and root password 
(username=admin and password=qwerty)

(command for the mongo):->
docker run -d -p 27017:27017 --name mongo --network mongo-network -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=qwerty mongo

(command for the mongo express):->
docker run -d -p 8081:8081 --name mongo-express --network mongo-network -e ME_CONFIG_MONGODB_URL="mongodb://admin:qwerty@mongo:27017/?authSource=admin" -e ME_CONFIG_BASICAUTH_USERNAME=admin -e ME_CONFIG_BASICAUTH_PASSWORD=admin mongo-express

(in the video there are some mistales ask (AI) what could have gone wrong in this);

then we can just hop on the localhost:8081 to check the mongo-express layer on top of mongo 
and we can add documents and add stuff for that to see if our network is running fine or not 

## Docker Compose
we just saw that writing this long commands and then modifying them can be a bit difficult 
so to overcome this issue we introsuced the .yaml file 
in this file we usually write the commands 

(Make sure to watch the identation in the yaml file)

docker compose -f filename.yaml up -d        //make container from yaml file 
docker compose -f filename.yaml down         //delete container from the yaml file

(Make sure to learn more about the yaml file ist importantttttt i dont know whyy)

## Dockerizing your own app
convertign your own node app into an image and an container that can be shared among others 

we have to use some keywords to use that so

FROM
WORKDIR 
COPY
RUN
CMD
EXPOSE
ENV

thats an exerise for you research about them 

## Docker Volumes 
so we have noticed that we can not store data forever in the conatiner 
as soon as we clsoe the conatiner we get lost the data that we stored in that conatiner 
so to store data of the conatiner we use docker volume 

its like we give docker some volume of our pc 
and docker mount that storage to our local storage 
so we dont get lost of the data 

-v host_path:cont_path