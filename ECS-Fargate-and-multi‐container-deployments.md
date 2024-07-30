
**Containers Orchestration Components**

**Control plane and the data plane**:

The control plane consists of the cluster control components that expose APIs and interfaces
to define, deploy, and manage the lifecycle of containers. For Amazon Elastic Container
Service (ECS), you interact with the control plane by using the 
[Amazon ECS API](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_Operations.html).

The **data plane** is the infrastructure that provides the capacity for containers to run, such as CPU, memory, network, and storage. 


**Amazon ECS**

Amazon ECS is a highly scalable and fast container-management service. You can use it to run,
stop, and manage containers on a cluster. With Amazon ECS, your containers are defined in a task
definition that you use to run an individual task or a task within a service. In this context,
a service is a configuration that you can use to run and maintain a specified number of tasks
simultaneously in a cluster. You can run your tasks and services on a serverless infrastructure
that's managed by AWS Fargate. Alternatively, for more control over your infrastructure, you can
run your tasks and services on a cluster of Amazon Elastic Compute Cloud (Amazon EC2) instances
that you manage. For more information about Amazon ECS, see 
[What is Amazon Elastic Container Service](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)


**Core concepts for Amazon ECS**

  * Cluster: A logical grouping of tasks or services. Your tasks and services are run on
    infrastructure that’s registered to a cluster, such as AWS Fargate nodes, EC2 instances, or
    remote virtual machines (VMs). For more information about clusters for Amazon ECS, see 
   [Amazon ECS clusters](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/clusters.html).

  * Container instances: A container instance is an EC2 instance that’s a part of your Amazon ECS
    cluster. A container instance isn’t the same as a task, which contains a running instance of
    your container. For more information about container instances, see 
   [Amazon ECS container instances](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_instances.html).

  * Container agent: The container agent allows container instances to connect to your Amazon ECS cluster.
    For more information about the Amazon ECS container agent, see 
    [Amazon ECS container agent](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_agent.html)

  * Task definition: A task definition contains configuration information for the containers you want to
    run on Amazon ECS. You need to create a task definition to run containers on Amazon ECS. Task definitions
    include parameters, such as the following:
     * The Docker image to use with each container in your task.
     * How much CPU and memory to use with each task or each container within a task.
     * The launch type to use, which determines the infrastructure where your tasks are hosted.
     * The Docker networking mode to use for the containers in your task.
     * The logging configuration to use for your tasks.
     * Whether the task should continue to run if the container finishes or fails.
     * The command the container should run when it’s started.
     * Any data volumes that should be used with the containers in the task.
     * The AWS Identity and Access Management (IAM) role that your tasks should use.

For more information about task definitions, see 
[Amazon ECS task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html).
   * Task: A task is a running instantiation of your task definition.
   * Service: A service runs a specified number of tasks simultaneously on your cluster. For more information about services, see 
[Amazon ECS services](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html)
