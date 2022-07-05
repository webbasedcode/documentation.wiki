# Codelaborative
Welcome to the documentation of the in browser coding project called: "Codelaborative". This page represents the current state & progression of the project assigned by [Quintor](https://quintor.nl/) and [Hogeschool Utrecht](https://www.hu.nl/). 

:warning: **WARNING:** The project is currently under construction & development and such can contain buggs, errors, inconsistencies, mistakes & missing information. These will be fixed and adjusted in time. 

***

# Scenario 
## User Stories, Learning Stories & Epic's
[link to description](https://github.com/webbasedcode/documentation/wiki/User-Stories-&-Learning-stories-description-&-Epics)

## Jira (Planning)
[link to Jira-bord](https://codelaborative.atlassian.net/)

## Use Case Diagram
![image of use case diagram](https://github.com/webbasedcode/documentation/blob/main/doc/model/Usecase_diagram/Use-Case-Diagram-WebbasedCode.png)
***

# Logical
## Class diagram
### Enhanced class diagram
![image of conceptual domain model](https://github.com/webbasedcode/documentation/blob/main/doc/model/Class_diagram/Conceptual%20class%20diagram%20_%20Codelaborative.drawio.png)

2 lines means there are 2 different relations between the classes

<!-- ## State Diagram --> 

***
# Core functionalities
The current core functionalities are writing code and running code. This page will contain diagrams demonstrating the workings of these. More in-depth diagrams and diagrams of other features can be found on their respective user story descriptions.
## Running code 
![image of code running on a docker container](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/DockerRunProject.png)
Currently to run the project we use docker for containerization, whenever a user presses the run button the application will do the following.

 1. Retrieve the project
 2. Save all files of the project stored in the redis cache on the file system 
 3. Remove all old Containers and Images associated to the project to make sure there is only 1 container at the time
 3. Create an image using a dockerfile and the files from the project
 4. Create an container from the image
 5. Run the container 
 6. Retrieve the logs to get the output of the run code

## Saving code
![image of saving files with redis](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/SaveFiles.png)

In our application to make sure files aren't written to frequently to the file system and to make sure typing code is response we use a redis cache to store the temporary changes. These changes can then be written by the file system by either running the code, saving the files or are saved automatically every 10 minutes. 
## Writing code
![image of Sequence Diagram of writing lines of code](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/RedisWriteToFile.png)

Every character being written in the front end is being send to the backend with the index, this returns the send character and the index to all other subscribed users. This websocket is also responsible for deleting or replacing code. As the websocket has a TextDO containing 3 things, index, text and deleteindex.
Enter all 3 to replace, the deleteindex must be bigger then the index
Enter index and text to write
Enter index and deleteindex to delete, with again the deleteindex needing to be bigger then the index.
This is stored in a redis cache, so that the backend always knows what the currently being written code is.
And to make it possible for other users to join the file on a later moment, this is done with a getter.

### Redischeck:
![image of Sequence Diagram of Redis check](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/RedisCheck.png)

Allot of redis parts are linked to the redis check, as well as the automatic saver.
The redis check is responsible for booting the redis when its not yet turned on, adding a requested file to the redis and adding opened files to the automatic saver. As such its a crucial part to not crash the system. \n
Redis check steps:
1. System access redischeck with a projectname and filename \n
2. Redischeck checks if the redispool is currently active \n
 a. If not active, redischeck opens the redispool \n
3. Redischeck checks if the key (projectname/filename) exists in the redispool \n
 a. If not, redischeck obtains all lines from fileservice \n
 b. Fileservice checks if the file exists \n
  I. if not, fileservice throws an FileNotFound exception. \n
 c. Fileservice obtains the file path \n
 d. Fileservices lets the filereader read the file with the obtained path \n
4. Redischeck sends lines from files to redis. \n
5. Redischeck checks if the request projectfile is in the current active projectfile list \n
 a. If false redischeck obtains the projectfile \n
 b. Redischeck stores the projectfile \n
 c. Redischeck updates the current time in the projectfile \n


***

# Development
<!--
## Packages
### Amount of packages
![image of Amount of packages](https://github.com/webbasedcode/documentation/blob/main/doc/model/Packages/amount%20of%20packages%20%26%20dependencies.png)
### Packages used
![image of Packages used](https://github.com/webbasedcode/documentation/blob/main/doc/model/Packages/current%20packages%20%26%20dependencies.png)
-->

### Package Diagram
![image of Package Diagram](https://github.com/webbasedcode/documentation/blob/main/doc/model/Component_diagram/new_Component_diagram.png)


## Component Diagram
![image of Component Diagram](https://raw.githubusercontent.com/webbasedcode/documentation/main/doc/model/Component_diagram/componentDiagram.drawio%20(1).png)



# Physical
## Deployment diagram
![image of Deployment Diagram](https://raw.githubusercontent.com/webbasedcode/documentation/main/doc/model/Deploymentv2.drawio.png)

Our current deployment architecture consists of the following Artifacts:
* Spring boot backend:

   The backend of the application, this runs on port 8080 and is where all backend logics and connections to the databases take place 
* React frontend:

  The frontend of our application, this is written in react and connects to our backend with rest requests and websockets
* Docker Daemon:

  This is what we use for Containerization of the running code. This runs on port 2376 on the same server as the backend, however if the project is 
  futher expanded it would be highly recommended to replace this with kubernetes and run it on a seperate server. 
* PostgresSQL database:

  Our database, this runs on port 5432
* Redis in memory data store:

  Our temporary cache for writing changes to files, due to performance issues associated with regular databases and file writing we've decided to write 
  all changes to files temporarily to a redis cache, and when a save occurs write these to a file.

Currently all our backend artifacts run on a server on azure, sadly due to azure space being unavailable in europe we have had to use a server in india that causes alot of latency issues.

# Retrospective
## Sprint 2
[link to retrospective 2](https://github.com/webbasedcode/documentation/blob/main/doc/retrospective/retrospective2.md)

## Sprint 4 
[link to retrospective 4](https://github.com/webbasedcode/documentation/blob/main/doc/retrospective/retrospective4.md)




