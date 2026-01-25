## Helm
Helm changes a lot between versions, so: Understand the basic common principles and use cases
### What is Helm?
- As a Package manager for Kubernetes: A convinient way to package YAML files and distribute them in public and private repositories
  Imagine you want to deploy Elastic Stack for Logging in the cluster, you need a couple of components:
- Stateful Set: for stateful app
- ConfigMap: for external configuration
- Secret: for secret data
- K8s User with permissions
- couple of services

- Bund of YAML files called Helm Charts
- Create your own Helm Charts with Helm
- Push them to Helm Repository to make it available for others
- Download and use existing ones that other people pushed and made available in repository
1. First feature of Helm:
- We use them for Database Apps or Monitoring Apps
- For finding them: use helm search <keyword> or go to Helm Hub repository
- It has public and private (for organization) repositories

2. Second Feature of Helm Charts is Templating Engine:
- Imagine you have an application of microservices and deployment of these much services are same with only difference in application name, version or docker image name.
- you can define a common blueprint for all the microservices
- Dynamic values are replaced by placeholders
- Template YAML config:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: {{.Values.name}}
spec:
  containers:
    - name: {{ .Values.container.name }}
      image: {{ .Values.container.image }}
      port: {{ .Values.container.port }}
```
Then values.yaml file is:
```yaml
name: my-app
container:
  name: my-app-container
  image: my-app-image
  port: 9001
```
- It is Practical for CI/CD. because in your Build pipeline you can replace the values on the fly
- Another Use Case for Helm features: deploy same applications across different environments
- Consider use case you have your microservice application that you want to deploy on Development,Staging and Production Clusters
- instead of deploying the indiviual yaml files seperately in each cluster, you can package them to make your own application Chart

#### Helm Chart Structure
- Directory structure:
```  
    mychart/
      Chart.yaml
      values.yaml
      charts/
      templates
      ...
```
- mychart folder: name of chart
- Chart.yaml: meta info about chart like name, dependencies, version
- values.yaml: values for the template files
- charts folder: chart dependencies
- templates folder: the actual template files

- when you run helm install <chartname> --> Template files will be filled with the values from values.yaml
- Values injection into template files:
    - in values.yaml there are default values.
    - They can be overridden in different way: ``` helm intall --values=my-values.yaml <chartname>```
    - in your own values file, you don't need to set all values, just values that you want to be overridden
    - an alternative way: ``` helm install --set version=2.0.0 ```

3. Third feature of Helm: Release Management
- Helm Version 2 comes in two parts: Helm client(helm CLI) and server(Tiller)
    - Whenever you deploy  helm chart using ``` helm intall <chartname> ``` , helm client sends the yaml files to Tiller that actually has to run in kubernetes cluster.
    - Then Tiller executes this request and creates components from yaml files
    - The server keeps the track of all chart executions. Changes are applied to existing deployment instead of creating a new one.
    - In this way rollback is possible
    - Downside of Tiller:
        - Tiller has too much power inside k8s cluster: create, update and delete components
        - It makes a big security issue
- Helm Version 3: remove tillers. it solves the security Concern