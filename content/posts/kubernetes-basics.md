---
title: "Kubernetes Basics: Pods, Nodes, Services, and EKS"
date: 2026-12-03
draft: false
tags:
  - kubernetes
  - devops
  - eks
  - containers
---

## Overview

Kubernetes is a container orchestration platform for deploying, scheduling, scaling, and maintaining applications. It continuously reconciles the state of a cluster with the state declared in configuration. This guide covers core architecture and resources, including workloads, namespaces, Services, Deployments, and Amazon EKS.

**Kubernetes** is a container orchestration platform. It maintains the desired state of an application, schedules containers onto machines, restarts failed containers, supports scaling, and provides networking.

The Docker container is the application package. Kubernetes decides where that container runs and how it is exposed and managed.

## How Kubernetes Works

The workflow is:

1. Create a YAML manifest that describes the desired state.
2. Send it to the Kubernetes API server with `kubectl`.
3. The API server validates and stores the configuration.
4. Controllers and the scheduler work to match actual state with desired state.
5. The node runtime starts containers and kubelet reports Pod status.

For example, if a Deployment requests three replicas and one Pod fails, Kubernetes creates a replacement Pod.

## Kubernetes Architecture

### Control Plane

The control plane manages the cluster:

- **API server:** receives requests from users and cluster components.
- **etcd:** stores cluster configuration and state.
- **Scheduler:** assigns Pods to suitable nodes.
- **Controller manager:** runs controllers that maintain desired state.
- **Cloud controller manager:** integrates Kubernetes with a cloud provider.

### Worker Nodes

Worker nodes run application workloads:

- **Kubelet:** receives Pod instructions and manages containers.
- **Container runtime:** runs containers, such as containerd.
- **Kube-proxy:** manages network routing for Services.
- **Pods:** run one or more containers.

```text
Control plane
├── API server
├── etcd
├── Scheduler
└── Controller manager

Worker nodes
├── Node 1
│   ├── Kubelet
│   ├── Container runtime
│   └── Pods
└── Node 2
    ├── Kubelet
    ├── Container runtime
    └── Pods
```

## Important Kubernetes Objects

### Pod

A **Pod** is the smallest deployable unit. It normally contains one container, but it can contain multiple related containers.

Containers in a Pod share the Pod's network and IP address. They can communicate over `localhost` and are scheduled onto the same node.

Pods are usually created and replaced by a Deployment rather than created directly.

### Node

A **node** is a machine in the cluster:

- A control-plane node runs Kubernetes management components.
- A worker node runs application Pods.

In Amazon EKS, worker nodes can be EC2 instances or AWS-managed Fargate infrastructure.

### Namespace

A **namespace** is a virtual partition inside a cluster. It can separate teams, applications, or environments:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

```sh
kubectl create namespace production
kubectl get pods -n production
```

Namespaces do not replace network policies or IAM security boundaries.

### Deployment

A **Deployment** describes the desired application state, including replicas and updates. It creates and manages ReplicaSets, and the ReplicaSets maintain the required number of Pods.

### ConfigMap

A **ConfigMap** stores non-sensitive configuration:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: python-api-config
  namespace: production
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
```

### Secret

A **Secret** stores sensitive values. In AWS production environments, prefer AWS Secrets Manager or AWS Systems Manager Parameter Store with a secrets integration.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: python-api-secret
  namespace: production
type: Opaque
stringData:
  API_KEY: "replace-in-production"
```

## Kubernetes Services

A **Service** provides a stable network endpoint for a changing set of Pods.

### ClusterIP

This is the default Service type. It is reachable only inside the cluster and is useful for internal communication.

```yaml
spec:
  type: ClusterIP
```

### NodePort

This exposes a Service on a port on every node, generally in the `30000–32767` range.

### LoadBalancer

This creates a cloud load balancer. On AWS, it can provision an Elastic Load Balancing load balancer.

```yaml
spec:
  type: LoadBalancer
```

### ExternalName

This maps a Kubernetes Service name to an external DNS name.

### Ingress

Ingress provides HTTP and HTTPS routing based on hostnames and URL paths. It requires an Ingress controller, such as AWS Load Balancer Controller on EKS.

```text
Internet
   |
AWS Load Balancer
   |
Ingress
   |
Service
   |
Pods
```

## Sample Deployment for the Python API

A complete example for the FastAPI image is available at:

```text
examples/kubernetes/python-api.yaml
```

It includes:

- A `production` namespace
- A ConfigMap
- A Secret
- A Deployment with three replicas
- CPU and memory requests and limits
- Readiness and liveness probes
- A rolling-update strategy
- A LoadBalancer Service
- A non-root container security context

Before applying it, replace the placeholder image and API key:

```yaml
image: <account-id>.dkr.ecr.ap-south-1.amazonaws.com/python-api:1.0
```

Deploy and inspect the application:

```sh
kubectl apply -f examples/kubernetes/python-api.yaml
kubectl get all -n production
kubectl get pods -n production -o wide
kubectl get service python-api -n production --watch
kubectl describe deployment python-api -n production
```

## Useful Daily Commands

### Cluster and Nodes

```sh
kubectl version
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl top nodes
```

### Workloads

```sh
kubectl get pods
kubectl get pods -A
kubectl get pods -n production
kubectl get pods -o wide
kubectl get deployments -n production
kubectl get replicasets -n production
kubectl get all -n production
kubectl describe pod <pod-name> -n production
```

### Deployments

```sh
kubectl apply -f python-api.yaml
kubectl delete -f python-api.yaml
kubectl scale deployment python-api --replicas=5 -n production
kubectl rollout status deployment/python-api -n production
kubectl rollout history deployment/python-api -n production
kubectl rollout undo deployment/python-api -n production
kubectl set image deployment/python-api python-api=python-api:2.0 -n production
kubectl rollout restart deployment/python-api -n production
```

### Logs and Debugging

```sh
kubectl logs <pod-name> -n production
kubectl logs -f <pod-name> -n production
kubectl logs --previous <pod-name> -n production
kubectl exec -it <pod-name> -n production -- sh
kubectl exec <pod-name> -n production -- curl localhost:8080/health
kubectl port-forward pod/<pod-name> 8080:8080 -n production
kubectl port-forward service/python-api 8080:80 -n production
kubectl get events -n production --sort-by=.lastTimestamp
```

### Configuration and Context

```sh
kubectl get configmaps -n production
kubectl get secrets -n production
kubectl get namespaces
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context-name>
```

## Deploy an Application on Amazon EKS

### Prerequisites

Install AWS CLI, `kubectl`, `eksctl`, Docker, and optionally Helm.

```sh
aws --version
kubectl version --client
eksctl version
docker version
```

Configure AWS credentials and verify the account:

```sh
aws configure
aws sts get-caller-identity
```

### Create an EKS Cluster

```sh
eksctl create cluster \
  --name learning-cluster \
  --region ap-south-1 \
  --nodegroup-name worker-nodes \
  --node-type t3.small \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 3 \
  --managed
```

Verify the cluster:

```sh
kubectl get nodes
kubectl get pods -A
```

### Push the FastAPI Image to Amazon ECR

```sh
aws ecr create-repository \
  --repository-name python-api \
  --region ap-south-1

aws ecr get-login-password --region ap-south-1 |
  docker login --username AWS --password-stdin \
  <account-id>.dkr.ecr.ap-south-1.amazonaws.com

cd examples/python-api
docker build -t python-api:1.0 .
docker tag python-api:1.0 \
  <account-id>.dkr.ecr.ap-south-1.amazonaws.com/python-api:1.0
docker push \
  <account-id>.dkr.ecr.ap-south-1.amazonaws.com/python-api:1.0
```

Update the manifest image field, then deploy:

```sh
kubectl apply -f examples/kubernetes/python-api.yaml
kubectl rollout status deployment/python-api -n production
kubectl get service python-api -n production
```

The Service displays an AWS load balancer address after provisioning. Open:

```text
http://<load-balancer-address>
http://<load-balancer-address>/docs
http://<load-balancer-address>/health
```

For development, port forwarding can avoid creating an external load balancer:

```sh
kubectl port-forward service/python-api 8080:80 -n production
```

## Clean Up

Delete the application:

```sh
kubectl delete -f examples/kubernetes/python-api.yaml
```

Delete the EKS cluster and its managed node group:

```sh
eksctl delete cluster \
  --name learning-cluster \
  --region ap-south-1
```

## Key Takeaways

- A Pod is the smallest Kubernetes deployment unit.
- A Node provides CPU and memory for Pods.
- A Namespace organizes and isolates resources within a cluster.
- A Deployment maintains replicas and performs rolling updates.
- A Service provides stable network access to Pods.
- EKS runs Kubernetes on AWS and integrates with AWS networking and IAM.
- Use resource requests and limits, health probes, rolling updates, and least-privilege settings in production deployments.
