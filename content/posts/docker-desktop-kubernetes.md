---
title: "Running Kubernetes Locally with Docker Desktop"
date: 2026-12-04
draft: false
tags:
  - docker
  - kubernetes
  - devops
  - containers
---

## What I Practiced

Today I enabled Kubernetes in Docker Desktop and deployed an NGINX application to a local cluster. This is a useful way to learn Kubernetes without creating a cloud account or paying for cloud resources.

Docker Desktop runs the cluster on my computer. It is for local learning and testing, not a production or cloud-hosted cluster.

## Enable the Local Cluster

In Docker Desktop, open **Settings → Kubernetes**, enable Kubernetes, and select **Apply & Restart**. Wait for Kubernetes to finish starting. Enabling or disabling this local cluster is done in Docker Desktop; `kubectl` is used to manage resources inside it.

In Windows PowerShell, check the available contexts, select Docker Desktop, and verify the current context and cluster:

```powershell
kubectl config get-contexts
kubectl config use-context docker-desktop
kubectl config current-context
kubectl cluster-info
kubectl get nodes
```

The node was ready:

```text
NAME                    STATUS   ROLES           VERSION
desktop-control-plane   Ready    control-plane   v1.37.0
```

## Deploy NGINX

Create a Deployment using the public NGINX image:

```powershell
kubectl create deployment my-app --image=nginx
kubectl get deployments
kubectl get pods
```

The Deployment created a Pod, and it reached `Running` with `1/1` containers ready. A Deployment manages the Pod so Kubernetes can maintain the requested application.

## Open the App Locally

A Pod is not directly exposed outside the cluster. Create a ClusterIP Service, then forward a port from the computer to that Service:

```powershell
kubectl expose deployment my-app --type=ClusterIP --port=80 --target-port=80
kubectl get services
kubectl port-forward service/my-app 8080:80
```

Keep the port-forward command running and open [http://localhost:8080](http://localhost:8080) in a browser. Press **Ctrl+C** in PowerShell to stop port forwarding.

To inspect the resources together:

```powershell
kubectl get deployments,pods,services
```

## Clean Up

Stop port forwarding with **Ctrl+C**, then remove the Kubernetes resources when finished:

```powershell
kubectl delete service/my-app deployment/my-app --ignore-not-found
```

To stop the local cluster, turn off **Enable Kubernetes** under **Docker Desktop → Settings → Kubernetes**, then select **Apply & Restart**. Disabling Kubernetes stops the cluster and removes its workloads.

## Key Takeaways

- Docker Desktop can run a local Kubernetes cluster for learning.
- A Deployment manages application Pods.
- A Service provides a stable endpoint for Pods inside the cluster.
- `kubectl port-forward` provides temporary local access without exposing the app publicly.
- Local Kubernetes is separate from a managed cloud service such as Amazon EKS.
