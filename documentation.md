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
### Conceptual class diagram
![image of conceptual domain model](https://github.com/webbasedcode/documentation/blob/main/doc/model/Class_diagram/Conceptual%20class%20diagram%20_%20Codelaborative.drawio.png)

2 lijnen wilt zeggen dat het 2 verschillende soorten relaties zijn tussen de 2 klassen

<!-- ## State Diagram --> 

***

# Process
## Sequence Diagram 
### Any User
![image of Sqeuence Diagram of Any User](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/AcceptLogin.png)
![image of Sqeuence Diagram of Any User](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/ActionOnLineRedis.png)

### Account
![image of Sequence Diagram of Account](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/sequence%20diagram%20-%20codelaborative%20-%20Account.jpg)
![image of Sequence Diagram of Account](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/ActionOnFileTreeOptionCreate.png)
![image of Sequence Diagram of Account](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/ActionOnFileTreeOptionDelete.png)
![image of Sequence Diagram of Account](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/CreateProject.png)
![image of Sequence Diagram of Account](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/DockerRunProject.png)
![image of Sequence Diagram of Account](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/SaveFiles.png)

Sequence diagram van de Actor (elke eerste lijn (vanaf actor) is een usecase)


### Coder
![image of Sequence Diagram of Coder](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/sequence%20diagram%20-%20codelaborative%20-%20Coder.png)

Sequence diagram van de Coder (elke eerste lijn (vanaf actor) is een usecase)


### Redis
![mage of Sequence Diagram of Redis service](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/RedisCheck.png)
![mage of Sequence Diagram of Redis service](https://github.com/webbasedcode/documentation/blob/main/doc/model/Sequence_diagram/RedisWriteToFile.png)


## Activity diagram
### User
![image of Activity diagram User](https://github.com/webbasedcode/documentation/blob/main/doc/model/Activity_diagram/Activity%20Diagram%20-%20Codelaborative%20-%20User.png)

Activity diagram van User

### New User
![image of Activity diagram New User](https://github.com/webbasedcode/documentation/blob/main/doc/model/Activity_diagram/Activity%20Diagram%20-%20Codelaborative%20-%20New%20User.jpg)

Activity diagram van New User

<!-- ### Admin


### Project leader -->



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




