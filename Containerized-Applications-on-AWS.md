# Introduction

Containers provide a standard way to package your application's code, configurations, and dependencies into a single object. Containers share an operating system that's installed on the server. They run as resource-isolated processes, and are designed to provide quick, reliable, and consistent deployments—regardless of environment. For more information about containers and their benefits, see 
[Containers Deep Dive](https://aws.amazon.com/getting-started/deep-dive-containers/#:~:text=Containers%20provide%20a%20standard%20way,consistent%20deployments%2C%20regardless%20of%20environment.).

Containers rely on two features of the Linux kernel:
1. `cgroups:` are used to **limit the resources** available to a container, like CPU and memory.
2. `namespaces:` create a view of the operating system that is **isolated** to your container.

For more information about how namespaces and control groups (cgroups) work with containers, see 
[What are Namespaces and cgroups, and how do they work? ](https://www.nginx.com/blog/what-are-namespaces-cgroups-how-do-they-work/)
on the NGINX blog.


In 2015, Docker and other industry leaders came together to form the Open Container Initiative (OCI). The purpose of the OCI is to create standards for container formats and runtimes. For more information about the OCI, see [About the Open Container Initiative](https://opencontainers.org/about/overview/). For more information about Docker, see the [Docker documentation](https://docs.docker.com/).

**Benefits of containers**

1. **Optimization of resource utilization**:  You can fit multiple, lightweight containers on a single virtual machine, and increase the efficiency and density of your resources.

1. **Automation**: The standard packaging and interaction with containers can make it easier to automate software development lifecycle tasks, such as building, deploying, and scaling applications.

1. **Speed**: Containers are quick to run. You can start, scale, or delete containers in seconds.

1. **Scalability**: Because containers facilitate microservices architectures, you can meet demand by using containers to scale out horizontally both quickly and efficiently.

1. **Increased developer productivity**: Developers can spend less time on operations and environment debugging, and spend more time on application development.

1. **Code portability**: Having confidence that your workload will behave consistently across environments is one of the major benefits of containers.

For more information about the benefits and use cases for using containers on AWS, see 
[Containers at AWS.](https://aws.amazon.com/containers/)

**Virtual Machines Vs Containers:**

[[https://github.com/rajeshamdev/aws/blob/main/images/VMVsContainers.png]]


# Docker Basics

For more information about the basic components of the Docker platform and how they work together, see 
[Docker overview](https://docs.docker.com/get-started/overview/).

## Docker Architecture

1. **Docker daemon**: The Docker daemon runs on a host and listens for API calls to manage Docker objects. For example, if you want to build an image, run a container, or create a volume, you can use the Docker command line interface (CLI) to create the request. The request will then be submitted to the Docker daemon to be managed.

1. **Docker CLI**: The Docker command line interface (CLI) is the client interface for interacting with Docker objects. The Docker CLI is how you issue commands to Docker to build your containers, run your containers, or stop your containers.

1. **Dockerfile**: A Dockerfile is a text document that contains instructions on how to build your container image. A Dockerfile includes instructions for what base layer to use (for example, whether you want to use a minimal version of Linux or use an image that has preinstalled software, such as a database engine). Other instructions include running commands in the container, or copying your application data, dependencies, and configurations into the container. For more information, see 
[Best Practices for writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/).

1. **Docker image**: A container image is created when you run the build command from the Docker CLI and it follows the instructions in a Dockerfile. A container image is made up of a series of read-only layers, with one writable layer on top where files can be added, modified, or deleted. Each layer is created from an instruction in the Dockerfile. 

1. **Image registry**: An image registry is a repository where you can store container images. You can store the images either publicly or privately. From the repository, images can be pulled and deployed, or used by other developers. 


[[https://github.com/rajeshamdev/aws/blob/main/images/docker-architecrure.png]]


How do I store data in my container?

For more information about how to store data with Docker containers, see 
[Managing data in Docker.](https://docs.docker.com/storage/)


**Contents of a Dockerfile**:

For more information about Dockerfile instructions, see [Dockerfile reference](https://docs.docker.com/engine/reference/builder/).

    FROM: Defines the base image. All the instructions that follow are run in a container launched from the base image.
    WORKDIR: Sets the working directory for the subsequence instructions.
    ENV: Sets environment variables.
    COPY: Copies files and directories into the container image.
    RUN: Runs commands in the new container. This instruction commits a new layer on top of the present layer.
    CMD: Sets the default command to run when the container is launched.
    EXPOSE: Is used to document the containers that the port exposes.

**Docker commands**

For more information, see the full reference for the [docker base command](https://docs.docker.com/engine/reference/commandline/docker/).

1. **docker build**: Builds an image from a Dockerfile. In the demonstration, we pass -t to tag the image that’s created.

1. **docker run**: Creates and starts a container. In the demonstration, we use -p to expose ports, -e to set environment variables, and -v to bind mount volumes.

1. **docker exec**: Runs a command in a running container.

1. **docker stop**: Stops a container.

1. **docker rm**: Removes a container. Use -f to force the remove.


**Basic components of the Docker platform and how they work together**: [Docker overview](https://docs.docker.com/get-started/overview/).


1. **Docker daemon**:  The Docker daemon runs on a host and listens for API calls to manage Docker objects. For example, if you want to build an image, run a container, or create a volume, you can use the Docker command line interface (CLI) to create the request. The request will then be submitted to the Docker daemon to be managed.

1. **Docker CLI**: The Docker command line interface (CLI) is the client interface for interacting with Docker objects. The Docker CLI is how you issue commands to Docker to build your containers, run your containers, or stop your containers.

1. **Dockerfile**: A Dockerfile is a text document that contains instructions on how to build your container image. A Dockerfile includes instructions for what base layer to use (for example, whether you want to use a minimal version of Linux or use an image that has preinstalled software, such as a database engine). Other instructions include running commands in the container, or copying your application data, dependencies, and configurations into the container. For more information, see
[Best Practices for writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/).

1. **Docker image**: A container image is created when you run the build command from the Docker CLI and it follows the instructions in a Dockerfile. A container image is made up of a series of read-only layers, with one writable layer on top where files can be added, modified, or deleted. Each layer is created from an instruction in the Dockerfile. 

1. **Image registry**: An image registry is a repository where you can store container images. You can store the images either publicly or privately. From the repository, images can be pulled and deployed, or used by other developers. 

1. **Storing data in container**: See [Managing data in Docker.](https://docs.docker.com/storage/)


What is an image registry?
An image registry is a repository where you can store container images. From this registry, both DevOps tools and people can pull down container images to run, deploy, or expand on. Image registries can be public or private. Public registries are useful for providing images that can be used as base images for software development. For example, if your company provided a database engine, you could host images with the database software preinstalled on it. Your customers could then use these images as base images to expand on, which would make it easier for them to get their software up and running. Private registries are useful in situations where you don’t want to expose container images to the public, which is often the case with proprietary software.

Docker Hub
Docker Hub is a popular repository for container images. It offers a variety of sources for container images that you can use, including images from container community developers, open-source projects, and software vendors. For more information about Docker Hub, see 
[Docker Hub](https://www.docker.com/products/docker-hub/)
.

Amazon ECR
Amazon Elastic Container Registry (Amazon ECR) is a private, container image registry. With Amazon ECR, you can create multiple repositories to store and share your container images. To make it easier to deploy your containerized application, Amazon ECR integrates with other AWS services—such as Amazon Elastic Container Service (Amazon ECS), Amazon Elastic Kubernetes Service (Amazon EKS), and AWS Lambda.

Amazon ECR Public
Amazon ECR also offers a highly available repository for your public images. You can create a repository for your authenticated AWS Identity and Access Management (IAM) identities to push to a public image repository. Thus, an unauthenticated user with or without an AWS account can pull from your public repository. For more information and to see a searchable list of public repositories, see the 
[Amazon ECR Public Gallery](https://gallery.ecr.aws/)
.

AWS App Runner
AWS App Runner provides a way to run your containerized application on AWS infrastructure. You only need to supply a container image or application source to App Runner. App Runner creates all the infrastructure needed to host your application, and it also supplies you with an HTTP endpoint. App Runner serves your application with end-to-end encryption. As load increases, it will also scale within parameters that you define.