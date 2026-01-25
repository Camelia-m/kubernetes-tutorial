## Volumes
Components of Volume: Persistent Volume, Persistent Volume Claim, Storage
Consider we have a mysql pod and my-app
my-app update database. but when the pod restarted the data goes because kubernetes doesn't give you data persistence out of the box.
That is something that you explicitly have to configure for each application that need saving data between pod restart.
You need a storage that doesn't depend on the pod lifecycle.
When a pod die and a new one is started, it needs a storage that to get up-to-date
The storage should be available for all nodes.
Storage need to service even if cluster crashes
The usage of persistent storage is not for just database. some applications need to read or write data to directories

### Persistent Volume
- it is a cluster resource. just like ram and cpu to store data
- create it via YAML file.
- Where does this storage come from and who makes it available to the cluster: it can be in local disk of node or a nf server or a cloud-storage.
- You need to create and manage them by yourself
- Storage is external plugin to your cluster
- In below example we use nfs storage backend
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-name
spec:
  capacity:
    storage: 5Gi
  volumeMode: FileSystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Recycle
  storageClassName: slow
  mountOptions:
    - hard
    - nfsvers=4.0
  nfs:
    path: /dir/path/nfs/server
    server: nfs-server-ip-address
```
- This is another example that we use Google cloud as storage backend
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: test-volume
  labels:
    failure-domain.beta.kubernetes.io/zone: us-central-a__us-central-b
spec:
  capacity:
    storage: 400Gi
  accessModes:
    - ReadWriteOnce
  getPersistentDisk:
    pdName: my-data-disk # Google Cloud parameters
    fsType: ext4
```
- This is an example of local storage:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: example-pv
spec: 
  capacity:
    storage: 100Gi
  volumeMode: FileSystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: local-storage
  local:
    path: /mnt/disks/ssdl
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
          - key: kubernetes.ir/hostname
          operator: In
          values:
            - examole-node
```
- Type of volumes in kubernetes documentation: awsElasticBlockStore, azureDisk, azureFile, cephfs, cinder, configMap, csi, downwardAPI, emptyDir, fc(fibre channel), ...
- Persistent volumes are not namespaced. it means they are accessible to the whole cluster
- Local vs. Remote Volume Types:
    - Each volume type has its own use case
    - Local volume types violate 2. and 3. requirement for data persistence:
        - not Being tied to 1 specific node
        - not surviving cluster crashes
    - for db persistence use remote storage
### Persistent Volume Claim
- Who creates the Persistent Volumes and when?
    - They have to be already in the cluster before the  that depends on it created
    - There are 2 type of roles in k8s: admin that set up and maintain the cluster and kubernetes user that deploy app in cluster
    - Storage resource is provisioned by Admin. Admin configures the storage or create cloud-storage, and create the PV components from these storage backends(based on what developers need).
    - developers will know storage is there and can be used
    - developers have to explicitly configure the application yaml file to that "persistent volume component".
    - Applications has to claim the Persistent Volume. for doing that we should use another volume component: persistent volume claim(pvc).

- Create Persistent Volume Claim Component with yaml configuration file
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-name
spec:
  storageClassName: manual
  volumeMode: FielSystem
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```
- Then we should use the PVC in Pods configuration:
```yaml
volumes:
  - name: mypd
    persistentVolumeClaim:
      claimName: pvc-name #Reference to persistent volume claim
```
- now the pod and all containers inside it, have access to persistent volume:
    - Pod requests the volume through the PV claim.
    - Then Claim tries to find a volume in cluster.
    - Volume has the actual storage backend
    - Then the volume is mounted into the pod. Volume is mounted int Container.
- claims must be in the same namespace.
- Volume can be mounted into Container:
```yaml
spec:
  containers:
    - name: myfrontend
      image: nginx
      volumeMounts:
        - mountPath: "/var/www/html" # a path inside the container where Apps can access the mounted data
          name: mypd # here it says where to mount those in the containers
  volumes:
    - name: mypd # here Pod specifies what Volumes to provide
      persistentVolumeClaim:
        claimName: pvc-name
```
- ConfigMap and Secret are local volumes and are not created via PV and PVC, and manged by kubernetes itself.
- Consider the case you need configuration file for your prometheus pod or for Message broker service or Certificate file mounted inside your application. for both you need file available in your pod.
    - Create ConfigMap and/or Secret component
    - Then you can mount that into your pod/container
  ```yaml
    volumes:
      - name: config-dir
        configMap:
          name: bb-configmap
  ```
- Consider an elastic-app that needs configuration mounted through configMap, elastic certificate mounted as secret and it needs database storage (awsElasticBlockStore)
- You can configure all 3 inside your deployment:
```yaml
apiVersion: v1
kind: Deployment
metadata:
  name: elastic
spec:
  selector:
    matchLabels:
      app: elastic
  template:
    metadata:
      labels:
        app: elastic
    spec:
      containers:
        - image: elastic:latest
          name: elastic-container
          ports:
            - containerPort: 9200
          volumeMounts:
            - name: es-persistent-storage
              mountPath: /var/lib/data
            - name: es-secret-dir
              mountPath: /var/lib/data
            - name: es-secret-dir
              mountPath: /var/lib/secret
            - name: es-config-dir
              mountPath: /var/lib/config
      volumes:
        - name: es-persistent-storage
          persistentVolumeClaim:
            claimName: es-pv-claim # from aws block storage
        - name: es-secret-dir
          secret:
            secretName: es-secret
        - name: es-config-dir
          configMap:
            name: es-config-map
```

### Storage Class
It is a dynamic provisioner
We saw to persist data in kubernetes, admin needs to configure storage for the cluster, create Persistent Volumes
And developers can claim them using PVCs.
But consider cluster with 100 of applications. Developers need to ask admin to create persistent volume and create 100 PV for applications
That can be tidies and time-consuming
To make this process more efficient, there is 3rd component of Kubernetes that makes process more efficient.
Storage class creates provisions Persistent Volumes dynamically whenever PVC claims it.
Create Storage Class via YAML file:
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: storage-class-name
provisioner: kubernetes.io/aws-ebs # it tells kubernetes which provisioner to be used for specific storage platform or cloud provider to create persistent volume component
parameters:
  type: io1
  iopsPerGB: "10"
  fsType: ext4
```
- each storage backend has own provisioner that kubernetes provides it internally, kubernetes.io (internal provisioner)
- for others storage types, external provisioner that you have to explicitly find and use in storage class
- configure parameters for storage we want to request for PV

- Storage class like Persistent Volume (PV) requested by PVC(persistent volume claim)
- In PVC configuration file we add new attribute:
  ```yaml
    storageClassName: storage-class-name

- first Pod claims storage via PVC
- then PVC requests storage from SC
- SC creates PV that meets the needs of the Claim
