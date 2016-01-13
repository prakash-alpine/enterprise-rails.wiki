
## Developing Ionic Hybrid Mobile Application 
This page documents the steps for creating an Ionic hybrid mobile application using
Ionic framework, AngularJS, Google Material Design and Ionic.ion server.


### Set-up

Follow instructions on http://docs.ionic.io/docs/io-install for installing and set-up the
shell for ionic application.

Prerequisite:

1. You must have an account on ionic.io before you start. Got to https://apps.ionic.io/signup
to sign up and create an account first.
2. You have node.js, cordova, bower and gulp installed on your machine. Instructions for 
installing these components can be found on the internet. These tools are used for 
building and deploying ionic applications.

```node.js  version -  v0.12.9```
```cordova  version - 5.3.3```
```npm   version - 2.14.7```
```gulp  version - 3.9.0```



### Installation

```$ ionic start <app name>```

```$ cd <app name>```

At this point you have a shell for creating ionic application.


Add web-client (CLI) for interacting with ionic.io server using command line interface.

```ionic add ionic-platform-web-client```

Register with Ionic.io platform

```$ ionic io init```

This will create an application id that you can you to deploy and run the application on mobile 
device using "Ionic View" application. More on this later.

Add the deploy plugin

```$ ionic plugin add ionic-plugin-deploy```

This will enable uploading the application to ionic.io platform. 

Verify that you can run the application in Emulator

```$ ionic run ios```

This will bring up the application in a iPhone simulator. 

Setup ionic to use SASS pre-processor. This will be needed later for using 
angular material-design.

```$ ionic seup sass```







