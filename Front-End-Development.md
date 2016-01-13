
## Front End Development Methodology

This page documents the coding best practices and guidelines for writing JavaScript 
code for AngularJS based SPA (Single Page Application) applications.


### Coding Style Guide

The front-end architecture of SaaS Rails application prescribes to a modular
component based architecture similar to SaaS Rails back-end. Modular architecture
allows development teams to develop and test code in an iterative agile environment.
  
For writing AngularJS based application we will follow the coding style and 
conventions popularized by John Papa. 

Please refer to following URL for detailed style guide.

https://github.com/johnpapa/angular-styleguide  

Sample code to accompany the styleguide is at:

https://github.com/johnpapa/ng-demos

Instructions for building and running ng-demos can be found at:

https://github.com/johnpapa/ng-demos/tree/master/modular


To learn how to write AngularJS code using battle tested patterns to produce 
code that is easier to maintain, debug, and scale, you can also take the trianing
course offered by John Papa at:

https://www.pluralsight.com/courses/angularjs-patterns-clean-code


### Verifying coding style and convention
To verify that all JavaScript code follows prescribed coding style, all code must be
run through jsHint before checking into Git repo. 

JsHint will always be run during the continuous integration process steps.

Please refer to: http://jshint.com/about/


### Working with Ionic Server Platform

Ionic Server Platform is a SaaS service to facilitate testing and deployment of Ionic mobile applications.
To use Ionic server platform, you will need an account on Ionic.ion. See here: http://ionic.io

To set-up the Ionic Server platform for your application read the documentation at:

http://docs.ionic.io/docs/


#### Usefule commands

From your applications root directory:

 ```ionic io init ```
 
 Add your application to Ionic server
 
 ```ionic add ionic-platform-web-client```
 
To see yur Ionic server configuration
  
```ionic config info```

To See cofiguration options

```ionic help config```

#### Using Push Notifications with Ionic Application

Install phonegap push notifications plugin

```sudo ionic plugin add phonegap-plugin-push```


#### Deploying application on Ionic Server

Install ionic plugin for deploy

``` sudo ionic plugin add ionic-plugin-deploy```

Add Ionic server platform web client

```ionic add ionic-platform-web-client```

