
The serverless compute such as AWS Lambda (with API Gateway) and Fargate was relatively easy to set up
and run the production level workloads. But ECS with EC2 as infrastructure is slightly involved and needs
debugging tools in the event of unexpected issues.

Lets walk through the debugging steps for an issue. I was trying to host a container for Golang REST API backend server
in multi-zone with Auto Scaling Group. Created an ECS cluster with a container instance (so one EC2 instance) in
two availability zones. EC2 Infra selected:

     ASG (Auto Scaling Group),
     On-demand
     Amazon Linux 2(kernel 5.10)
     t2.micro (1vCPU, 1GiB)
     ecsInstanceRole
     desired capacity min 2, max 4
     VPC. 2 public subnets. Security group with inbound ports 22, 80, 8080. Outbound ports 80 and 443 (this
     is required for EC2 initiated connections, for example, to install any package)
     Auto-assign public IP "On"


A service was created with my golang app container pushed to ECR (Elastic Container Registry) with 2 desired tasks.

ECS GUI reported:

       There was an error deploying gotask
       Resource handler returned message: "Error occurred during operation 'ECS Deployment Circuit Breaker was triggered'." (RequestToken: 
       0664244b-24a8-24dd-09f9-d2db796b6d16, HandlerErrorCode: GeneralServiceException)

ECS -> Services -> Service Name -> 

     service [test](https://us-east-2.console.aws.amazon.com/ecs/v2/clusters/dev/services/test?region=us-east-2)
     deployment ecs-svc/5582666653287178022 deployment failed: tasks failed to start.

     service [test](https://us-east-2.console.aws.amazon.com/ecs/v2/clusters/dev/services/test?region=us-east-2) was
     unable to place a task because no container instance met all of its requirements. The closest matching container-instance 
    [5efb64c4bba34de8840c4ae1131aadf2](https://us-east-2.console.aws.amazon.com/ecs/v2/clusters/dev/infrastructure/container-instances/5efb64c4bba34de8840c4ae1131aadf2?region=us-east-2
     has insufficient memory available. For more information, see the Troubleshooting section of the Amazon ECS Developer Guide.

