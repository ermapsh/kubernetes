# Kubernetes Learning – Pods, Deployments, Networking & Configuration

Hands-on Kubernetes learning using **Minikube and kubectl**. This repository documents practical experiments with Kubernetes resources, container orchestration, Deployment management, scaling, networking, contexts, and namespace management.

## Tech Stack

- Kubernetes
- Minikube
- kubectl
- Docker / Container Images
- Nginx
- YAML

---

# 1. Kubernetes Architecture & Fundamentals

Kubernetes is a container orchestration platform that automates deploying, scaling, and managing containerized applications.

### Basic Resource Hierarchy

```text
Kubernetes Cluster
       |
       v
      Node
       |
       v
      Pod
       |
       v
   Container
       |
       v
  Application
```

### Important Kubernetes Components

| Component | Responsibility |
|---|---|
| Cluster | Collection of Nodes |
| Node | Machine that runs workloads |
| Pod | Smallest deployable Kubernetes unit |
| Container | Runs the application |
| Deployment | Manages application releases and desired state |
| ReplicaSet | Maintains the desired number of Pods |
| Service | Provides stable networking for Pods |
| Namespace | Logically separates resources |
| Context | Defines which cluster, user and namespace kubectl uses |

---

# 2. Kubernetes Resource Cleanup

Delete common resources from the current namespace:

```bash
kubectl delete all --all
```

> Note: This deletes common resource types, not every Kubernetes resource.

---

# 3. Create Deployment Using CLI

Create an Nginx Deployment with 4 replicas:

```bash
kubectl create deploy my-nginx-deploy --replicas=4 --image=nginx
```

### What happens internally?

```text
Deployment
    |
    v
ReplicaSet
    |
    v
4 Nginx Pods
```

- Deployment manages the desired application state.
- ReplicaSet ensures the desired number of Pods are running.
- Pods run the actual Nginx containers.

### Verify Deployment

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
```

---

# 4. Deployment Using YAML Manifest

Kubernetes supports declarative configuration using YAML files.

Instead of creating resources using CLI commands, we can define the desired state in a YAML manifest.

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: my-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: my-app

  template:
    metadata:
      labels:
        app: my-app

    spec:
      containers:
        - name: my-app-container
          image: my-app:latest
          ports:
            - containerPort: 80
```

### Understanding YAML Structure

| Field | Description |
|---|---|
| `apiVersion` | Kubernetes API version |
| `kind` | Resource type |
| `metadata` | Resource name and metadata |
| `spec` | Desired configuration |
| `replicas` | Desired number of Pods |
| `selector` | Identifies Pods managed by Deployment |
| `template` | Blueprint used to create Pods |
| `containers` | Container configuration |
| `image` | Container image |
| `containerPort` | Application container port |

### Apply YAML Configuration

```bash
kubectl apply -f deployment.yaml
```

Check resources:

```bash
kubectl get pods
kubectl get rs
kubectl get deploy
```

### Other YAML Commands

```bash
# Validate and preview changes
kubectl diff -f deployment.yaml

# Delete resources defined in YAML
kubectl delete -f deployment.yaml

# Get YAML configuration of an existing resource
kubectl get deployment my-app -o yaml
```

---

# 5. Understanding Labels and Selectors

Labels and selectors are important concepts in Kubernetes.

They help Kubernetes identify and organize resources.

### Selector

```yaml
selector:
  matchLabels:
    app: my-app
```

The Deployment uses this selector to identify the Pods it manages.

### Pod Template Labels

```yaml
template:
  metadata:
    labels:
      app: my-app
```

These labels are assigned to every Pod created by this Deployment.

**Important:** The labels defined inside `template.metadata.labels` must match the Deployment's `selector.matchLabels`.

### Get Pods Using Labels

```bash
# Get Pods with a specific label
kubectl get pods -l app=my-app

# Get detailed information
kubectl get pods -l app=my-app -o wide

# Show labels
kubectl get pods --show-labels

# Filter using multiple labels
kubectl get pods -l app=my-app,env=dev
```

This is called **Label Selector filtering**.

---

# 6. Understanding Deployment and ReplicaSet Relationships

A Deployment does not directly create containers.

It manages ReplicaSets, and ReplicaSets manage Pods.

```text
Deployment: my-app
       |
       v
ReplicaSet: my-app-665dc85686
       |
       +----------+----------+
       |          |          |
       v          v          v
     Pod 1      Pod 2      Pod 3
```

### Example ReplicaSet Output

```text
NAME                  DESIRED   CURRENT   READY
my-app-665dc85686     3         3         3
```

| Column | Meaning |
|---|---|
| DESIRED | Number of Pods expected |
| CURRENT | Number of Pods created |
| READY | Number of Pods ready |

### Important Commands

```bash
kubectl get rs
kubectl describe rs <REPLICASET_NAME>
kubectl get deploy
kubectl describe deployment <DEPLOYMENT_NAME>
```

---

# 7. Understanding Kubernetes Pod Naming

When a Deployment creates Pods, Kubernetes generates names automatically.

Example:

```text
Deployment:
my-app

ReplicaSet:
my-app-665dc85686

Pods:
my-app-665dc85686-abc12
my-app-665dc85686-def34
my-app-665dc85686-ghi56
```

### Important Difference

A ReplicaSet name is not a Pod name.

Incorrect:

```bash
kubectl get pod my-app-665dc85686
```

Correct:

```bash
kubectl get pods
```

Or filter using labels:

```bash
kubectl get pods -l app=my-app
```

---

# 8. Get Kubernetes Resources

Get Pods, ReplicaSets, and Deployments together:

```bash
kubectl get pods,rs,deploy
```

Get only Deployments:

```bash
kubectl get deploy
```

Get detailed Pod information:

```bash
kubectl get pods -o wide
```

The `-o wide` option displays additional information such as:

- Pod IP address
- Node name
- Pod status
- Restart count

---

# 9. Scale Deployment

Scale the Deployment from 4 replicas to 2:

```bash
kubectl scale deploy my-nginx-deploy --replicas=2
```

Kubernetes automatically reconciles the actual number of Pods with the desired replica count.

Check the result:

```bash
kubectl get pods
kubectl get deploy
kubectl get rs
```

---

# 10. Watch Pods in Real Time

Watch Kubernetes Pod changes:

```bash
kubectl get pods --watch
```

Useful when scaling a Deployment or observing Pod creation and termination.

Press `Ctrl + C` to stop watching.

---

# 11. Access Pod Using Bash

First, get the Pod name:

```bash
kubectl get pods
```

Access a running Pod:

```bash
kubectl exec -it <POD_NAME> -- bash
```

Example:

```bash
kubectl exec -it my-nginx-deploy-9b5c79b7c-5zp8s -- bash
```

Exit the container:

```bash
exit
```

**Important:** The `--` separates kubectl arguments from the command executed inside the container.

### Execute a command without opening an interactive shell

```bash
kubectl exec <POD_NAME> -- ls /
```

---

# 12. Pod-to-Pod Communication

Kubernetes allows Pods to communicate with each other over the cluster network.

Get Pod IP addresses:

```bash
kubectl get pods -o wide
```

Example output:

| Pod | IP Address |
|---|---|
| Pod 1 | 10.244.0.16 |
| Pod 2 | 10.244.0.21 |
| Pod 3 | 10.244.0.17 |
| Pod 4 | 10.244.0.18 |

Access one Pod:

```bash
kubectl exec -it <POD_NAME> -- bash
```

From inside the first Pod, send an HTTP request to another Pod:

```bash
curl 10.244.0.18
```

Expected response:

```html
<h1>Welcome to nginx!</h1>
```

### What did we learn?

- Every Pod receives its own IP address.
- Pods can communicate with other Pods inside the cluster.
- Nginx serves HTTP requests on port 80.
- Pod IP addresses are not stable across Pod replacements.
- Containers inside Pods can use the cluster network to communicate with other Pods.

---

# 13. Troubleshooting and Resource Inspection

When Kubernetes resources are not behaving as expected, use `describe` to investigate.

### Describe a Pod

```bash
kubectl describe pod <POD_NAME>
```

### Describe a Deployment

```bash
kubectl describe deployment my-nginx-deploy
```

### Describe a ReplicaSet

```bash
kubectl describe rs <REPLICASET_NAME>
```

### Check Pod Status

```bash
kubectl get pods
```

Common Pod statuses:

| Status | Meaning |
|---|---|
| Pending | Pod is waiting to be scheduled or initialized |
| Running | Pod has been bound to a Node and its containers are running |
| ContainerCreating | Container is being prepared |
| CrashLoopBackOff | Container repeatedly crashes |
| ImagePullBackOff | Kubernetes cannot pull the container image |
| ErrImagePull | Container image pull failed |
| Terminating | Pod is being deleted |

### Check Pod Logs

```bash
kubectl logs <POD_NAME>
```

For a specific container:

```bash
kubectl logs <POD_NAME> -c <CONTAINER_NAME>
```

### Inspect Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Events help identify scheduling, image-pulling, and container-related problems.

---

# 14. Kubernetes Configuration – kubectl config

Kubernetes uses a configuration file called `kubeconfig` to store information about clusters, users, and contexts.

By default, kubectl reads configuration from:

```bash
~/.kube/config
```

### 14.1 Explore kubectl config commands

```bash
kubectl config -h
```

Displays available configuration commands.

### 14.2 View Kubernetes configuration

```bash
kubectl config view
```

Displays the kubeconfig configuration.

View only the current context configuration:

```bash
kubectl config view --minify
```

### 14.3 Get Current Context

```bash
kubectl config current-context
```

Displays the context currently selected by kubectl.

Example:

```text
minikube
```

### 14.4 List All Contexts

```bash
kubectl config get-contexts
```

Example output:

```text
CURRENT   NAME       CLUSTER    AUTHINFO
*         minikube   minikube   minikube
```

The `*` indicates the currently active context.

### 14.5 Switch Context

```bash
kubectl config use-context minikube
```

Switches kubectl to the specified context.

### 14.6 Get Current Context Details

```bash
kubectl config view --minify
```

A Kubernetes context contains three important references:

- Cluster – Which Kubernetes cluster to connect to.
- User – Which credentials to use.
- Namespace – Which namespace to use by default.

### Understanding Kubeconfig Structure

```text
Kubeconfig
    |
    +---- Clusters
    |       |
    |       +---- Minikube
    |
    +---- Users
    |       |
    |       +---- Minikube User
    |
    +---- Contexts
            |
            +---- Minikube Context
                    |
                    +---- Cluster
                    +---- User
                    +---- Namespace
```

---

# 15. Kubernetes Namespaces

A Namespace provides logical separation of Kubernetes resources inside a cluster.

For example, we can separate development and production workloads.

```text
Kubernetes Cluster
       |
       +---------------------+
       |                     |
       v                     v
   Namespace: dev       Namespace: prod
       |                     |
       v                     v
   Nginx Pods            Nginx Pods
   App Deployment        App Deployment
```

### 15.1 List All Namespaces

```bash
kubectl get namespaces
```

Short command:

```bash
kubectl get ns
```

### 15.2 Create Namespace

Create a development namespace:

```bash
kubectl create namespace dev
```

Create a production namespace:

```bash
kubectl create namespace prod
```

### 15.3 Get Resources From a Specific Namespace

Get Pods from the development namespace:

```bash
kubectl get pods -n dev
```

Get Deployments:

```bash
kubectl get deployments -n dev
```

Get all common resources:

```bash
kubectl get all -n dev
```

### 15.4 Get Resources From All Namespaces

```bash
kubectl get pods --all-namespaces
```

Short version:

```bash
kubectl get pods -A
```

Get Deployments across all namespaces:

```bash
kubectl get deployments -A
```

### 15.5 Set Default Namespace for Current Context

Instead of specifying `-n dev` every time, we can configure the current context to use `dev` by default.

```bash
kubectl config set-context --current --namespace=dev
```

Now:

```bash
kubectl get pods
```

will return Pods from the `dev` namespace.

Verify the current namespace:

```bash
kubectl config view --minify
```

Or use:

```bash
kubectl config view --minify -o jsonpath='{..namespace}'
```

### 15.6 Switch Back to Default Namespace

```bash
kubectl config set-context --current --namespace=default
```

### 15.7 Delete Namespace

```bash
kubectl delete namespace dev
```

**Important:** Deleting a namespace also deletes the namespaced resources inside it. Use this carefully.

---

# 16. Context vs Cluster vs Namespace

These three concepts are related but have different responsibilities.

| Concept | Meaning |
|---|---|
| Cluster | Kubernetes environment |
| Context | Combination of cluster, user and default namespace |
| Namespace | Logical separation of resources inside a cluster |

### Example

Imagine you have two Kubernetes clusters:

```text
Cluster 1: Development
Cluster 2: Production
```

You can configure multiple contexts:

```text
Context: dev-context
    Cluster: development
    Namespace: dev

Context: prod-context
    Cluster: production
    Namespace: prod
```

Switching contexts changes which cluster and configuration kubectl uses.

Changing the namespace only changes the default resource scope for the selected context.

---

# 17. Practical Namespace Experiment

Create two namespaces:

```bash
kubectl create namespace dev
kubectl create namespace prod
```

Create an Nginx Deployment in development:

```bash
kubectl create deployment nginx-dev \
  --image=nginx \
  --replicas=2 \
  -n dev
```

Create an Nginx Deployment in production:

```bash
kubectl create deployment nginx-prod \
  --image=nginx \
  --replicas=3 \
  -n prod
```

Check Pods separately:

```bash
kubectl get pods -n dev
kubectl get pods -n prod
```

Check all Pods:

```bash
kubectl get pods -A
```

Set the default namespace:

```bash
kubectl config set-context --current --namespace=dev
```

Now run:

```bash
kubectl get pods
```

It should display only Pods from the `dev` namespace.

Clean up the experiment:

```bash
kubectl delete namespace dev
kubectl delete namespace prod
```

---

# 18. Important Kubernetes Commands

### Resource Management

| Command | Description |
|---|---|
| `kubectl get pods` | List Pods |
| `kubectl get rs` | List ReplicaSets |
| `kubectl get deploy` | List Deployments |
| `kubectl get all` | List common resources |
| `kubectl get pods -o wide` | Show Pod IP and Node |
| `kubectl get pods -w` | Watch Pod changes |
| `kubectl get pods -l app=my-app` | Filter Pods by label |
| `kubectl describe pod <name>` | Detailed Pod information |
| `kubectl scale deploy <name> --replicas=2` | Scale Deployment |
| `kubectl exec -it <pod> -- bash` | Access Pod shell |
| `kubectl logs <pod>` | View Pod logs |
| `kubectl apply -f <file>` | Apply YAML configuration |
| `kubectl delete -f <file>` | Delete resources defined in YAML |
| `kubectl delete all --all` | Delete common resources in namespace |

### Configuration Management

| Command | Description |
|---|---|
| `kubectl config -h` | Config command help |
| `kubectl config view` | View kubeconfig |
| `kubectl config view --minify` | View current context configuration |
| `kubectl config current-context` | Get current context |
| `kubectl config get-contexts` | List contexts |
| `kubectl config use-context <name>` | Switch context |

### Namespace Management

| Command | Description |
|---|---|
| `kubectl get ns` | List namespaces |
| `kubectl create ns <name>` | Create namespace |
| `kubectl get pods -n <name>` | Get Pods in a namespace |
| `kubectl get all -n <name>` | Get common resources in a namespace |
| `kubectl get pods -A` | Get Pods across all namespaces |


---

# 19. Kubernetes Services – Next Learning Step

The next topic is **Kubernetes Services**. Services provide a stable network endpoint for Pods, even when Pods are recreated and their IP addresses change.

Continue with the separate guide in this repository:

➡️ **[Kubernetes Services – ClusterIP, NodePort & LoadBalancer](./Kubernetes-Services.md)**

### Step-by-step learning path

Follow the guide in this order:

1. **Understand why Services are needed**
   - Learn why Pod IP addresses are not stable.
   - Understand how a Service selects Pods using labels and selectors.

2. **ClusterIP**
   - Create a Deployment with multiple Nginx replicas.
   - Create a ClusterIP Service.
   - Test access from another Pod inside the cluster.

3. **NodePort**
   - Expose the same application through a NodePort Service.
   - Find the Minikube node IP.
   - Access the application from your host machine.

4. **LoadBalancer**
   - Create a LoadBalancer Service.
   - Run `minikube tunnel` and inspect the external IP.
   - Understand the difference between local Minikube behavior and a cloud-provisioned load balancer.

5. **Compare and troubleshoot**
   - Compare ClusterIP, NodePort, and LoadBalancer.
   - Inspect Services, selectors, endpoints, and EndpointSlices.
   - Troubleshoot a Service that has no endpoints.

### Service-related commands to practice

```bash
kubectl get services
kubectl get svc
kubectl describe service <SERVICE_NAME>
kubectl get endpoints <SERVICE_NAME>
kubectl get endpointslices
kubectl get pods --show-labels
```

**Recommended order:** Complete ClusterIP first, then NodePort, and finally LoadBalancer. Make sure you understand `port`, `targetPort`, and `nodePort` before moving on.
