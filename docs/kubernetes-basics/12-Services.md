## Kubernetes Services
Services:
- Stable IP address
- LoadBalancing
- Loos coupling
- Withing & outside cluster
  Different types of services: ClusterIP Services, Headless Services, NodePort Services, LoadBalancer Services

### ClusterIP Services
- default type, No type specified in configuration file
- Consider a system with microservice app. and a side-car container to collect microservice logs.
- On the pod: port 3000 is for microservice container and port 9000 is for logging container.
- Pod gets IP address from Node's range.
- if you want to see IP addresses of Pods in the cluster : kubectl get pod -o wide
- Replicas of Pod hase same port and different IP address
- These microservices are accessible from browser. so we have ingress.
  ``` browser --> Ingress --> Service(ClusterIP and internal) --> pods```
- Service has IP (10.128.8.64) and port(3200) and is accessible for Ingress
- How does service know which pods to forward the request to?
    - Selector: Pods are identified via selectors
      in service yaml file:
  ```yaml
    spec:
      selector:
        app: microservice-one # Label of pod
  ```
  in deployment yaml file:
  ```yaml
    template:
      metadata:
        labels:
          app: microservice-one
  ```
So for example 3 replicas of pod have label microservice-one, same port and different IP (on different node). Between replicas, service selects randomly (load balancer)
- And which port to forward it to? when there are more than one open port (one for microservice another for logging)
    - TargetPort: 3000 in service

- For each service, K8s creates Endpoint Object with same name as service and keeps track of which Pods are the member/endpoints of the service.

- service port is arbitrary and targetPort must match the port, the container is listening at:
```yaml
  ports:
    - protocol: TCP
      port: 3200
      targetPort: 3000
```
- Now the microservice needs to connect to DB to process the request:
    - Pod talks to service (clusterIP) of database Pods
  ```yaml
    spec: 
      selector:
        app: mongodb
      ports:
        - name: mongodb # mongo-db exporter
          protocol: TCP
          port: 27017
          targetPort: 27017
        - name: mongodb-exporter # prometheus
          protocol: TCP
          port: 9216
          targetPort: 9216
  ```
### Headless Services
- Client wants to communicate with 1 specific Pod directly
- or Pods want to talk directly with specific Pod
- Use Case: Stateful applications like databases (For example to select Master Pod for writing to DB)
- Client needs to figure out IP address of each Pod
    - option 1: API call to K8s API Server: it returns the list of Pods and their IP addresses. But it make app too ties to K8s API and is inefficient
    - option 2: DNS Lookup for Service: returns single IP address (ClusterIP)
        - set ClusterIP to "Node": returns Pod IP address instead
      ```yaml
          apiVersion: v1
          kind: Service
          metadata:
            name: mongodb-service-headless
          spec:
            clusterIP: None # Headless ---> it will not assign the Cluster IP address to service
            selector:
              app: mongodb
            ports:
              - protocol: TCP
                port: 27017
                targetPort: 27017
              
      ```
- kubectl get svc:
  ``` mongodb-service-headless --> Cluste-IP : None```

### 3 Service type attributes
- ClusterIP (default)
- NodePort: creates a service that is accessible on a static port on each worker node in the cluster.
    - ClusterIP only accessible within cluster
    - External traffic has access to fixed port on each Worker Node.
    - Instead of ingress, request comes directly to worker node at the port that the service specificly defined
  ```yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: ms-service-nodeport
    spec:
      type: NodePort
      selector:
        app: microservice-one
      ports:
        - protocol: TCP
          port: 3200
          targetPort: 3000
          nodePort: 30008 #Predefined range: 30000 - 32767
  ```
    - the request will be sent to any replica pod with port: 30008 and any IP
    - NodePort service is not secure
- LoadBalancer:
    - service becomes accessible externally through a cloud providers LoadBalancer
    - Each cloud provider has its own native load balancer implementation and that is created and used whenever we create a load balancer service type
    - When we create a loadBalancer service, NodePort and ClusterIP Service are created automatically
  ```yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: ms-service-loadbalancer
    spec:
      type: LoadBalancer
      selector:
        app: microservice-one
      ports:
        - protocol: TCP
          port: 3200
          targetPort: 3000
          nodePort: 30010 #it is node port and is accessible only from load balancer
  ```
  ``` LoadBalnacer ---> ClusterIP Servcie ---> Pods ```
- LoadBalancer Service is an extension of NodePort Service
- NodePort Service is an extension of ClusterIP Service
- each service has cluster-IP (except headless)
- Just loadBalancer service has external-IP
- NodePort Service is NOT for external connection (it is for test not production)
- For an application accessible from browser: Configure Ingress or LoadBalancer (Cloud Provider)
