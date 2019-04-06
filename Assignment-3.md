# Assignment 3

#### Project Description: A portal to showcase projects/work using posts and people can seek advice or help from experts in the corresponding fields. Connect with the best. This portal can also be used as a project portfolio. Showcase your portfolio and get hired.

### Napkin Diagram
![Napkin Diagram](https://github.com/airavata-courses/CodeNinja502/blob/master/napkin2.jpg)
<br />
### Architecture<br />
![Revised Architecture Diagram](https://github.com/arswaroop/loginComponent/blob/master/Untitled%20Diagram.jpg)

### Updated Architecture Diagram<br />



# Tasks Accomplished
* Used Docker to containerize all the microservices.
* Configuration management, load balancing and automatic deployment of containerized applications using Kubernetes.
* Used JMeter for load test functional behavior and performance measurement. 


## Docker
All the microservices were containerized using Docker and all images are stored on DockerHub. The containers take care of all the dependencies of the microservice and provides a virtual environment to run the service.

## Kubernetes

### Kubernetes Configuration
All the services were automatically deployed on 3 instances using Kubernetes

## Performance Measurement using JMeter
The load testing was performed on all the microservies as well as the frontend.

**Results for Frontend (3 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   | 0.00  | 715.2   |
|         8000  |  0.00  |  1182.2    |
|         10000  |  37.47 | 1037.3

**Results for Login Microservice (3 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |  0.00 |  983.0   |
|         8000  |  0.00  |  1022.9    |
|         10000  |  60.1 | 1002.4

**Results for Fetch Microservice (3 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   | 2.58  | 25.3    |
|         8000  | 37.08   |  58.4    |
|         10000  | 40.02  | 65.04

**Results for Upload Microservice (3 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |  0.00 |  977.3   |
|         8000  |  0.00  | 1348.8    |
|         10000  |  77.26 | 799.0


**Results for Frontend (5 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   | 0.00  | 1059.9   |
|         8000  |  0.00  |  1180.8    |
|         10000  |  0.00 | 1501.1

**Results for Login Microservice (5 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   | 0.00  | 1398.6    |
|         8000  |  0.00  |  1771.9    |
|         10000  | 0.00  | 1481.7

**Results for Fetch Microservice (5 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |  0.00 | 92.9    |
|         8000  |  0.00  |  172.5    |
|         10000  |  0.00 | 172.7

**Results for Upload Microservice (5 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   | 0.00  | 1408.9    |
|         8000  | 0.00   |  1753.6   |
|         10000  | 0.00  | 2032.5


### Application Access/Testing
 - To access the application, go to [Main Page](http://149.165.171.60:30004/login)
 - Features to validate:
   - Any user should be able to sign up or login if the user already has an account.
   - Once the user has logged in, the user should be able to create a post either using text or by selecting an image from local system or both. After this the user should also select the tag from the drop down menu.
   - The user won't be allowed to create a post when both text and image are missing. 
   - After this step, the user should be able to see posts from other people (Project Feed).    