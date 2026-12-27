DEVOPS CAPSTONE PROJECT


Submitted By:-

Name: Mohana Priya R
Roll Number: 230701191
Batch: 2027

Project Title: DevOps Capstone Project


Question 2: Docker Basics

1) Display Docker Version and System Information

Commands:
docker --version
docker info

 - Displays the installed Docker version and system configuration.

![alt text](<DevOps Capstone-Sceenshorts/q2-version.png>)
![alt text](<DevOps Capstone-Sceenshorts/q2-inspect.png>)

2. Run an Nginx Container in the Background

Command:
sudo docker run -d --name web-test -p 8081:80 nginx

- Runs an Nginx container in the background with host port 8081 mapped to container port 80.

![alt text](<DevOps Capstone-Sceenshorts/q2-nginx.png>)
![alt text](<DevOps Capstone-Sceenshorts/q2-running.png>)

3. List, View Logs, Open Shell and Inspect Container

Commands:
sudo docker ps
sudo docker logs web-test
sudo docker exec -it web-test bash
ls
cat /etc/os-release
exit
sudo docker inspect web-test

 - Lists the container, displays logs, opens its shell and shows detailed container information, including its IP address.


![alt text](<DevOps Capstone-Sceenshorts/q2-logs.png>)

4. Stop, Restart and Remove the Container

Commands:
sudo docker stop web-test
sudo docker start web-test
sudo docker restart web-test

- Performs basic container lifecycle operations.

![alt text](<DevOps Capstone-Sceenshorts/q2-remove.png>)

5. Difference Between Image and Container


- Docker Image: A read-only template used to create containers.
- Docker Container: An instance of an image that runs an application.

Question 3: Docker Image Management:

1. Pull Python and Nginx Images

Commands:
sudo docker pull python:3.12-slim
sudo docker pull nginx:alpine
sudo docker images

- Downloads the Python and Nginx images from Docker Hub and lists the available images

![alt text](<DevOps Capstone-Sceenshorts/q3-pull-images.png>)
![alt text](<DevOps Capstone-Sceenshorts/q3-image-list.png>)

2. Compare Python Image Sizes

Commands:
sudo docker pull python:3.12
sudo docker images

 - Compares the sizes of python:3.12 and python:3.12-slim. The slim image contains fewer packages and is smaller.

 ![alt text](<DevOps Capstone-Sceenshorts/q3-image-size.png>)

 3. Display and Pull an Image Using Its Digest

Commands:
sudo docker image inspect python:3.12-slim --format='{{index .RepoDigests 0}}'

- Displays the unique image digest and uses it to pull the exact image version.

![alt text](<DevOps Capstone-Sceenshorts/q3-image digest.png>)
![alt text](<DevOps Capstone-Sceenshorts/q3-pull-digest.png>)

4. Explain the Risk of Using the Latest Tag

 - Using the latest tag in production is risky because it may point to a newer image version with unexpected changes, compatibility issues or bugs.

 ![alt text](<DevOps Capstone-Sceenshorts/q3-latest-tag.png>)


Question 4: Docker Image Build and Push 

1. Create a Dockerfile
Command:
vim Dockerfile

 - Creates a Dockerfile to define the application image using Python 3.12-slim.

 ![alt text](<DevOps Capstone-Sceenshorts/q4-project-files.png>)

 2. Configure Dockerfile

Dockerfile:
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

RUN useradd -m appuser && \
    mkdir -p /data && \
    chown -R appuser:appuser /app /data

COPY --chown=appuser:appuser app.py .

ENV DATA_DIR=/data

USER appuser

EXPOSE 5000

CMD ["python", "app.py"]

 - Installs dependencies before copying application code to enable layer caching. Runs the application as a non-root user with write access to /data.

 3. Create a .dockerignore File

Command:
vim .dockerignore
code:
__pycache__/
*.pyc
.env
.venv/
venv/
.git/
.gitignore
screenshots/
README.md

 - Excludes unnecessary files from the Docker build context

 4. Build and Run the Docker Image

Commands:
sudo docker build -t hello-app:v1 .
sudo docker run -d --name hello-container -p 5000:5000 hello-app:v1
curl http://localhost:5000
sudo docker exec hello-container whoami

- Builds the first image, runs the container, tests the application and verifies that it runs as a non-root user.

![alt text](<DevOps Capstone-Sceenshorts/q4-build-v1.png>)
![alt text](<DevOps Capstone-Sceenshorts/q4-container-running.png.png>)
![alt text](<DevOps Capstone-Sceenshorts/q4-curl-test.png>)

Build Version 2 and Check Layer Caching
Commands:
sudo docker build --progress=plain -t hello-app:v2 .
sudo docker history hello-app:v2

- Builds the updated application image and checks which build layers are reused from cache.

![alt text](<DevOps Capstone-Sceenshorts/q4-build-v2.png>)
![alt text](<DevOps Capstone-Sceenshorts/q4-image-history.png>)

6. Tag and Push the Image to Docker Hub
Commands:
sudo docker login
sudo docker tag hello-app:v2 YOUR_DOCKERHUB_USERNAME/hello-app:v2
sudo docker push YOUR_DOCKERHUB_USERNAME/hello-app:v2

 - Tags the image with the Docker Hub repository name and pushes it to Docker Hub.

 ![alt text](<DevOps Capstone-Sceenshorts/q4-dockerhub-login.png>)
 ![alt text](<DevOps Capstone-Sceenshorts/q4-dockerhub-push.png>)

 Question 5: Docker Volumes :

1. Create a Named Volume

Commands:
sudo docker volume create hello-data
sudo docker volume ls
sudo docker volume inspect hello-data

 -Creates and inspects a Docker volume for persistent application data.
 ![alt text](<DevOps Capstone-Sceenshorts/q5-volume-inspect.png>)

2. Run the Application with a Named Volume
Commands:
sudo docker run -d --name hello-volume1 -p 5000:5000 -v hello-data:/data hello-app:v2

curl http://localhost:5000
sudo docker exec hello-volume1 cat /data/visits.txt

- Mounts the named volume at /data and checks the application visit count.

![alt text](<DevOps Capstone-Sceenshorts/q5-volume-mounted.png>)
![alt text](<DevOps Capstone-Sceenshorts/q5-before-recreate.png>)

3. Recreate the Container Using the Same Volume
Commands:
sudo docker stop hello-volume1
sudo docker rm hello-volume1

sudo docker run -d --name hello-volume2 -p 5000:5000 -v hello-data:/data hello-app:v2

sudo docker exec hello-volume2 cat /data/visits.txt
- Reuses the same volume with a new container to verify that application data is retained.
![alt text](<DevOps Capstone-Sceenshorts/q5-after-recreate.png>)

4. Test a Bind Mount
Commands:
echo "Hello from host" > host-test.txt

sudo docker run -d --name bind-test -v "$PWD":/workspace -w /workspace python:3.12-slim sleep infinity

sudo docker exec bind-test cat /workspace/host-test.txt
- Shares the project directory from the host with the container. A host-created file can be accessed inside the container.

![alt text](<DevOps Capstone-Sceenshorts/q5-bind-mount.png>)

5. Compare Named Volumes and Bind Mounts

- Named Volume: Managed by Docker and suitable for persistent application data.
- Bind Mount: Uses a specific host directory and is useful for sharing source code and configuration files.

Question 6: Docker Networking 

1. Create a Custom Bridge Network

Commands:
sudo docker network create --driver bridge hello-net
sudo docker network ls
sudo docker network inspect hello-net

- Creates a custom bridge network that allows containers to communicate with each other.

![alt text](<DevOps Capstone-Sceenshorts/q6-network-create.png>)
![alt text](<DevOps Capstone-Sceenshorts/q6-network-inspect.png>)


2. Run the First Container on the Custom Network

Command:
sudo docker run -d --name web1 --network hello-net hello-app:v2
sudo docker ps

- Runs the first application container on the custom network without publishing a host port.

3. Run the Second Container and Test Connectivity
Commands:
sudo docker run -d --name web2 --network hello-net hello-app:v2

sudo docker exec web2 python -c "import urllib.request; print(urllib.request.urlopen('http://web1:5000').read().decode())"


 - Tests communication between two containers using the container name web1. Custom bridge networks support automatic DNS resolution.

 ![alt text](<DevOps Capstone-Sceenshorts/q6-custom-network-test.png>)

 4. Test Containers on the Default Bridge Network
Commands:
sudo docker stop web1 web2
sudo docker rm web1 web2

sudo docker run -d --name web1 --network bridge hello-app:v2

sudo docker run -d --name web2 --network bridge hello-app:v2

sudo docker exec web2 python -c "import urllib.request; print(urllib.request.urlopen('http://web1:5000').read().decode())"


-  On the default bridge network, automatic container-name DNS resolution is not provided. Therefore, accessing web1 by name fails.



![alt text](<DevOps Capstone-Sceenshorts/q6-default-bridge-test.png>)

Question 7: Docker Compose

1. Create Docker Compose Configuration
Files:
vim docker-compose.yml
vim .env
- Creates the Docker Compose YAML file and environment file to configure the application services.
![alt text](<DevOps Capstone-Sceenshorts/q7-compose-.ymlfiles.png>)
![alt text](<DevOps Capstone-Sceenshorts/q7-compose-.envfiles.png>)

2. Validate the Compose Configuration
Command:
sudo docker compose config

 -  Validates the Compose configuration and displays the resolved settings.

 ![alt text](<DevOps Capstone-Sceenshorts/q7-compose-config.png>)

 Start the Services
Commands:
sudo docker compose up -d
sudo docker compose ps

 - Starts the configured containers in the background and displays their status.
 ![alt text](<DevOps Capstone-Sceenshorts/q7-compose-ps.png>)

 4. View Container Logs

Command:
sudo docker compose logs

 - Displays logs generated by the Compose services.
 ![alt text](<DevOps Capstone-Sceenshorts/q7-compose-logs.png>)

 5. Test Application Connectivity

-  Verifies that the application services can communicate and return the expected response.


![alt text](<DevOps Capstone-Sceenshorts/q7-web1&web2-response.png>)

6. Stop Services and Remove Volumes
Command:
sudo docker compose down -v

 -Stops and removes the Compose containers, networks and associated named volumes.

 ![alt text](<DevOps Capstone-Sceenshorts/q7-compose-down-volume.png>)

 Question 8: Kubernetes Cluster Setup

1. Check Kubernetes Client Version
Command:
kubectl version --client
 - Displays the installed Kubernetes client version.

2. Check Cluster Information
Command:
kubectl cluster-info
![alt text](<DevOps Capstone-Sceenshorts/q8-kubectl-version & cluster-info.png>)

3. Check Kubernetes Nodes and System Pods
Commands:
kubectl get nodes
kubectl get pods -n kube-system


- Displays the available cluster nodes and system pods with their status.

![alt text](<DevOps Capstone-Sceenshorts/q8-nodes&sys-pods.png>)

4. Create a Namespace
Commands:
kubectl create namespace capstone
kubectl get namespaces

![alt text](<DevOps Capstone-Sceenshorts/q8-namespace.png>)

5. Check Minikube Version
Command:
minikube version

![alt text](<DevOps Capstone-Sceenshorts/q8-minikube-version.png>)


Question 9: Kubernetes Deployments and Services
1. Create a Deployment YAML File
File: deployment.yaml

 - Defines a Kubernetes Deployment to manage the Hello application pods using the Docker Hub image.

![alt text](<DevOps Capstone-Sceenshorts/q9-deployment-yaml.png>)


2. Deploy the Application
Commands:
kubectl apply -f deployment.yaml -n capstone
kubectl get deployments -n capstone
kubectl get pods -n capstone


 - Creates the deployment and verifies that the application pods are running.

 ![alt text](<DevOps Capstone-Sceenshorts/q9-deployment-pods.png>)

 3. Scale the Deployment
Command:
kubectl scale deployment hello-app --replicas=4 -n capstone
kubectl get pods -n capstone

![alt text](<DevOps Capstone-Sceenshorts/q9-scale-four.png>)

4. Create a Kubernetes Service
File: service.yaml

Commands:
kubectl apply -f service.yaml -n capstone
kubectl get services -n capstone

![alt text](<DevOps Capstone-Sceenshorts/q9-service-yaml.png>)
![alt text](<DevOps Capstone-Sceenshorts/q9-service.png>)

5. Perform Rolling Update and Rollback
Commands:
kubectl set image deployment/hello-app hello-app=rkmohanapriya/hello-app:v3 -n capstone
kubectl rollout history deployment/hello-app -n capstone
kubectl rollout undo deployment/hello-app -n capstone

-Updates the application image using a rolling update, checks deployment history and rolls back.

![alt text](<DevOps Capstone-Sceenshorts/q9-rolling-update.png>)
![alt text](<DevOps Capstone-Sceenshorts/q9-rollout-history.png>)
![alt text](<DevOps Capstone-Sceenshorts/q9-rollback.png>)

6. Verify Pod Replacement

![alt text](<DevOps Capstone-Sceenshorts/q9-pod-replacement.png>)

Question 10: Kubernetes Persistent Volumes and ConfigMaps
1. Create Persistent Volume and Persistent Volume Claim
Files: pv.yaml and pvc.yaml

Commands:
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml -n capstone
kubectl get pv
kubectl get pvc -n capstone

![alt text](<DevOps Capstone-Sceenshorts/q10-pv-pvc.png>)
![alt text](<DevOps Capstone-Sceenshorts/q10-pvc-created.png>)
![alt text](<DevOps Capstone-Sceenshorts/q10-pvc-yaml.png>)

2. Create a ConfigMap
File: configmap.yaml

Commands:
kubectl apply -f configmap.yaml -n capstone
kubectl get configmap -n capstone

- Stores application configuration separately from the application container image.
![alt text](<DevOps Capstone-Sceenshorts/q10-configmap-yaml.png>)

3. Mount ConfigMap and PVC in Deployment
File: deployment.yaml

Command:
kubectl apply -f deployment.yaml -n capstone
kubectl describe pod -l app=hello-app -n capstone

![alt text](<DevOps Capstone-Sceenshorts/q10-deployment-volume 1.png>)
![alt text](<DevOps Capstone-Sceenshorts/q10-deployment-volume 2.png>)
![alt text](<DevOps Capstone-Sceenshorts/q10-configmap-mounted.png>)
![alt text](<DevOps Capstone-Sceenshorts/q10-pvc-mounted.png>)

4. Verify Storage and Configuration

![alt text](<DevOps Capstone-Sceenshorts/q10-before&afterrecreate.png>)

Question 11: Ansible Playbook – Docker Application Deployment

1. Create Inventory File
File: inventory.ini

Content:
[local]
localhost ansible_connection=local

![alt text](<DevOps Capstone-Sceenshorts/q11-inventory.png>)

2. Create Application Files
Files: app.py, requirements.txt, Dockerfile

 - Creates a Python Flask application and its Docker configuration

 ![alt text](<DevOps Capstone-Sceenshorts/q11-app-files.png>)

 3. Create Ansible Playbook
File: deploy.yml

- Defines tasks to create the application directory, copy files, build a Docker image and run the application container on port 5002.

![alt text](<DevOps Capstone-Sceenshorts/q11-deploy-yml.png>)

4. Validate and Execute the Playbook
Commands:
ansible-playbook -i inventory.ini deploy.yml --syntax-check

ansible-playbook -i inventory.ini deploy.yml --ask-become-pass
![alt text](<DevOps Capstone-Sceenshorts/q11-syntax-check.png>)
![alt text](<DevOps Capstone-Sceenshorts/q11-first-run.png>)

5. Verify Application and Idempotency
Commands:
curl http://localhost:5002

ansible-playbook -i inventory.ini deploy.yml --ask-become-pass

![alt text](<DevOps Capstone-Sceenshorts/q11-app-test.png>)
![alt text](<DevOps Capstone-Sceenshorts/q11-second-run.png>)

Q12: Jenkins Simple Pipeline (13 Marks)

1. Install Python Virtual Environment

Installed Python 3, python3-venv, pip, curl and Git on the Jenkins server.

sudo apt-get update
sudo apt-get install -y python3 python3-venv python3-pip curl git

2. Create Application and Test File

Created app.py, requirements.txt and test_app.py.

The Flask application displays a greeting on the / route. The test uses a temporary DATA_DIR to test the application.

Files:

app.py

requirements.txt

test_app.py

3. Create Jenkinsfile

Created a declarative Jenkinsfile with five stages:

4. Configure Jenkins Pipeline

Created a Pipeline job named Q12-Python-Pipeline.

![alt text](<DevOps Capstone-Sceenshorts/q12-console-output.png>)
![alt text](<DevOps Capstone-Sceenshorts/q12-build-success.png>)
![alt text](<DevOps Capstone-Sceenshorts/q12-jenkins-config.png>)
![alt text](<DevOps Capstone-Sceenshorts/q12-project-files.png>)
![alt text](<DevOps Capstone-Sceenshorts/q12-python-venv.png>)
![alt text](<DevOps Capstone-Sceenshorts/q12-stage-view.png>)