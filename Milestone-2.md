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

We have created single pipeline for each service to build and test. Each pipeline is built using scripted pipeline which includes try-catch to ensure that the builds can be compiled and executed successfully on the Jenkins server. This prevents failed builds from being deployed on the production server. We saved server ip in Jenkins environment variable to make scripts reuseble. 

Each pipeline runs automatically when a commit is pushed to the respective branch. We perform poll SCM which checks for update every minute.
 
### Service registry and discovery using Zookeeper

After installing zookeeper on the server, we tried


 
## Improvements from Project 1

We worked on the front end to make it more user friendly. We also improved diet and fitness microservices to increase the security.

## Steps to run the project

* Jenkins Server is running at http://149.165.156.198:8080 (Please mail us for username and password).
* Add dummy commit to check develop branch to run Jenkins pipeline (pipeline names correspond to branch names)
* UI can be accessed on http://149.165.157.231:3000/
* To Deploy services to new service Environment variable needs to be changed on Jenkins server. 


## Challenges faced

Front-end 
***