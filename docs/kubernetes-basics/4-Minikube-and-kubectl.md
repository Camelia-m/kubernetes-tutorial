## Minikube and Kubectl

### Minikube
A local Kubernetes cluster for testing and development.
- Runs both Master and Worker processes on a single node
- Creates a virtual machine on your laptop
- Comes with Docker pre-installed
- Requires a hypervisor for virtualization
- Automatically installs kubectl as a dependency
**Common Commands:**
```shell
minikube start          # Start the cluster
minikube status         # Check cluster status
minikube delete         # Delete the cluster
```
### Kubectl
The way to interact with cluster. a command line tool
create any component or anything needs to communicate with cluster through api server. for that, we can use UI like dashboard, kubernetes api
or a command tool which is kubectl. this is most powerful kubernetes client.
kubectl is not just for minikube. If we use cloud, hybrid cluster, we use kubectl as well
```
- minikube start  --> it starts a kubernetes cluster
- kubectl get nodes --> Get status of nodes
- minikube status --> get minikube status --> host: Running, kubelet: Running, apiserver: Running, kubeconfig: Configured
- kubectl version --> give both client and server version
- minikube delete --> to delete cluster
- kubectl get pod --> no pod
- kubectl get services --> one default service with type=ClusterIP
- we don't have any command for creating pod. because we create deployment, an abstraction over Pods.
- kubectl create deployment nginx-depl --image=nginx
- kubectl get deployment --> blueprint for creating pods, most basic configuration for deployment (name and image to use), rest default
- kubectl get pod
- kubectl get replicaset --> replicaset is managing the replicas of a Pod
- Deployment manages a replicaset, Replicaset manages all replicas of that pod, pod is an abstraction of container
- kubectl edit deployment nginx-depl --> we get auto-generated configuration file with default values
- after editing deployment, if we get pod --> we can see the previous one is terminating and new one creating.
- kubectl describe pod-name
- kubectl logs pod-name
- kubectl exec -it pod-name --bin/bash --> get the terminal of application container (-it means interactive terminal): here we can run any command in the terminal of application. and exit at the end
- kubectl delete deployment name
- kubectl get nodes|pod|services|replicaset|deployment
- kubectl apply -f nginx-deployment.yaml
- touch nginx-deployment.yaml --> to create file
- kubectl describe service nginx-service --> to see how service is correctly connected to the pod. It consist of Endpoint (172.17.0.6:8080, the ip and port of pod). to validate it: kubectl get pod -o wide --> to see ip and port of pod
- kubectl delete -f deployment.yaml
```