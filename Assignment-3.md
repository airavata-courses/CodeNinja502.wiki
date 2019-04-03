# Assignment 3

#### Project Description: A portal to showcase projects/work using posts and people can seek advice or help from experts in the corresponding fields. Connect with the best. This portal can also be used as a project portfolio. Showcase your portfolio and get hired.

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
|         4000   |   |     |
|         8000  |    |      |
|         10000  |   | 

**Results for Login Microservice (3 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |   |     |
|         8000  |    |      |
|         10000  |   | 

**Results for Fetch Microservice (3 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |   |     |
|         8000  |    |      |
|         10000  |   | 

**Results for Upload Microservice (3 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |   |     |
|         8000  |    |     |
|         10000  |   | 


**Results for Frontend (5 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |   |     |
|         8000  |    |      |
|         10000  |   | 

**Results for Login Microservice (5 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |   |     |
|         8000  |    |      |
|         10000  |   | 

**Results for Fetch Microservice (5 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |   |     |
|         8000  |    |      |
|         10000  |   | 

**Results for Upload Microservice (5 Replicas)**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         4000   |   |     |
|         8000  |    |     |
|         10000  |   | 