# Kubernetes Services: ClusterIP, NodePort & LoadBalancer

This guide explains why Kubernetes Services are needed and how to expose
an application using the three common Service types.

## 1. Why do we need a Service?

A Pod is temporary. When a Pod is recreated, its IP address can change.
A Deployment may also run multiple replicas.

A Kubernetes **Service** provides a stable network endpoint for a group
of Pods. It uses labels and selectors to find the matching Pods and
distributes traffic among the available endpoints.

Typical flow:

``` text
Client
  |
  v
Service (stable IP / DNS name)
  |
  +------> Pod 1
  +------> Pod 2
  +------> Pod 3
```

A Service does not create Pods. It selects existing Pods using labels.

## 2. Important Service fields

Example:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

  Field          Meaning
  -------------- -------------------------------------
  `type`         How the Service is exposed
  `selector`     Labels used to find the target Pods
  `port`         Port exposed by the Service
  `targetPort`   Port on the selected Pod/container
  `protocol`     Network protocol, usually TCP

The selector must match the labels on the Pods. `targetPort` must match
the port on which the application listens.

## 3. ClusterIP

**ClusterIP is the default Service type.** It exposes the application on
an internal cluster IP, reachable from within the cluster.

Use it for internal communication, such as frontend-to-backend or
service-to-service calls.

### Create a Deployment

Save as `service-demo-deployment.yaml`:

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: service-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: service-demo
  template:
    metadata:
      labels:
        app: service-demo
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Apply it:

``` bash
kubectl apply -f service-demo-deployment.yaml
kubectl get pods -l app=service-demo
```

### Create a ClusterIP Service

Save as `clusterip-service.yaml`:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: service-demo
spec:
  type: ClusterIP
  selector:
    app: service-demo
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

Apply and inspect:

``` bash
kubectl apply -f clusterip-service.yaml
kubectl get services
kubectl describe service service-demo
kubectl get endpoints service-demo
```

Test from inside the cluster:

``` bash
kubectl run curl-test --image=curlimages/curl:latest --restart=Never -it --rm -- curl http://service-demo
```

The Service DNS name `service-demo` resolves inside the same namespace.
For another namespace, use `service-demo.<namespace>` or the fully
qualified name `service-demo.<namespace>.svc.cluster.local`.

## 4. NodePort

**NodePort exposes a Service on a port of each Kubernetes node.**
Traffic sent to a node's IP and the allocated NodePort is forwarded to
the Service and then to a selected Pod.

The usual NodePort allocation range is `30000–32767` (cluster
configuration can change this).

Save as `nodeport-service.yaml`:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: service-demo-nodeport
spec:
  type: NodePort
  selector:
    app: service-demo
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

Apply and inspect:

``` bash
kubectl apply -f nodeport-service.yaml
kubectl get service service-demo-nodeport
kubectl describe service service-demo-nodeport
```

With Minikube, get a reachable URL:

``` bash
minikube ip
```

Then open:

``` text
http://<MINIKUBE_IP>:30080
```

Depending on the Minikube driver and host networking, the node IP may
not be directly reachable from the host. If so, use:

``` bash
minikube service service-demo-nodeport --url
```

NodePort is useful for learning and some simple environments. In
production, it is often used behind a load balancer rather than shared
directly with end users.

## 5. LoadBalancer

**LoadBalancer requests an external load balancer** from the cluster's
infrastructure or cloud provider and routes traffic to the Service.

Save as `loadbalancer-service.yaml`:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: service-demo-lb
spec:
  type: LoadBalancer
  selector:
    app: service-demo
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

Apply and inspect:

``` bash
kubectl apply -f loadbalancer-service.yaml
kubectl get services
kubectl describe service service-demo-lb
```

### Important: LoadBalancer on Minikube

On a managed cloud Kubernetes cluster, a cloud integration may provision
an external load balancer.

Minikube is a local development cluster, so it does not automatically
provide a cloud load balancer. In a separate terminal, run:

``` bash
minikube tunnel
```

Keep the tunnel process running, then check:

``` bash
kubectl get service service-demo-lb
```

The `EXTERNAL-IP` may then be assigned. Use that address to access the
application:

``` text
http://<EXTERNAL-IP>
```

The exact behavior depends on the Minikube driver and host operating
system. `minikube tunnel` may require elevated permissions.

## 6. Compare the three Service types

  -----------------------------------------------------------------------
  Feature           ClusterIP         NodePort          LoadBalancer
  ----------------- ----------------- ----------------- -----------------
  Reachable inside  Yes               Yes               Yes
  cluster                                               

  Direct external   No                Through node IP   Through external
  access                              and NodePort      load balancer

  Stable Service IP Yes               Yes               Yes

  External          No                No                Usually
  infrastructure                                        
  required                                              

  Common use        Internal services Development /     External
                                      node-level access application
                                                        access
  -----------------------------------------------------------------------

Remember: - `ClusterIP`: internal cluster access. - `NodePort`: exposes
a port on each node. - `LoadBalancer`: requests an external load
balancer.

`LoadBalancer` Services commonly build on NodePort-style routing, but
the exact implementation depends on the cluster provider.

## 7. Useful troubleshooting commands

``` bash
# List Services in the current namespace
kubectl get services

# List Services across all namespaces
kubectl get services -A

# Inspect a Service
kubectl describe service <SERVICE_NAME>

# Show the Pods selected by a label
kubectl get pods -l app=service-demo -o wide

# Inspect EndpointSlices (modern endpoint API)
kubectl get endpointslices

# Inspect the legacy Endpoints view
kubectl get endpoints <SERVICE_NAME>

# View Service YAML
kubectl get service <SERVICE_NAME> -o yaml

# Delete a Service
kubectl delete service <SERVICE_NAME>
```

If a Service has no endpoints, first check whether its selector matches
the Pod labels and whether the Pods are Ready.

## 8. Cleanup

Delete the demo resources when finished:

``` bash
kubectl delete service service-demo service-demo-nodeport service-demo-lb
kubectl delete deployment service-demo
```

If you created a LoadBalancer Service and started `minikube tunnel`,
stop the tunnel with `Ctrl+C` after deleting the Service.

## 9. Learning checklist

-   [ ] Understand why Pods need a stable Service endpoint.
-   [ ] Create a Deployment with multiple replicas.
-   [ ] Create and test a ClusterIP Service.
-   [ ] Create and test a NodePort Service.
-   [ ] Create and test a LoadBalancer Service on Minikube using
    `minikube tunnel`.
-   [ ] Explain the difference between `port`, `targetPort`, and
    `nodePort`.
-   [ ] Troubleshoot a Service with no endpoints.
