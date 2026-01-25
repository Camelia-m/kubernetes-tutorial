## YAML Configuration File in Kubernetes
Each configuration file has 3 parts:
1. metadata of that component: name, labels
2. specification: attribute of "spec" are specific to the Kind.
3. status:Automatically generated and added by kubernetes. status show how desired and actual status are same. for example the nubmer of replicas
   where does K8s get this status data? It comes from etcd
   where to store configuration files? in the application code or its own git repository
- template:
    - it has its own "metadata" and "spec" section
    - it is applied to the pod
    - blueprint for a pod: port, image, name of container
- Labels and Selector:
    - Pods get the label through the template blueprint.
    - This label is matched by the "matchLabels" in selector
    - The labels in metadata of component is for connection between "service" and "deployment"
- ports
    - there is ports in both Pod (of deployment file) and service
    - "Port" in service is the port that application is accessible and "targetPort" to which pod it should forward the request (Port that Pod is listening on)

- kubectl get deployment deployment-file-name -o yaml --> it returns updated deployment yaml file consist of "status" part that is added by kubernetes