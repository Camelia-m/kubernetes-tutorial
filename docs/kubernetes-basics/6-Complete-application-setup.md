## Complete Application Setup with Kubernetes Components
In this demo application:
- Internal Service: for MongoDB Pod
- Mongo express to connect to DB. to connect to the DB, it needs credential (username and password).
- ConfigMap to keep DB url
- Secret contains credential
- External Service: to access Mongo express through browser

Request comes from browser ---> go to External Service (Mongo Express) ---> forward to Mongo Express Pod
---> connect to internal service (Mongo DB) getting DB url from ConfigMap ---> forward to MongoDB Pod (Authenticate request with credential from Secret)

### Create MongoDB Deployment & Service & Secret
-  kubectl get all --> get all components inside the cluster
- create mongDB-deployment.yaml: add containerPort and environment variables :
  ```yaml
    env:
       - name: MONGO_INITDB_ROOT_USERNAME
         valueFrom: 
       - name: MONGO_INITDB_ROOT_PASSWORD
         value:
  ```
- Create secrets (Secret lives in K8s, not in the repository):
  ```yaml
      apiVersion: v1
      kind: Secret
      metadata:
        name: mongodb-secret
      type: Opaque # default for arbitrary key-value pairs 
      date:
        mongo-root-username: sfjsjgkhg=
        mongo-root-password: fjljkhjohhk13
  ```
- Storing data in a Secret component doesn't automatically make it secure. There are build-in mechanism (like encryption) for basic security, which are not enabled by default.
- So --> ech -n 'username' | base64 --> it return encrypted data. then put value to secret.yaml
- Secret must be created before the deployment: kubectl apply -f secret.yaml .
- Then Secret can be referenced now in Deployment:
  ```yaml
    env:
       - name: MONGO_INITDB_ROOT_USERNAME
         valueFrom: 
          name: mongodb-secret
          key: mongo-root-username
       - name: MONGO_INITDB_ROOT_PASSWORD
         valueFrom:
          name: mongodb-secret
          key: mongo-root-password
  ```
- kubectl apply -f deployment.yaml
- create internal service for mongoDB:
- ```yaml
    apiVersion: v1
    kind: Service
    metadata:
        name: mongodb-service
    spec:
        selector:
          app: mongodb  #find the pod with this name in deployment
        ports:
          - protocol: TCP
            port: 27017 # service port
            targetPort: 27017 # container port
    ```
- kubectl apply -f service.yaml (service and deployment can be in one file mongo.yaml and separate them with "---")
- kubectl get service

### Create Mongo Express Deployment & Service & ConfigMap
- For mongo express we should tell it MongDB address (Internal Service) to connect it and also which credential mongoDB authenticate
```yaml
    spec:
      containers:
        - name: mongo-express
          image: mongo-express
          ports:
            - containerPort: 8081
          env:
            - name: ME_CONFIG_MONGODB_ADMINUSERNAME
              valueFrom:
                secretKeyRef:
                  name: mongodb-secret
                  key: mongo-root-username
            - name: ME_CONFIG_MONGODB_ADMINPASSWORD
              valueFrom:
                secretKeyRef:
                  name: mongodb-secret
                  key: mongo-root-password
            - name: ME_CONFIG_MONGODB_SERVER
              value: # Read from ConfigMap ... so keep it incomplete
```
- create ConfigMap mongo-configmap.yaml :
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mongodb-configmap
data:
  database_url: mongodb-service  # name of the service
```
- Complete value in mongo express deployment:
```yaml
- name: ME_CONFIG_MONGODB_SERVER
  valueFrom:
    configMapKeyRef:
      name: mongo-configmap
      key: database_url
```
- Create configMap first: kubectl apply -f mongo-configmap.yaml
- Then create deployment: kubectl apply -f mongo-express.yaml
- kubectl get pod, kubectl logs

- Final step is to access mongo express from the browser. so we need external service for mongo express
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo-express-service
spec:
  selector:
    app: mongo-express
  type: LoadBalancer
  ports:
    - protocol: TCP
      port: 8081
      targetPort: 8081
      nodePort: 30000
```
- How to make it an external service
    - ``` type: LoadBalancer ``` --> but internal service also acts as a loadbalancer
    - ``` nodePort: 30000 ``` -->  Port for external IP address. It has range. It must be between 30000-32767
- kubectl apply -f mongo-express.yaml (consist both of deployment and service)
- kubectl get service:
    - mongodb-service type is ClusterIP
    - mongo-express-service type is LoadBalancer.
- for assigning external_ip to the external service, this command should be run:
    - minikube service mongo-express-service --> by executing this, the browser window will get opened.
```
any request from the UI terminal ---> Mongo Express External Service
---> Mongo Express Pod ---> Mongo DB Internal Service 
---> Mongo DB Pod
```