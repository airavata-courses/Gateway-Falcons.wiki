## Revised architecture diagram and use stories
Please refer [Home](https://github.com/airavata-courses/Gateway-Falcons/wiki)

## Task accomplished

*  Revamped UI
*  CI/CD using Apache Jenkins
*  Service registry and discovery using Zookeeper

# Revamped UI

To improve user experience we modified the front end. 

### CI/CD using Jenkins

We created 6 Jetstream instances as follow:
1. Apache Jenkins server
2. Zookeeper and zookeeper API gateway server
3. Diet and fitness microservices
4. Media microservices
5. Main application server
6. React UI server

We have created a single pipeline for each service to build and test. Each pipeline is built using scripted pipeline which includes try-catch to ensure that the builds can be compiled and executed successfully on the Jenkins server. This prevents failed builds from being deployed on the production server. We saved server ip in Jenkins environment variable to make scripts reusable. 

Each pipeline runs automatically when a commit is pushed to the respective branch. We perform poll SCM which checks for update every minute.
 
### Service registry and discovery using Zookeeper

After installing Zookeeper on the server, we tried to create a Zookeeper REST application using zookeeper discovery package in java. But we faced some issues that we weren't able to resolve. We researched about Curator in Java and kazoo in python. We decided to implement the Zookeeper rest application in python using flask and kazoo. We created RegisterApplication(register_service branch) to register and deregister service. This application will be installed on each service to register and deregister itself.

## Improvements from Project 1

We worked on the front end to make it more user-friendly. We also improved diet and fitness microservices to increase security.

## Steps to run the project
 


## Challenges faced

Front-end 
***
### Deployment Issue
We are using some third-party APIs which require to store data manually before using the API to fetch request. While automating the deployment, we were facing issues to provide the input to the script. We fixed this issue by using except script.


