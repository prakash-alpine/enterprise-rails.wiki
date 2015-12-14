
## Deployment Architecture

Deploying SaaS application in a cloud infrastructure varies depending on which cloud hosting service you are using
and how your application is designed.

Packaging and deployment of traditional application depends how it has been written: 
operating system (Linux, Windows), language (Java, C#, Ruby Python, JS..), its behaviors 
(Frontend, Backend, Web, Processing), using or not database (SQL, NoSql)… It is also true with 
the associated environment and its infrastructure: Host (Virtual, Cloud), the operating system 
(Linux, Windows), the middleware (Tomcat, Apache Httpd, IIS, IBM WebSphere, ..), the data (MySQL, MongoDB).

In most cases you will have a DevOps person/organization who will be
responsible for writing custom scripts (Capistrano, Shell/Python, AWS CLI, etc.) for managing the deployment 
and releases of your product. Some cloud hosting services such as Heroku provide easy "push button"  
tools to deploy and manage your applications in a production environment.

Recently, [Docker Containers]](http://www.docker.com) technology is challenging the traditional SaaS deployment 
and delivery methods by offering a light-weignt, faster and cheaper alternative of managing the application
life cycles from development->test->deployment.

There is a lot of information about Docker Container technology on the Web. If you are not familiar with Docker
Containers, you can start from here:  http://www.docker.com

Following sections assumes that you are familiar with basic concepts and terminology of Docker Containers.


### Container Architecture

[[images/container_arch.png]]



