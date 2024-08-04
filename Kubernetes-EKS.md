
**Kubernetes**: The word Kubernetes comes from the Greek word for helmsman or pilot. In kubernetes icon,
we see a helm or a steering wheel of a ship. Kubernetes, as the platform acting as the pilot, field
workloads, while you set the destination.

**Definition**: Kubernetes is a portable, extensible, open-source platform for managing containerized
workloads and services that facilitate both declarative configuration and automation.

k8 is going to help with the deployment, maintenance, and scaling of your applications. We can interact
with k8 declaratively. A Kubernetes cluster runs on many nodes. To launch container on to worker nodes,
tell k8 every step that needs to be performed to deploy containers. Instead, I describe to k8
the desired state. Controllers observe the current state of the cluster and work to make the changes
needed to bring the system to the desired state. The desired state is described using k8 objects,
like Pods and services. States of these objects described in to a YAML file, and check these into source
control. Having my objects stored in to source control opens the door for a lot of good DevOps-type
practices. Source control now gives me a full paper trail of the history of changes made to the desired
state.

The k8 platform has been designed to be extensible. There are multiple locations in k8 that can be
configured to work with many extension points. The kubectl binary is how you spend most of your time
with the k8 API. The kubectl can be extended with plugins, like inserting your own form of authentication.
The API itself can be extended with a custom controller. With a custom controller, you add a new endpoint
to the Kubernetes API, and now you work with your new resource declaratively, just as you would with in-built
k8 resources. In fact, some of the core features of k8 are implemented as custom controllers.

AWS Controllers from k8 is an open-source project from AWS, which has been implemented as a custom controller
for AWS service resources. With AWS Controllers for k8 installed in a cluster, you can define and use AWS resources,
like an S3 bucket, directly from Kubernetes. There are many more forms of extensions for scheduling, storage, and
networking. k8 comes with a lot of power and flexibility. This also does come with a bit of a learning curve and
some operational overhead. Amazon Elastic Kubernetes Service (EKS) fully managed, 100-percent-upstream implementation
of k8 from AWS.


