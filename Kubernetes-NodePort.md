## Description

This tutorial will show you how to create and expose a deployment with a NodePort service on Kubernetes.

## Requirements

- A project-calcifer Kubernetes Playground, note the ID (should be a *adjective-animal*)
- All terminal commands are to be executed within project-calcifer's editing environment

## Steps

1. Create the hello-world deployment 

```bash
kubectl apply -f https://k8s.io/examples/service/access/hello-application.yaml
```

2. Expose the deployment, with the example NodePort service

```bash
kubectl expose deployment hello-world --type=NodePort --name example --overrides '{ "apiVersion": "v1","spec":{"ports": [{"port":80,"protocol":"TCP","targetPort":8080,"nodePort":30000}]}}'
```

3. Wait for your pods to be in the Running state 
```
kubectl get all
```

4. Visit your service from any **worker** node, see the share tab for links

```bash
https://{ID}-cluster-worker-2.project-calcifer.ml
https://{ID}-cluster-worker-1.project-calcifer.ml
https://{ID}-cluster-worker-0.project-calcifer.ml
```

## Source

Slightly modified from

[https://kubernetes.io/docs/tasks/access-application-cluster/service-access-application-cluster/](https://kubernetes.io/docs/tasks/access-application-cluster/service-access-application-cluster/)

Really nice NodePort diagram

[https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0](https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0)