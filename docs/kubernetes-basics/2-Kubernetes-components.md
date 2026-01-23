## Kubernetes Components

### Nodes and Pods
**Node:** A physical or virtual machine (server) in the cluster.
**Pod:** The smallest and most basic component in Kubernetes
- Abstraction layer over containers
- Typically runs one containerized application per Pod
- Each Pod receives its own IP address for communication
- When a Pod dies, a new IP address is assigned (necessitating the Service component)

### Service and Ingress
**Service:** A permanent IP address attached to each Pod.
- The lifecycle of Pods and Services are independent
- External Service: Makes applications accessible from outside the cluster (e.g., web browsers)
- Internal Service: Keeps components like databases inaccessible from outside

**Ingress:** Routes external traffic into the cluster.
- Provides friendly URLs (e.g., https://my-app.com) instead of IP addresses (e.g., https://10.108.20.10:8080)
- Request flow: Browser → Ingress → Service → Pod

### ConfigMap and Secrets
**ConfigMap:** External configuration for applications.
- Stores non-sensitive configuration data (e.g., database URLs)
- Changes can be made without rebuilding the application
- Avoids hardcoding configuration in application code

**Secret:** Similar to ConfigMap but for sensitive data.
- Stores credentials and passwords
- Data is encoded in base64 format (not plain text)
- Important: Built-in security mechanisms are not enabled by default
- Both ConfigMap and Secret connect to Pods

### Volumes
**Purpose:** Persist data beyond Pod lifecycles.
- Attaches physical storage to Pods
- Storage can be local or remote (cloud storage, external storage)
- Note: Kubernetes does not manage data persistence automatically; you must configure it

### Deployment
**Deployment:** Blueprint for creating and managing Pods.
- Enables high availability through replicas (duplicated Pods)
- All replicas connect to the same Service
- Provides two main functionalities:
 - Permanent IP addressing
 - Load balancing across Pod replicas

### Key Concepts
- Pod is an abstraction of containers
- Deployment is an abstraction of Pods
- You work with Deployments, not directly with Pods
- Scale Pods up or down as needed
- Limitation: Databases cannot be replicated via Deployment due to data synchronization issues

### StatefulSet
**StatefulSet:** For stateful applications and databases.
- Used for applications like MongoDB, Elasticsearch, MySQL
- Handles data synchronization between replicas
- Rule of Thumb:
  - Use Deployment for stateless applications
  - Use StatefulSet for stateful applications and databases