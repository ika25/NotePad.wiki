# Welcome to the NOTE PAD CRUD DRAQ-Project-2020 wiki!

NOTE PAD CRUD is a MERN stack application developed as one of my third-year projects in software development. The application has CRUD functionality allowing the user to create, read, update and delete Properties from the server via the client.

The following wiki provides a description of my application and its features.

## Table of Content

* NPM packages installed 
* Application Setup
* HomePage
* Create Page
* Update Page
* Delete Function
* How i woul improve this app
* References

## NPM packages installed
1. express handles the request and response cycle.

2. mongoose makes it really easy to interact with mongo DB.

3. Cors – without we would get an error so browser will show you the error because of cors is cross origin resource sharing.

4. BodyParser- when client and server communicate they will be communicating using the JSON data that data will be send in the request board.if we don’t have bodyParser that data will not be passed as a jvascript object.

5. nodemon -is required to continiusly run node application.

6. dotenv-will let  us use environment variables.

7. Slugify – will take the title of the post that you will create and remove the spaces.so for example my-first-post will be used as the identifier to post.slugify will generate unique slugs.

8. axios is http client, wou could use FETCH which doesn’t neeed to be installed it comes with browser by default, but as I did research axios is quite popular now days so im going to try to use it.

##  Application Setup
Download/Clone the repository and open cmd in the root folder of the project. install the required project dependencies by typing the command:

### npm install

Once the packages have been installed, then open the application in vscode Change your directory to the "server" folder and open server.js in the terminal. You can then start the server using Node.js by typing the command:

### node server.js
### (npm start woks to) 

Once the server is running you can then start the client. This should be done back in the Original main directory and not in the "server" with our server code. You can then start the client by typing the command:

### npm start

The application should then launch in your default browser on localhost:3000


## Home Page
Home page contains front layout of the app where you can see notes that have been added, we manually click on note topic that we choose and read more details about it.

[[https://github.com/ika25/NotePad/blob/master/wiki%20pictures/HomePage.png|alt=octocat]]

## Create Page
Create page is where we can create new post/topics. create page has 3 input boxes where users can enter the title(post title),content(write something) and user name(your name).

[[https://github.com/ika25/NotePad/blob/master/wiki%20pictures/CreatePost.png|alt=octocat]]


## Update Page
On update page you can udate any post you have made and edit its the title(post title),content(write something) and user name(your name).

[[https://github.com/ika25/NotePad/blob/master/wiki%20pictures/UdatePost.png|alt=octocat]]

## Delete Function
When you want to delete post you click delete button and click pop up window promt ok if you sure you want to delete or cancel if dont want to delete post.

[[https://github.com/ika25/NotePad/blob/master/wiki%20pictures/DeleteFunction.png|alt=octocat]]

## How i woul improve this app
To make this app more powerful I would have add smart login system with protected routes. I would add login page where user needs to enter name and password. Password would’ve been sent back to server if the password entered by user matches the password stored in our server then we can authenticate that user, what this means is that we can generate a token in our server send as response to our react app then this token will be stored in the browser session storage.so idea here is only people who know the password will be able to login for this we would use JWT based authentication system which is the industry standard.

## References 
* learnonline
* https://getbootstrap.com/docs/4.5/getting-started/introduction/
* https://docs.npmjs.com/cli/install
* https://www.mongodb.com/cloud/atlas
* https://mongoosejs.com/docs/deprecations.html
* https://www.postman.com/
* https://www.youtube.com/
* https://www.youtube.com/watch?v=HuXBuXf52vA
* https://www.youtube.com/watch?v=35BSnmTbjlE&t=3470s
* https://www.youtube.com/watch?v=-56x56UppqQ
* https://www.youtube.com/watch?v=t5n07Ybz7yI
* https://stackoverflow.com/