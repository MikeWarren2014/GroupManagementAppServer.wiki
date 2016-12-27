Given that this project is a website, which consists of front-end, back-end (JavaScript and BASH), and database code, I have no idea about the best way to go about writing this. However, given those three layers (or four, if you split back-end up into the JavaScript code and BASH code), it seems the most obvious way is to have a section of this page for each layer. That's going to make for one really long page, especially given that my client-side code alone is about 1600 lines in length.

Last but not least, there is going to be some crossover between this page and the Diagrams page (for stuff like dependency graphs and UML diagrams). When that happens, the content from that other page will be linked. 

* [Client-side code](#client-side-code)
* [Server-side code](#server-side-code)
 * [JavaScript](#javascript)
 * [BASH](#bash)
# [Database code](#database-code)

### Client-side code

This is going to be the longest section of them all, especially if I am to treat this like an API, where I would list all the functions, what they do, the arguments they take, etc. Most of that length is going to come from the main page. 

### Server-side code

As mentioned, there's the JavaScript part of this and the BASH part of this. 

##### JavaScript

This handles the serving of static pages (including sandboxing the site!), site certificate (HTTPS), handling user authentication, and JSON requests. 

##### BASH

The simplest section of them all. This deals with turning port-redirection on/off. http (port 80) redirects to port 8080, which the app listens on. https (port 443) redirects to port 8443, which the app uses for handling that stuff. 