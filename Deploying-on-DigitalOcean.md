
# Deploying on DigitalOcean Cloud

Following instructions describe how to deploy a dockerized enterprise-rails application in DigitalOcean cloud.

DigitalOcean is a new breed of cloud infrastructure provider (similar to Amazon AWS) that greatly simplifies 
the development, testing and deployment of SaaS applications using [Docker Container](http://www.docker.com) technology.
To learn more about DigitalOcean, visit http://digitalocean.com
 
Docker Container is an open-source project that offers lightweight, fast and secure alternative to virtualization
 technologies such as VirtualBox, xxxx, xxxx. If have not yet drank the Docker cool-aid, I highly recommend it.
 It will blow you away. Trust me.
 
 You can learn more about Docker at http://www.docker.com

## Before You Start

Before you start with this exercise:
 
1. You have successfully downloaded and got the enterprise-rails framework up and running in your local environment. 
   If not, please see [Getting Started with Enterprise-Rails]. 
2. You are familiar with basic concepts of Docker Container technology. If not, there are excellent resources 
   available on the Web to learn about this hot technology. See the reference section below for selected websites/articles to learn
   about Docker Container technology.
3. You know how to work with Linux/MacOS operating system using command line interface.
4. You have an account set up on DigitalOcean. If not, please head over to http://www.digitalocean.com
   You need to configure at least one Droplet with Ubuntu 14.x, 512 of RAM and 10 GB disk space. 
   
OK, Now let us get started.

#### Install docker on your local machine.
You will need a docker client in order to run the docker CLI command.
Instructions for installing docker client are at http://docs.docker.com/engine/installation/

#### Install docker-compose on your local machine
We will be using docker-compose for assembling and deploying our application using a collection of pre-built docker images.
You will need to install docker-compose in order to run docker-compose CLI commands.
Instructions for installing docker-compose are at http://docs.docker.com/compose/install/

#### Install docker-machine on your local machine
We will be using ```docker-machine``` to configure and manage our cloud infrastructure.
```docker-machine``` lets you create Docker hosts on your computer, on cloud providers, and inside your own data center. 
It automatically creates hosts, installs Docker on them, then configures the docker client to talk to them. 
A “machine” is the combination of a Docker host and a configured client. 
Instructions for installing ```docker-machine``` are at https://docs.docker.com/machine/


NOTE: If you are not familiar with ```docker``` , ```docker-compose``` and ```docker-machine``` now is a good time learn about it. See the reference section below for selected websites/articles to
learn about these technologies.

#### Create a docker machine for DigitalOcean

In order to create docker machine for DigitalOcean, you will need to create a personal access token under “Apps & API” in your DigitalOcean account home page.
 
 [[images/application_and_api.png]]
 
Once you have the access token, run following command:
 
```docker-machine -D create --driver digitalocean --digitalocean-access-token <access token> <machine name>```

#### Configure docker-machine environment
After creating a docker-machine, open a new terminal session and type following command"

```eval "$(docker-machine env <machine name)" ```

This will output a set of environment variables that will be used by docker CLI command to access and manage Docker host on DigitalOcean. 

Are you still with me? I understand if you are lost. It will take some time to get used to these new terminology and concepts. 
But once you see it in action, it will blow you away. Trust me.


### Container Architecture

We will be deploying the application using 5 containers as shown below

[[images/enterprise_rails_localhost.png]]


In the simplest use-case all of these containers will be deployed on a single instance (Droplet in case of DigitalOcean). 
The most interesting aspect of docker technology is that in can run multiple containers with different stacks
(operating system, languages, platforms, etc.) to-gather on a single instance of a hardware with minimal resources
(memory, disk space, etc.).

Of course, you can scale the container infrastructure to distribute the load across the layers in a production environment.

### Building the Docker image
In order to deploy the application on a Docker host, you first need to build the docker image for the application. The docker image 
 is built by specifying the instructions (steps) in a docker file. The ERB template for generating the dockerfile 
 for the application is located in the root directory. You can see it here on Github:  https://github.com/prakash-alpine/enterprise-rails/blob/master/Dockerfile.erb
 
1. Open a terminal session and change directory to the installation root. 
2. Set up the environment variables
    Open the docker_DO.sh in your favorite editor and change the values of the environment variables per to your local settings.
3. Generate the docker file by running following command.

    ```erb Dockerfile.erb > Dockerfile```
    
4. Build the docker image.

    ```docker-compose build ```
    
    This will build the all docker images needed to run the application as specified in the docker-compose.yml file.
     
 5. Run the application
 
    ```docker-compose up```
    
    This will start all the containers as specified in the docker-compose.yml file.  The first-time, it will take longer as 
    it has to download the images for the containers from a central DockerHub registry. Next time, it will used the cached 
    images and will be much faster.
    
6. Time to see your application in action

    From your browser visit ```http://<docker-machine IP address>>``` and you should see the Welcome page with 
    instructions on how to use the application. 
     
 
You now have a complex application consisting of 6 machines (containers) all deployed with a single command. 
When you compare this to other virtualization/deployment technologies such as Capistrano, VirtualBox, AWS, etc.,
you will be surprised to see how easy, simple and fast it is to use Docker for your agile development projects.

Thats it folks !!!





