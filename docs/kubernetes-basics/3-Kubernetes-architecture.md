## Kubernetes Architecture
### Worker Node Processes
Every Worker Node must have three processes installed:
1. kubelet:
   - Receives scheduling instructions from the Scheduler
   - Executes requests and starts Pods with containers
   - Interacts with both containers and nodes    
2. kube-proxy:
   - Forwards requests from Services to Pods
   - Manages network communication within the cluster
3. Container Runtime:
   - Runs containers (e.g., Docker, containerd)

### Mater Node Processes
Every Master Node runs four processes:
1. Api server: cluster gateway that receive initial request to cluster or any query in the cluster. Acts as a gate
2. Scheduler: Schedule new pod, first go to API server and then to scheduler. instead of randomly assigning the node, it intelligently decides where to put the pod.it checks which node is less busy
3. Controller Manager: When the pods deis on any node, detect which pod died and reschedule it as soon as possible. It detects cluster state changes like crashing the pods. It sends request to scheduler. 
4. etcd: key-value store. it is cluster brain. every cluster changes get stored in etcd. how scheduler knows what resources are available? How the controller manage knows that the cluster state changed?

**Scaling:** Production clusters typically have multiple Master Nodes for redundancy.
Adding Nodes to the Cluster
- Provision a new server
- Install required processes (Master or Worker)
- Add the server to the cluster