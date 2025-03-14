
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

## K8S: API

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

## K8S: Imperative vs. Declarative

A Kubernetes object is a "record of intent" - once you create the object, the Kubernetes system will constantly work to ensure that the object exists. kubectl supports imperative and declarative object management:

```bash
# create deployment
kubectl create deployment webapp --image=dejanualex/gohello:1.0 --replicas=2

# create svc
kubectl expose deploy webapp --name=webapp-svc --type="ClusterIP" --port=8080 --target-port=8888

# get svc ip
kubectl get svc

# create naked curlpod 
kubectl run curlpod -i --tty --image=dejanualex/curlopenssl:1.0 --rm -- sh

# curl using ip or fqdn of svc
curl 10.97.218.180:8080/hi
curl webapp-svc.default.svc.cluster.local:8080/
curl webapp-svc.default.svc.cluster.local:8080/hi

# patch svc 
kubectl patch svc webapp-svc -p '{"spec": {"type": "LoadBalancer"}}'

# get logs from deployment
kubectl logs deployment/webapp --all-containers

# get container name to set the image
kubectl get po -ojsonpath="{.items[*].spec.containers[*]}" | jq . 
kubectl edit deploy webapp

# kubectl set image
kubectl set image deployment webapp <container>=dejanualex/gohello:1.1

# after upgrade we should have logs
kubectl logs deployment/webapp --all-containers

# declarative
kubectl create deployment webapp --image=dejanualex/gohello:1.0  --dry-run=client -oyaml | tee test

##### NGNIX

# imperative
kubectl create deploy nginx-deploy --image=nginx:latest --replicas=2

# create declarative
kubectl create deploy nginx-deploy --image=nginx:latest --replicas=2 -oyaml | tee dep.yaml
kubectl apply -f dep.yaml

kubectl expose deploy webapp --name=webapp-svc --type="ClusterIP" --port=8080 --target-port=8888
kubectl expose deployment nginx-deploy --name=webapp-svc  --port=8080 --target-port=80

kubectl run curlpod -i --tty --image=dejanualex/curlopenssl:1.0 --rm -- sh
curl webapp-svc.default.svc.cluster.local:8080

# create service
kubectl expose deployment nginx-deploy --name=webapp-svc  --port=8080 --target-port=80

# pathc
kubectl patch svc webapp-svc -p '{"spec": {"type": "LoadBalancer"}}'

```

## Cowsay/Dockersay: image,container,pod

* Docker hub repo [dejanualex/whalesay](https://hub.docker.com/r/dejanualex/dockersay)

```bash
## Build
# cowsay
docker build -t dejanualex/dockersay:1.0 -f cowDockerfile .
# dockersay
docker build -t dejanualex/dockersay:2.0 -f Dockerfile .

# inspect
docker inspect -f '{{.Config.Cmd}}' demo
docker inspect -f '{{.Config.Entrypoint}}' demo

# cowsay
docker run dejanualex/dockersay:1.0
# dockersay
docker run dejanualex/dockersay:2.0

## Kubernetes

# start the app overriding the args
kubectl run cowsay --image=dejanualex/dockersay:1.0 --restart=Never -- Test me


# start the app overriding the command
kubectl run cowsay --image=dejanualex/dockersay:1.0 --restart=Never --command -- cowsay

# check args and command
kubectl get po cowsay -ojsonpath="{.spec.containers[0].args}"
kubectl get po cowsay -ojsonpath="{.spec.containers[0].command}"
```

## Deployment

```bash
# create a deployment for nginx:1.17.8
kubectl create deployment nginx --image=nginx:1.17.8 --replicas 2

# rolling update strategy without downtime: for nginx:1.19.0
# edit
kubectl edit deploy nginx

# need to get container name: kubectl set image deployment/<deployment-name> <container-name>=<new-image>
kubectl get po nginx-798b9865cc-jxsgk -ojsonpath='{.spec.containers[*].name}'
kubectl set image deployment/nginx nginx=nginx:1.17.8

# show the revision history: Revision numbers + Change-Cause (if annotated) + Timestamps of updates
kubectl rollout history deployment nginx

# to update the CHANGE-CAUSE
kubectl set image deployment/nginx  nginx=nginx:1.19.0-perl --record

# rollback to a certain revision
kubectl rollout undo deployment/nginx --to-revision=2

kubectl annotate deployment nginx kubernetes.io/change-cause="set nginx:1.19.0-perl" --overwrite=true
```


## Services

```bash
# Naked po (nginx:80)
kubectl run basic --image=nginx:alpine3.18-slim --dry-run=client -oyaml | tee dep.yaml

# ClusterIP
kubectl expose po basic --name=basic-svc --port=8080 --target-port=80

# hierachy
kubectl tree service basic-svc

# Naked po (curl): 
# curl using ip or fqdn of svc: service discovery at runtime: my-svc.my-namespace.svc.cluster.local
kubectl run curlpod -i --tty --image=dejanualex/curlopenssl:1.0 --rm -- sh
curl basic-svc.default.svc.cluster.local:8080

# NodePort
kubectl expose deployment/nginx --port=80 --type=NodePort

# LoadBalancer
kubectl patch svc basic-svc -p '{"spec": {"type": "LoadBalancer"}}'

# tunnel traffic: forward connection to a local port:8080 to a port on a pod:80: 
# creates a temporary proxy tunnel between your local machine and the cluster(only while the command is running)
# is more generic as it can forward TCP traffic while kubectl proxy can only forward HTTP traffic
kubectl port-forward pod/basic 8080:80 

# expose the API
# Creates a proxy server or application-level gateway between localhost and the Kubernetes API server (using port p 8888)
kube proxy -p 8888
```
