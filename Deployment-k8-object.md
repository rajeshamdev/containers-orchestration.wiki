**deployment object:** a k8 `Deployment` specification (spec) defines the desired state for a set of
Pods and manages the deployment and scaling of those Pods.

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: example-deployment
      labels:
        app: example-app
    spec:
      replicas: 3  # Number of pod replicas
      strategy:
        type: RollingUpdate  # Strategy type (can be RollingUpdate or Recreate)
        rollingUpdate:
          maxUnavailable: 1  # Maximum number of pods that can be unavailable during the update
          maxSurge: 1        # Maximum number of pods that can be created over the
      selector:
        matchLabels:
          app: example-app
    template:
      metadata:
        labels:
          app: example-app
      spec:
        containers:
        - name: example-container
          image: nginx:latest  # Container image to use
          ports:
          - containerPort: 80  # Port the container exposes
         resources:
           requests:
             memory: "64Mi"
             cpu: "250m"
           limits:
             memory: "128Mi"
             cpu: "500m"
        imagePullSecrets:
        - name: my-registry-key  # Optional secret for pulling images from private registries

Breakdown of the Specification:
 * **apiVersion: apps/v1**: Defines the API version used to manage the Deployment.
 * **kind: Deployment**: Specifies that this is a Deployment resource.
 * **metadata**: Contains metadata about the Deployment, such as its name and labels.
 * **spec**: Defines the desired state of the Deployment.
     * **replicas**: Number of Pod replicas to maintain.
     * **strategy**: Defines how updates to the Deployment should be managed.
       * **type**: Specifies the update strategy. Common values are:
          * **RollingUpdate**: Gradually replaces Pods with new ones.
          * **Recreate**: Terminates all existing Pods and then creates new ones.
      * **rollingUpdate**: (Applicable if type is RollingUpdate) Allows further customization of the rolling update process.
        * **maxUnavailable**: Specifies the maximum number of Pods that can be unavailable during the update.
          It can be an integer or a percentage.
        * **maxSurge**: Specifies the maximum number of Pods that can be created over the desired number of replicas
          during the update. It can be an integer or a percentage.
     * **selector**: Defines how the Deployment finds which Pods to manage. It matches Pods with the app: example-app label.
     * **template**: Describes the Pods to be created.
       * **metadata**: Labels for the Pods created by the Deployment.
       * **spec**: Specification for the Pod containers.
         * **containers**: List of containers in each Pod.
            * **name**: Name of the container.
            * **image**: Docker image to use for the container.
            * **ports**: List of ports to expose from the container.
            * **resources**: Requests and limits for CPU and memory resources.
         * **imagePullSecrets**: (Optional) Specifies a secret for accessing private container registries.
