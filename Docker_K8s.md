# Docker

## Basic Commands

## 1) Build with Docker
- Before building a docker image, ensure you have created a Docker file with the format:
  
```sh
  # syntax=docker/dockerfile:1

  FROM node:18-alpine
  WORKDIR /app
  COPY . .
  RUN yarn install --production
  CMD ["node", "src/index.js"]
  EXPOSE 3000
```

`N/B`: Change the commands as per the programming language used for the project.

- Build a docker image:

```sh
  docker build -t projectname .
```

`N/B`: For the image name, it is best to use the project name to avoid confusion. In addition to that, it creates an image with the tag (name) `projectname`.

- Run the container hosting the server component:

```sh
  docker run --name=projectname --rm --detach projectname
```

`N/B`: For the container name, it is best to use the project name to avoid confusion. In addition to that, it also starts a container named `projectname`.

- Inside the `projectname` container created previously, invoke the client binary:

```sh
  docker exec -it projectname /bin/client
```

`N/B`: For the container name, it is best to use the project name to avoid confusion. Moreover, it also starts a container named `projectname`.

- Stop the container after testing:

```sh
  docker stop projectname
```

## 2) Push the Docker image to Docker Hub
- First sign in to Docker Hub:

```sh
  docker login -u username
```

- Replace the image name:

```sh
  docker tag image_name username/image_name
```

- Push the image to Docker Hub:

```sh
  docker push username/image_name
```

---

- Start the app container using the specified image:

```sh
  docker run -dp 127.0.0.1:3000:3000 imagename
```

- List the containers:

```sh
  docker ps
```

- List the docker images:

```sh
  docker image ls
```

- Delete the Docker container:

```sh
  docker rm container_id
```

- Check the docker version:
```sh
  docker version
```

- Confirm Docker is installed and can pull images and run containers correctly:
```sh
  docker run --rm hello-world
```

## 3) Docker Compose
- Start a docker service using compose:

```sh
  docker compose up --build
```

- List the running containers:

```sh
  docker compose ps service_name
```

- View live backend logs:

```sh
  docker compose logs -f service_name
```

- Stop the docker containers & networks while preserving database volumes:

```sh
  docker compose down
```

- Stop the containers without removing them:

```sh
  docker compose stop
```

- Check the docker compose version:
```sh
  docker compose version
```

## 4) Docker Process
- Access/ Login the Docker container:
```sh
  docker exec -it <container> <command>
  docker exec -itn NameSpace Container_Name bash
```

---

# Kubernetes
> - Open-source cluster management and orchestration engine used to manage containerized applications on multiple hosts on the cloud platform. (Micro-PaaS)
> - Provides management functions for containerized applications such as:
>   - Resource scheduling
>   - Deployment and running
>   - Service discovery
>   - Capacity expansion

## Core Architecture
- `Cluster` - Collection of computing, storage, and network resources.
- `Master node` - Cluster control node responsible for scheduling, management, and control of the entire cluster. (Manages the worker nodes)
- `Worker node/ Node` - Other nodes in the cluster except the master node. Each is allocated some workloads (containerized apps) by the master node. 
- `Pod` - Minimum working unit of Kubernetes. Contains one or more related containers. Kubernetes schedules pods as an entity.
- 
- Pods can be used in either modes:
  - `One-container-per-pod (Single-container pod)` - Single container is encapsulated as a pod (Common Kubernetes mode). 
  - `Multi-container pod` - Encapsulates multiple containers that are closely related & need to share resources in one pod.
-
- `Kubelet` - Agent in the worker node.
- `Kubectl` - Tool.

## Commands
- Query the node:
```sh
  kubectl get node
```

- Query the node labels:
```sh
  kubectl get node --show labels
```
  
- Query the node log/ detailed node info:
```sh
  kubectl describe node Nodename
```

- Check the namespaces in tbe system:
```sh
  kubectl get namespace
  kubectl get pod -n Namespace
```

- Query all pods:
```sh
  kubectl get pods -A
```

- Query all pods including pod and node ip:
```sh
  kubectl get pods -Ao wide
```

- Query the deployment information:
```sh
  kubectl get deployment -n Namespace
```

- Query the service information/ services in the namespace:
```sh
  kubectcl get service -n Namespace
```

- Query the pod configuration:
```sh
  kubectl get pod Podname -n Namespace -o yaml
```

- Check the pod resource information/ service system version:
```sh
  kubectl describe pod Podname -n Namespace
```

- Query the pod log:
```sh
  kubectl logs Podname -n Namespace
```

- Access to the pod:
```sh
  kubectl exec -itn Namespace Podname bash
```

- Restart the pod:
```sh
 kubectl delete -n Namespace Podname
```

- View the service status:
```sh
  kubectl describe service Servicename -n Namespace
```
