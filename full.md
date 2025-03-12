
## Repo vs. Registry

```bash
# Start registry on local machine:
docker ps | grep registry
docker run --rm -d -p 5555:5000 --name registry registry:2

# get repos from registry just check from browser ;)
curl localhost:5555/v2/_catalog

# get tags for alpine image
curl localhost:5555/v2/alpine/tags/list

## Pull image from docker.io
# dockerhub default registry
docker pull alpine:latest

# get the image repo tag and digest
docker images --format '{{.Repository}} with {{.Tag}}' 
docker pull docker.io/library/alpine:latest

docker inspect --format '{{.RepoDigests}}' alpine
docker pull docker.io/library/alpine@sha265 ...

# retag image
docker tag alpine:latest localhost:5555/alpine:latest
docker push localhost:5555/alpine:latest

docker tag localhost:5555/alpine:latest localhost:5555/alpine:1.0
docker push  localhost:5555/alpine:1.0

# check alpine on dockerhub
https://hub.docker.com/v2/namespaces/library/repositories/alpine/tags/?page_size=10000
```

## K8S: API + Imperative vs. Declarative

**Controller-pattern**: k8s is a fully API-driven system, everything is centered around API calls to OPERATORS. In the middle we have the CONTROLLER pattern which handles the reconciliation via. Almost every Kubernetes object includes two nested object fields that govern the object’s configuration: the object `spec` and the object `status`

A **RESOURCE** is an endpoint in the Kubernetes API that stores a collection of API objects of a certain kind...so basically is a Kubernetes object.

```bash
# context
kubectl config get-contexts

# show help and shortnames and embedded doc
kubectl help

# desired desired
kubectl explain po.spec
# current state
kubectl explain po.status


# List the API RESOURCES that are available
kubectl api-resources

# list the API versions that are available
kubectl api-version
# list all API services with their current status
kubectl get apiservices

# check if metrics server is enabled
kubectl get apiservices | grep metrics.k8s.io

# print the supported API resources with a specific APIGroup
kubectl api-resources --api-group=metrics.k8s.io

# kubectl top calls metrics api behind the scenes
kubectl top nodes
kubectl get --raw "/apis/metrics.k8s.io/v1beta1/nodes" | jq .items[].usage

kubectl top pods
kubectl get --raw /apis/metrics.k8s.io/v1beta1/pods | jq .items[].containers[].usage
# kubernetes is a compute abstraction
top -o mem
kubectl top po --sort-by=memory

# let's expose the API a littlebit
kubectl get po -v=6 # get the endpoint
kubectl get po -v=9 # Response Headers + Response Body

# create deployment
kubectl create deployment nginx --image=nginx --replicas=2

# let's do the raw request
kubectl get --raw /api/v1/pods | jq . 
# check status for pods in all namespaces
kubectl get po -ojsonpath='{.items[*].status}'  | jq 

# check for logs in the controll manager for nginx we can see replicaset-controller
kubectl -n kube-system logs -f kube-controller-manager-docker-desktop

kubectl get --raw /api/v1/componentstatuses | jq .
```
