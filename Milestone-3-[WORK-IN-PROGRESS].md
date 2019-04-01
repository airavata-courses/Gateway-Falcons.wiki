## Revised architecture diagram and user stories
Please refer [Home](https://github.com/airavata-courses/Gateway-Falcons/wiki)

## Task accomplished in this milestone

*  Containerized each service using Docker 
*  Setup Kubernetes Master-Slave integration
*  CI/CD using Apache Jenkins to build, test and deploy containers on Kubernetes Master
*  Performed fault tolerance steps using Kube Monkey (Kubernetes variant of Chaos Monkey) 
*  Added live location tracking functionality
*  Setup Cron jobs which call the services periodically
*  Perform load balancing testing on each microservice using JMeter
*  Added ECG, Sleep data and other additional tracking information on the website
*  Revamped the look and feel of the website 

## Detailed Information

### Containerized each  microservice service using Docker 

All the microservices were containerized using Docker and stored on DockerHub. These containers had all the configuration and secret files setup to ensure plug and play functionality on the Kubernetes service

### Setup Kubernetes Master-Slave integration

* We created a Kubernetes cluster. The master was setup on an Ubuntu 16.04 Quad flavor instance.
* We also setup 2 slave Kubeternes machines to run the containers in its pods.
* Kubernetes master handled the deploying of containers and the replicas on the slave nodes.

### CI/CD using Apache Jenkins to build, test and deploy containers on Kubernetes Master


Apache Jenkins runs a build whenever there is a new commit pushed to the microservice's branch, where the following steps are performed 
1. Clone the latest code
2. Install the necessary packages
3. Test the code
4. If tests failed, return Failure as Build Status
4. If tests pass, perform the deployment steps
5. Generate a new Docker container
6. Push the container to DockerHub
7. Deploy the new container on Kubernetes Server
8. Return Successful Build Status

### Performed fault tolerance steps using Kube Monkey (Kubernetes variant of Chaos Monkey) 

The work of Kube-Monkey is to terminate the pods randomly to see the effect of load balancing of the Kubernetes system
If we see the Kube monkey logs, we notice that it randomly kills different pods in the whitelisted namespaces at a scheduled time or periodic intervals. 
Kubernetes master then deploys new containers to ensure that the count of replicas is maintained
We can see the pods tables to understand that even before SIGTERM command is executed at the cluster i.e. the pods are killed, the new pod is already building and ready to accept the requests received by the microservice. 

### Added live location tracking functionality
A python scraper is written which runs every 1-2 mins scraping all the necessary information from the bike computing live tracking website. This is done, as no official API is provided for the developers to consume information. The information is stored on mLab's mongo database which is shown on the website and might be used for research

[Tyler]

### Setup Cron jobs which call the services periodically

[Praneta]

### Perform load balancing testing on each microservice using JMeter

[Praneta]

### Added ECG, Sleep data and other additional tracking information on the website

[Tyler]

### Revamped the look and feel of the website 

[Tyler]


### Revamped UI

To improve user experience we modified the front end. 

### CI/CD using Jenkins

We created the Docker containers as follow:
1. Backend Data Fetch Microservice
2. Backend Dropbox Microservice
3. React UI 
4. Diet Microservice 
5. Fitness Microservice
6. Backend Express Server
7. Kube Monkey
8. Fitbit Sleep Tracking Microservice

[Praneta]
[Tyler]


## Improvements from Project 1

* We worked on the front end to make it more user-friendly. We also improved diet and fitness microservices to increase security.
* The project need not be manually installed on one machine to be able to work completely and can be accessed from anywhere.
* We have embraced the distributed systems architecture to enhance the project's scalability and availability. 

## Steps to run the project
 

* Jenkins Server: http://149.165.170.222:8080 (Credentials have been mailed to the peer reviewers and AIs)

* Check KubeMonkey logs to see different microservices being terminated and check deployment logs to see how the respective pods were killed and new pods were spawned almost immediately.

* Check Kubernetes Dashboard

## Development Branches are as follows:

### DevOps 

**Branch URL**: https://github.com/airavata-courses/Gateway-Falcons/tree/dev-ops

**Purpose**: This branch contains all the different YAML files which were used for the deployment of different microservices including the front-end. It also contains configuration maps and deployment files for Kube Monkey which performs load balancing testing on the system

****


### Backend Server

**Branch URL**: https://github.com/airavata-courses/Gateway-Falcons/tree/server-dev

**Jenkins Pipeline Name**: BackEnd_Pipeline

**Jenkins Pipeline URL**: http://149.165.170.222:8080/job/BackEnd_Pipeline/

**Test URL**: http://149.165.168.185:30032/

**Purpose**: This server is built using the NodeJS Express Framework. It involves fetching data stored on the mongo databases received from the cron jobs. It also facilitates image management from the Media management microservice. This is the only point of contact for the front end of the application to fetch and send data.

****
### Backend Data Microservice

**Branch URL**: https://github.com/airavata-courses/Gateway-Falcons/tree/server-dev

**Jenkins Pipeline Name**: BackEnd_Pipeline

**Jenkins Pipeline URL**: http://149.165.170.222:8080/job/BackEnd_Pipeline/

**Test URL**: http://149.165.168.185:30072/

**Purpose**: This microservice transmits the data from database and sends it to the backend server. It is created to prevent the bottleneck creation on the backend server and avoid single point of failure on backend server.

****
### Backend Dropbox

**Branch URL**: https://github.com/airavata-courses/Gateway-Falcons/tree/server-dev

**Jenkins Pipeline Name**: BackEnd_Pipeline

**Jenkins Pipeline URL**: http://149.165.170.222:8080/job/BackEnd_Pipeline/

**Test URL**: http://149.165.168.185:30092/ [Tyler]

**Purpose**: [Tyler]

****

### Fitness Service
**Branch URL**: https://github.com/airavata-courses/Gateway-Falcons/tree/fitness-service

**Jenkins Pipeline Name**: FitnessPipeline

**Jenkins Pipeline URL**: http://149.165.170.222:8080/job/FitnessPipeline/

**Test URL**: http://149.165.168.185:30062/get 

**Purpose**: This microservice is developed in Python using the Flask framework. It runs as a cron job which fetches the latest diet data from Strava API. The data includes the outdoor activities performed recently by the user which can be Biking, Running, etc.


***
### Diet Service
**Branch URL**: https://github.com/airavata-courses/Gateway-Falcons/tree/diet-service

**Jenkins Pipeline Name**: Dietpipeline

**Jenkins Pipeline URL**: http://149.165.170.222:8080/job/Dietpipeline/

**Test URL**: http://149.165.169.72:5000/add

[Praneta]

**Purpose**: This microservice is developed in Python using the Flask framework. It runs as a cron job which fetches the latest diet data from the MyFitnessPal database. The data includes the number of calories, nutritional information, and food items.

***

### Fitbit Sleep Tracker
[Praneta]
**Branch URL**: 

**Jenkins Pipeline Name**: 

**Jenkins Pipeline URL**: 

**Test URL**: http://149.165.168.185:30052/getsleep

**Purpose**: 

***

### Front End

**Branch URL**: https://github.com/airavata-courses/Gateway-Falcons/tree/react-ui

**Jenkins Pipeline Name**: Front_End_Pipeline

**Jenkins Pipeline URL**: http://149.165.170.222:8080/job/Front_End_Pipeline/

**Test URL**: http://149.165.168.185:30042/

**Purpose**: This is the front end of the application which displays all the integrated output of the application

***


### Deploy Complete Application

We have also built a separate pipeline which can run all the individual pipelines and deploy the complete project on their respective production servers servers

**Jenkins Pipeline Name**: Deploy_Application

**Jenkins Pipeline URL**: http://149.165.170.222:8080/job/deploy_application/



## Challenges faced

**Dockerizing**
Each microservice was in a different programming language, we had to try different ways to build them to a container and deploy them to container along with the necessary credentials, configuration files and important information.  

**Kubernetes Setup**
We faced a lot of issues while setting up the Kubernetes cluster especially while adding slaves to the cluster. We had to start from scratch to get it working. 

**Kube Monkey**
We couldn't find enough documentation for Kube Monkey so faced a little difficulty while setting up the kube monkey, analyzing its actions and understanding its working.


**Front-end**

[Tyler]

**JMeter**

[Praneta]

**Cron Job container setup**
[Praneta]

***


