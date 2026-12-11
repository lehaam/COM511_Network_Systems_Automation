[Personal Learning Record](../personalReflection.md) | [Session Notes](README.md)

# Session 8

## Topics covered

*Introduction to Kubernetes*

Kubernetes is a container orchestration platform. Where Docker Compose runs containers on one machine, Kubernetes manages containers across a cluster of machines. You declare the state you want (for example "run three copies of this app") and Kubernetes keeps the cluster matching it. It restarts failed containers, spreads load, performs rolling updates and scales up or down. Applications expose health and readiness endpoints so Kubernetes can tell whether a container is working and ready to receive traffic.

In this lab a small Node.js demo app (`k8s-demo-app`) was built as a Docker image and first run locally. It exposes `/health`, `/ready` and `/info` endpoints, and the page shows the container's hostname, platform, Node version and uptime, which is what lets you see which pod answered a request once it is deployed to a cluster.

## Personal Notes and research following this session

**How this is used in a real working environment:** Kubernetes is the standard way organisations run large containerised applications. It gives them self-healing, automatic scaling and zero-downtime updates, which matters for any service that has to stay available.

https://kubernetes.io/docs/tutorials/kubernetes-basics/

## Exercises and results

![docker run of the k8s-demo-app image](images/s8-docker-run-k8s-demo-app.png)

*Running the demo image and showing its health, readiness and info endpoints.*

![K8s Demo App web page](images/s8-k8s-demo-app-browser.png)

*The demo app in the browser, showing hostname, platform, Node version and uptime.*

## Summary of learning

I learned that Kubernetes manages containers across a cluster by keeping the cluster in the state you declare, and that applications expose health and readiness endpoints so it can tell whether they are working. Building and running the demo app in Docker first helped me see what Kubernetes would be orchestrating once it is deployed.
