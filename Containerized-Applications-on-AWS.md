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
