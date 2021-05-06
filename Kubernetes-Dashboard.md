## Description

This tutorial will show you how to deploy the Kubernetes Dashboard UI and create a ServiceAccount to authenticate with.

## Requirements

- A project-calcifer Kubernetes Playground, note the ID (should be a *adjective-animal*)
- All terminal commands are to be executed within project-calcifer's editing environment

## Steps

1. Deploy the dashboard

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0/aio/deploy/recommended.yaml
```

2. Create a service account

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
EOF
```

3. Create a ClusterRoleBinding

```bash
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
EOF
```

4. Get the authentication token, note this token!

```bash
kubectl -n kubernetes-dashboard get secret $(kubectl -n kubernetes-dashboard get sa/admin-user -o jsonpath="{.secrets[0].name}") -o go-template="{{.data.token | base64decode}}" ; echo
```

5. Start a kubectl proxy

```bash
kubectl proxy --address='0.0.0.0' --port=80 --accept-hosts='.*' &
```

6. Fill in your environment id, visit the address and authenticate with the token

```bash
https://{ID}.project-calcifer.ml/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy
```

## Source

Basically these two

[https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)

[https://github.com/kubernetes/dashboard/blob/master/docs/user/access-control/creating-sample-user.md](https://github.com/kubernetes/dashboard/blob/master/docs/user/access-control/creating-sample-user.md)