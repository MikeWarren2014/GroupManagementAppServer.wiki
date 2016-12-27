# Getting started
* [Using protoype](#using-prototype)
* [Working on code](#working-on-code)
 * [Installation instructions](#installation-instructions)
 * [Front-end code](#front-end-code)
 * [Back-end code](#back-end-code)
 * [Database code](#database-code)

### Using prototype

1. Go [here](https://mikewarren.me/YALApp/test.html) for the prototype. It will take you to the login page, which should look like this: ![if you see this, it means you probably need to right-click this to open the image in a new tab](../blob/master/loginPage.png)
2. Click on blue bar labelled "Login" to select a sample profile.
3. Log in.

### Working on code

Comes in multiple parts: the installation instructions and the different layers of code. These are discussed below. When discussing the directories these are in, I shall use ~ to symbolize project root directory.

##### Installation instructions

I don't know what to say here, except downloading this project directly from the page, and advising you go to nodejs.org to download node.js . 

##### Front-end code

This can be accessed at ```~/var/www/html/YALApp```. JavaScript dependencies that are third-party libraries are one directory up from that. 

##### Back-end code

This is written in JavaScript, and can be accessed at ```~/home/ec2-user/GroupManagementAppServer```. Main file is `appServer.js`, and if you are intending to use SSL/TLS, you will have to spell out the pathnames of `privateKey`, `certificate`, and/or `intermediate`. The application uses port number `8080`, and `8443` for https. 

##### Database code

I don't have anything connected to the database yet, and thus had no real need to include the script here, but when I do, it will probably be in either ```~``` or ```~/home/ec2-user/GroupManagementAppServer/data```.