
I am creating dokcer image for this repository: https://github.com/Camelia-m/Payment-system

#### 1.To build the Docker image, run the following command:

```sh
docker buildx build -t payment-system:1.0.0 .
```

This command creates a local image named `payment-system` with the tag version `1.0.0`

#### 2.The following command tags the local image with your remote registry username, making it ready to push to the repository. Please replace `kameliamirkamali` with your current registry username for the following commands.
```shell
docker tag payment-system:1.0.0 kameliamirkamali/payment-system:1.0.0
```

#### 3.Make sure you log in to your registry in order to push the image.

```sh
docker push kameliamirkamali/payment-system:1.0.0
```
#### 3. start minikube to set up a local kubernetes:

```shell
 minikube start --driver=docker
```

#### 4.Run a simple Pod using an imperative command, although it is not recommended. In the future, we will learn other ways (i.e., declarative) to run pods.

- The following command runs a pod named `payment-system` with a single container in it. 
- The restart policy for the pod is determined by the `--restart` flag. 
- Legal values are `["Always", "OnFailure", "Never"]`. The default value is `"Always"`.

```sh
kubectl run payment-system --image=kameliamirkamali/payment-system:1.0.0 --restart=Never
```

#### 5. List all the pods in the current cluster using:

```sh
kubectl get pods
```

#### 6.The `describe` command shows details of a specific resource like a pod. It provides detailed information about a single pod, including its IP address and the node it is running on.

```sh
kubectl describe pod payment-system
```

#### 7. Use the following command to get the full JSON output of a pod. This is useful for debugging and understanding the pod's configuration and status in detail.

```sh
kubectl get pod payment-system -o json
```

#### 8.Kubectl can forward traffic from a node to a Pod, which is a quick way to communicate with a Pod from outside the cluster.

```sh
kubectl port-forward pod/payment-system 8080:80
```

Now, browse to `localhost:8080` in your browser.

#### 9. Use the following command to remove the pod and return your Kubernetes environment to a clean state:

```sh
kubectl delete pod payment-system
```

