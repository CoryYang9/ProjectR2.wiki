This is a fairly simple photo sharing site for Ruby on Rails that is hosted on Amazon EC2. The users/index is displayed using the "index" method of rails and the photos/index/id is displayed using the "show" method of rails. There are 4 separate migrations under the "db" folder that set up the users, comments, photos, and inserts data to the sqlite3 database, and each of the models has the proper "has_many" and "belongs_to" relationships included. The home page (index.html.erb), user/index has a link to each of the users. Each of the users pages (show.html.erb) photos/index/id displays their photos, plus all the comments on each photo. You are able to click on the name of each user in the comments section, which redirects you to that user's photo page.

This was done according to the rubyonrails.org guide:

![](https://github.com/CoryYang9/ProjectR2/blob/master/Screenshots/Rails%20Show.jpg)

It is not possible to actually store a Docker container or even a Docker Image on Github, instead we can push a Docker Image to Docker Hub. A Docker Image is a library of code, dependencies, environment, etc that make it possible for a program to run independently. A container is a running instance of an image, basically a virtual machine. I have added a link below to my Docker Hub image of the Ruby on Rails project. 

https://hub.docker.com/r/coryyang9/cory_ruby

This is a link to my video explaining how I learned to create Docker images/containers:
https://youtu.be/7-5hl-p1Ctk

This is a link to video showing how I built and ran a Docker image/container:
https://youtu.be/W83_EaaWMMY

This is a link to video showing how I set up and ran a Docker image/container on EC2:
https://youtu.be/MOA2ihyrAMA