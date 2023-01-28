## Introduction

- Extends Kubernetes to hosts at the edge
- Supports networking, app deployment and metadata sync between cloud and edge
- Uses MQTT to allow edge devices to access through edge nodes
- Use KubeEdge to deploy compute-intensive apps e.g., ML apps to the edge allowing for larger volumes of data to be processed near the data source

### Architecture

- Cloud
  * K8S API server
  * EdgeController = extended k8s controller managing edge nodes and pods metadata
  * DeviceController = extended k8s controller managing devices
  * CloudHub = web socket server watching changes at cloud side, caching and sending messages to EdgeHub
- Edge
  * EdgeHub = web socket client interacting with Cloud e.g., syncing cloud-side resource updates to the edge and reporting edge-side host and device status to the cloud
  * Edged = agent on edge nodes that manages containerized apps
  * EventBus = MQTT client to interact with MQTT servers for pub sub
  * ServiceBus = HTTP client to interact with HTTP servers allowing HTTP client capabilities to components of cloud to reach HTTP servers running at edge
  * DeviceTwin = stores device status and syncing device status to the cloud
  * MetaManager = message processor between edged and edgehub

### Getting Started

- [Source](https://kubeedge.io/en/docs/)
- Requirements
  * K8S cluster in the cloud
  * Container runtime on edge nodes
- Deploy using `keadm`
  * Install `keadm` [CLI](https://github.com/kubeedge/kubeedge/releases)
  * Setup cloud side (KubeEdge master node)
    + Run `keadm init --advertise-address=<exposed IP> --profile version=v1.21.1 --kube-config=/path/to/kubeconfig`
    + Above will deploy the `cloudcore` Helm chart to the k8s cluster in the cloud
    + Run `kubectl get all -n kubeedge` to verify `cloudcore` has installed successfully (pod, service, deployment)
  * Setup edge side (KubeEdge worker node)
    + `keadm gettoken` on cloud side to get token for joining edge nodes
    + `keadm join --cloudcore-ipport=<exposed ip>:10000 --token=<token> --kubeedge-version=<version>`
    + `systemctl status edgecore` to ensure EdgeCore is running successfully
  * Deploy demo on edge nodes
    + Verify that we have an edge node that is ready via `kubectl get node`
```
# kubectl get node
NAME                 STATUS   ROLES                  AGE     VERSION
ecs-8f95             Ready    agent,edge             5m45s   v1.22.6-kubeedge-v1.12.0
kind-control-plane   Ready    control-plane,master   13m     v1.23.4
```
    + To deploy an nginx pod on an edge node:
```
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
  nodeSelector:
    "node-role.kubernetes.io/edge": ""
EOF
```
    + We can see the Pod is deployed to the edge node
```
# kubectl get pod -owide
NAME    READY   STATUS    RESTARTS   AGE   IP           NODE       NOMINATED NODE   READINESS GATES
nginx   1/1     Running   0          11s   172.17.0.2   ecs-8f95   <none>           <none>
```
    + At this point a KubeEdge cluster is running successfully