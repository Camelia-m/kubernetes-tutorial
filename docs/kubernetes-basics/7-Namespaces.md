## Namespace
- Organize resources in namespaces
- It is virtual cluster inside a cluster
- 4 Namespaces per Default --> kubectl get namespace
    - Kubernetes-dashboard: only with minikube
    - kube-system: don't create or modify in kube-system. System processes, Master and Kubectl processes.
    - kube-public: publicely accessible data. A configmap, which contains cluster information.
    - kube-node-lease: It holds heartbeats of nodes. Each node has associated lease object in namespace. determine the availability of a node.
    - default: resources you create are located here.
- you can create namespace: kubectl create namespace my-namespace

### Why to use Namespaces?
- There is a default namespace. but if we put all components and resources in the default namespace is not good idea. So we group resources in Namespaces.
- For example to have: database namespace, monitoring, Elastic stack (kibana, ...), Nginx-Ingress
- for smaller projects up to 10 user, you don't need to create namespace.
- Namespaces are useful when different teams deploy on the same cluster. same name deployment but different configuration.
- Namespaces can be used when we have different environment in same cluster: staging and development (Resource sharing). The benefit of having different environment in same cluster is to re-use components in both.
- Another use-case is Blue/Green Deployment. In same cluster to have 2 different versions of production. one is active and other one is next version. In this case again they need to use same resources.
- Another usage is limiting access and resource in the cluster. for 2 teams with different namespaces in the same cluster, they have only access in their own namespace.
- In each namespace, we can limit the resources like CPU, RAM and Storage per namespace.

### Characteristics of Namespaces
- You can't access most resources from another namespace.
- The resource that you can share across namespaces is service.This is the way that you can use shared resources like Elastic-search, nginx, ...
- There are some components which can't be created within a namespace and live globally in a cluster. you can't isolate them: like persistance volume and node. to find all of them: kubectl api-resources --namespaced=false

### Create Components in Namespaces
- one way is in the command:
```
apply -f mysql-configmap.yaml --namespace=my-namespace
```
- another way is in configuration file
```yaml
metadata:
  name: mysql-configmap
  namespace: my-namespace
```

### Change active namespace
Change the active namespace with kubens. we should install this tool
- install kubectx
- then run this command: ``` kubens ``` --> this command show what is active the namespace: "default"
- change active namespace: ``` kubens my-namespace ```. Then by running ``` kubens ``` again, we can see active namespace is changed to "my-namespace"
