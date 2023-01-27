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
- Deploy using kubeadm