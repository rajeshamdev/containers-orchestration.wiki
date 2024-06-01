# Introduction

Containers provide a standard package that allow you to wrap your application, dependencies, and its environment (configuration and dependent libraries) into an executable that can be reliably run anywhere that can host containers.

Containers rely on two features of the Linux kernel:
1. `cgroups:` are used to **limit the resources** available to a container, like CPU and memory.
2. `namespaces:` create a view of the operating system that is **isolated** to your container.

**Virtual Machines Vs Containers:**

[[https://github.com/rajeshamdev/aws/blob/main/images/VMVsContainers.png]]

