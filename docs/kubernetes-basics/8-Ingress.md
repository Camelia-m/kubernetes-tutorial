## Ingress
- External service vs. Ingress : by external servce we should use IP adress and port in browser. but with Ingress we can show it by domain name
- my-app pod --> my-app service (internal) --> my-app ingress
```yaml
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: myapp-ingress
spec: 
  rules:
    - host: myapp.com # forward request to the internal service
  http:
    path:
      -backend:
        serviceName: myapp-internal-service
        servicePort: 8080
```
- here is the configuration of internal service without nodePort and type: loadbalancer
```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-internal-service
spec:
  selector:
    app: myapp
  ports:
    protocol: TCP
    port: 8080 # servicePort in ingress
    targetPort: 8080
```

### How to configure Ingress in K8s cluster
- you need an implementation for Ingress which is Ingress Controller
- install ingress controller to evaluate and process Ingress rules
  ``` Ingress Controller Pod --> my-app ingress --> my-app service --> my-app pod ```
- the function of ingress controller is to
    - Evaluate rules defined in ingress
    - Manages redirections
    - entrypoint to cluster
    - many thirdParty implementation: from K8s itself:K8s Nginx Ingress Controller
- First you should clear the environment on which your cluster runs:
    - cloud service provider: They have their own out-of-box K8s solutions and own virtualized Load balancer. request from browser go to cloud load balancer. advantage: you don't have to implement load balancer.
    - Bare Metal: tou need to configure some kind of entrypoint
    - External proxy service: software or hardware. No server in K8s would be accessible outside kubernetes cluster.
- Ingress Controller in Minikube:
    - to install ingress controller in minikube: ``` minikube addons enable ingress ```
    - it automatically starts the K8s Nginx implementation of Ingress Controller.
    - then run: ``` get pod -n kube-system ``` --> you can see: nginx-ingress-controller
    - Create ingress rule that controller can evaluate:
  ```yaml
    apiVersion: networking.k8s.io/v1beta1
    kind: Ingress
    metadata:
      name: dashboard-ingress
      namespace: kubernetes-dashboard
    spec:
      rules:
        - host: dashboard.com
          http:
            paths:
              - backend:
                  serviceName: kubernetes-dashboard
                  servicePort: 80
  ```
- It redirects every request to dashboard.com to kubernetes-dashboard.
- Now how we should resolve IP address to host name?
    - kubectl apply -f dashboard-ingress.yaml
    - kubectl get ingress kubernetes-dashboard --> address is empty
    - to see IP address --> ``` kubectl get ingress kubernetes-dashboard --watch ```
    - get the address from above command and add it to ``` etc/hosts ``` and define mapping for it there.

### Ingress Default Backend
kubectl describe ingress dashboard-ingress -n kubernetes-dashboard --> there is   
an attribute called Default backend that is mapped to default-http-backend:80
This means that whenever a request comes to the kubernetes cluster, that is not mapped to any backend. There is no rule for mapping request to a service and this default backend is used to handle this request --> any request in browser : ``` Error 404: page not found ```
we should create an internal service with same name: ``` default-http-backend ``` and the port. also create a pod or app that send custom error message response

### Define multiple paths for same host
example: Google has one domain but many services
we want to design something similar. we can define multiple paths:
```yaml
rules:
  - host: myapp.com
    http:
      paths:
        - path: /analytics
          backend:
            serviceName: analytics-service
            servicePort: 3000
        - path: /shopping
          backend:
            serviceName: shopping-service
            servicePort: 8080
```
If instead of http://myapp.com/analytics and http://myapp.com/shopping, we want to have http://analytices.myapp.com and http://shopping.myapp.com, we should have more than one host.

### Configuring TLS Certificate - https://
```yaml
spec:
  tls:
    - hosts:
      - myapp.com
      secretName: myapp-secret-tls
    rules:
      - host: myapp.com
...
```
- myapp-secret-tls is the reference of tls that we should create in cluster:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: myapp-secret-tls # reference of secretName in Ingress
  namespace: default
data:
  tls.crt: base64 encoded cert
  tls.key: base64 encoded key
type: kubernetes.io/tls
```