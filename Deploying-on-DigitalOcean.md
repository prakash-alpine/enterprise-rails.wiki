
# Deploying on DigitalOcean Cloud

Following instructions describe how to deploy a dockerized enterprise-rails application in DigitalOcean cloud.

DigitalOcean is a new breed of cloud infrastructure provider (similar to Amazon AWS) that greatly simplifies 
the development, testing and deployment of SaaS applications using [Docker Container](http://www.docker.com) technology.
To learn more about DigitalOcean, visit http://digitalocean.com
 
Docker Container is an open-source project that offers lightweight, fast and secure alternative to virtualization
 technologies such as VirtualBox, xxxx, xxxx. You can learn more about Docker at http://www.docker.com

## Before You Start

Before you start with this exercise:
 
1. You have successfully downloaded and got the enterprise-rails framework up an running in your local environment. 
   If not, please see [Getting Started with Enterprise-Rails]. 
2. You are familiar with basic concepts of Docker Container technology. If not, there are excellent resources 
   available on the Web to learn about this hot technology. See the reference section below for selected websites/articles to learn
   about Docker Container technology.
3. You know how to work with Linux/MacOS operating system using command line interface.
4. You have an account set up on DigitalOcean. If not, please head over to http://www.digitalocean.com
   You need to configure at one Droplet with Ubuntu 14.x, 512 of RAM and 10 GB disk space. 
   
OK, Now let us get started.

#### Install docker on your local machine.
You will need a docker client in order to run the docker CLI command.
Instructions for installing docker client are at http://docs.docker.com/engine/installation/

#### Install docker-compose on your local machine
We will be using docker-compose for assembling and deploying our application using collection of pre-built images (micro-services).
You will need to install docker-compose in order to run docker-compose CLI commands.
Instructions for installing docker-compose are at http://docs.docker.com/compose/install/

NOTE: If you are not familiar with ```docker``` and ```docker-compose``` now is a good time learn about it. See the reference section below for selected websites/articles to
learn about ```docker``` and ```docker-compose```.

#### Install docker-machine on your local machine
We will be using ```docker-machine``` to configure and manage our cloud infrastructure.
```docker-machine``` lets you create Docker hosts on your computer, on cloud providers, and inside your own data center. 
It automatically creates hosts, installs Docker on them, then configures the docker client to talk to them. 
A “machine” is the combination of a Docker host and a configured client. 
Instructions for installing ```docker-machine``` are at https://docs.docker.com/machine/

Are you still with me? I understand if you are lost in this new "Docker" world. It will take some time to get used to these new terminology and concepts. 
But once you see it in action, it will blow you away. Trust me.

#### Create a docker machine for DigitalOcean



### Container Architecture

We will be deploying the application using 5 containers as shown below

[[images/entrprise_rails_localhost.png]]


In the simplest use-case all of these containers will be deployed on a single instance (Droplet in case of DigitalOcean). 
The most interesting aspect of docker technology is that in can run multiple containers with different stacks
(operating system, languages, platforms, etc.) to-gather on a single instance of a hardware with minimal resources
(memory, disk space, etc.).

Of course, you can scale the container infrastructure to distribute the load across the layers in a production environment.

### Building the Docker image
In order to deploy the application on a Docker host, you first need to build the docker image. The docker image 
 is built by specifying the instructions (steps) in a docker file. The ERB template for generating the dockerfile 
 for the application is located in the root directory. You can see it here on Github:  https://github.com/prakash-alpine/enterprise-rails/blob/master/Dockerfile.erb
 
1. STEP:1 Set up the environment variables
    Edit the 
 

### Dockerfile
The Dockerfile contains the instructions for building the image for enterprise-rails application. 




