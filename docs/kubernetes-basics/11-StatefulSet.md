## StatefulSet
it is used specificly for stateful applications
example of stateful applications:
- databases: mongoDB, elasticsearch, ...
- applications that store data to keep trace of its state (each request is not handled separately)

consider a node.js application (stateless) connects to mongoDB (stateful):
- the application depends on most up-to-date/state in mongoDB.
- stateless app uses deployment that it allows you to replicate your app
- stateful use statefulSet component for deployment.it is possible to replicate stateful app. Both manage Pods based on container specification
- Storage configuration is same for both of them
- replicating stateful applications is more difficult

Consider you have a mysql database pod that handles requests from a java application (my-app):
- you scale java app using 3 pods (replicas: 3)
- in parallel you want to scale mysql DB to handle more requests from the app
- For database:
    - create and delete Pods at the same time is not possible
    - Pods can't be randomly addressed. because the replica Pods are not identical. each pod has its own identity in top of its blueprint.
    - That is what makes statefulSet different from deployment. In deployment, Pod's id is random but in stateful Pods have identity(sticky identity for each pod).
    - Pods are created from same specification, but not interchangeable.
    - New pod replaced with old one, it keeps its identity
- Why pods in statefulSet are interchangeable?
    - in scaling database application, one pod is used for reading and writing. But other added pods couldn't write as well. because of data consistency.
    - The Pod that is allowed to write, is call Master and others are workers.
    - The Pods don't use the same physical storage. So they need continuously synchronizing of the data.
- Data will be lost when all Pods die. There is a best practice data persistence for stateful applications. with persistence storage data will survive even when all Pods die. Because Persistent Volume lifecycle isn't ties to other component's lifecycle.
- And the way is configuring PV for statefulSet.
- As each Pod has its own data storage(Persistent Volume) which include synchronized data, but also the state of the Pod
- When a Pod dies, PV is attached to the new Pod.
- Each Pod in statefulSet has 2 characteristics:
    - predictable pod name (mysql-0)
    - fixed individual DNS name (mysql-0.svc2)
- with these characteristics, when pod restarts:
    - IP address changes
    - name and endpoint stay same
- As for stateful application we should do a lot of configuration and synchronization, they are not perfect for containerized environment