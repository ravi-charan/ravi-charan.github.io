---
title: "Running Multiple Apps and Custom Pages on Local Kubernetes"
date: 2026-12-14
draft: false
tags:
  - kubernetes
  - docker
  - devops
---

This lesson builds on [Running Kubernetes Locally with Docker Desktop](/posts/docker-desktop-kubernetes/). It covers deploying a second web app, exposing it with a Service, and serving a custom HTML page from a ConfigMap.

## Check the Local Cluster

Make sure Docker Desktop Kubernetes is running and `kubectl` is using its context:

```powershell
kubectl config get-contexts
kubectl config use-context docker-desktop
kubectl get deployments,pods,services
```

If `docker-desktop` is not listed, check that Kubernetes is enabled and running in Docker Desktop before continuing.

## Deploy a Second Web App

Create a separate Deployment using the Apache HTTP Server image. The Deployment creates and manages a Pod:

```powershell
kubectl create deployment ravicharan --image=httpd:2.4
kubectl get deployments,pods
```

Expose it inside the cluster with a `ClusterIP` Service:

```powershell
kubectl expose deployment ravicharan --port=80 --target-port=80
kubectl get services
```

Forward a local port to the Service:

```powershell
kubectl port-forward service/ravicharan 8081:80
```

Keep the command running and open [http://localhost:8081](http://localhost:8081). Port forwarding is temporary and may need to be restarted after a Deployment rollout. Use a different local port for each app; for example, the NGINX app can use `8080` while Apache uses `8081`.

## Create a Custom HTML Page

Create an HTML file in the Windows temporary directory. Apache serves HTML; it does not convert Markdown headings such as `# Title` into formatted headings.

```powershell
@'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Ravi Charan</title></head>
<body>
  <h1>Hello from Ravi Charan</h1>
  <p>This page is managed through a Kubernetes ConfigMap.</p>
</body>
</html>
'@ | Set-Content -Path "$env:TEMP\ravicharan-index.html" -Encoding utf8
```

Store the file in a ConfigMap:

```powershell
kubectl create configmap ravicharan-page --from-file=index.html="$env:TEMP\ravicharan-index.html"
```

## Mount the ConfigMap into Apache

The Deployment is named `ravicharan`; its container is named `httpd`. Create a strategic merge patch to mount the ConfigMap as Apache's `index.html`:

```powershell
@'
spec:
  template:
    spec:
      volumes:
      - name: web-content
        configMap:
          name: ravicharan-page
      containers:
      - name: httpd
        volumeMounts:
        - name: web-content
          mountPath: /usr/local/apache2/htdocs/index.html
          subPath: index.html
'@ | Set-Content -Path "$env:TEMP\ravicharan-patch.yaml" -Encoding ascii

kubectl patch deployment ravicharan --type=strategic --patch-file="$env:TEMP\ravicharan-patch.yaml"
kubectl rollout status deployment/ravicharan
```

The rollout replaces the Pod so it can mount the ConfigMap. Refresh the browser page; if port forwarding stopped, run its command again. The ConfigMap keeps the page outside the replaceable container filesystem.

## Update the Page

Edit the local HTML file, then apply its contents to the existing ConfigMap and restart the Deployment:

```powershell
notepad "$env:TEMP\ravicharan-index.html"
kubectl create configmap ravicharan-page --from-file=index.html="$env:TEMP\ravicharan-index.html" --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deployment/ravicharan
kubectl rollout status deployment/ravicharan
```

The page is mounted with `subPath`, so restarting the Deployment is needed for ConfigMap updates to appear in the Pod.

## Verify and Clean Up

Inspect the resources:

```powershell
kubectl get deployments,pods,services
kubectl get configmap ravicharan-page
kubectl describe deployment ravicharan
```

When finished with this app, stop port forwarding with **Ctrl+C** and remove its Kubernetes resources:

```powershell
kubectl delete service/ravicharan deployment/ravicharan configmap/ravicharan-page
```

## Key Takeaways

- A Deployment manages Pods; each Pod runs the app's container.
- A Service provides a stable in-cluster endpoint for the Pods.
- `kubectl port-forward` provides temporary local access to a Service.
- A ConfigMap can provide non-sensitive files to a container.
- Editing a file directly inside a Pod is temporary; storing it in a ConfigMap makes it available to replacement Pods.
