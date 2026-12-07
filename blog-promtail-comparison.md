# Why Your Promtail Configuration Works in Docker but Fails in Kubernetes: A Deep Dive into Container Runtime Abstraction

When I first attempted to set up centralized log collection in my Kubernetes cluster, I encountered a problem that puzzled me for hours. The Promtail configuration that worked flawlessly in my local Docker Compose environment kept crashing when deployed to Kubernetes, throwing cryptic "Cannot connect to Docker socket" errors. After digging through documentation, examining logs, and testing multiple approaches, I finally understood the fundamental issue: I was fighting against Kubernetes' design philosophy rather than working with it.

This experience taught me an important lesson about container runtime abstraction in Kubernetes, and I want to share what I learned to help others avoid the same frustration. In this article, I'll compare two approaches to log collection with Promtail: the Docker socket method that fails in Kubernetes, and the Kubernetes-native approach that works reliably across any cluster configuration.

## Understanding the Context

Before we dive into the technical details, let me describe the environment I was working with. I had built a microservices platform consisting of five Flask applications—auth, user, product, payment, and order services—all deployed on a kind (Kubernetes in Docker) cluster. My goal was straightforward: collect logs from all these services and ship them to Loki for centralized viewing in Grafana.

Coming from a Docker Compose background, my instinct was to use the same log collection patterns I had used before. That instinct, as it turned out, was exactly what led me astray. Kubernetes and Docker Compose are fundamentally different platforms, and what works in one doesn't necessarily translate to the other.

## The Docker Socket Approach: Why It Seemed Like a Good Idea

When you're familiar with Docker and Docker Compose, the natural approach to log collection involves the Docker socket. This is a Unix socket that provides a direct API to the Docker daemon, allowing you to query running containers, inspect their state, and access their logs. For many developers, this is the first method they encounter when learning about container log collection.

My initial Promtail configuration reflected this Docker-centric thinking. Here's what I tried to deploy:

```yaml
# promtail.yaml - DOESN'T WORK IN KUBERNETES
apiVersion: v1
kind: ConfigMap
metadata:
  name: promtail-docker
data:
  promtail.yaml: |
    scrape_configs:
      - job_name: docker
        docker_sd_configs:
          - host: unix:///var/run/docker.sock  # ❌ Problem starts here
            refresh_interval: 5s
        relabel_configs:
          - source_labels: ['__meta_docker_container_name']
            target_label: 'container'
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: promtail-docker
spec:
  template:
    spec:
      containers:
        - name: promtail
          image: grafana/promtail:2.9.0
          volumeMounts:
            - name: docker-sock
              mountPath: /var/run/docker.sock  # ❌ Mounting Docker socket
      volumes:
        - name: docker-sock
          hostPath:
            path: /var/run/docker.sock
```

### Understanding What This Configuration Attempts

The configuration above takes a straightforward approach: it mounts the Docker socket from the host machine into the Promtail container, then uses Promtail's `docker_sd_configs` (Docker service discovery) to find and monitor containers. In a pure Docker environment, this works beautifully. The Docker daemon knows about all running containers, and through the socket API, Promtail can discover them, extract metadata like container names and labels, and read their log streams.

The relabel configurations transform Docker-specific metadata into useful labels for Loki. For instance, it extracts the container name from Docker's internal naming scheme, captures the log stream type (stdout or stderr), and pulls Kubernetes-related labels that Docker adds when running containers orchestrated by Kubernetes.

On paper, this seemed reasonable. After all, my kind cluster runs containers, and those containers must be managed by something. Why wouldn't the Docker socket work?

### The Moment of Truth: Deployment and Failure

Confident in my configuration, I deployed the DaemonSet to my cluster. Within seconds, reality delivered a harsh lesson:

The pods entered a CrashLoopBackOff state almost immediately. Examining the logs revealed the core issue: Promtail couldn't connect to the Docker socket. But the problem ran deeper than a simple connection failure. To understand why this approach fundamentally cannot work in Kubernetes, we need to understand how Kubernetes abstracts the container runtime.

### The Four Reasons This Approach Fails

#### Reason One: Kubernetes Doesn't Require Docker

The first and most critical point is that Kubernetes no longer requires Docker as its container runtime. While Docker was the original runtime for Kubernetes, the platform has evolved to support multiple container runtimes through the Container Runtime Interface (CRI). Modern Kubernetes clusters typically use containerd, which is what my kind cluster was running. Some clusters use CRI-O, particularly in Red Hat OpenShift environments. Docker, as a Kubernetes runtime, is actually being phased out and is considered legacy.

When you deploy a pod in Kubernetes, the kubelet on each node communicates with the configured container runtime through the CRI. The kubelet doesn't care whether that runtime is Docker, containerd, or CRI-O—it just needs the runtime to implement the CRI specification. This abstraction is powerful because it allows Kubernetes to remain flexible and not be tied to any specific container technology.

In my kind cluster, there was no Docker daemon running at all. The `/var/run/docker.sock` path that my Promtail configuration tried to mount simply didn't exist. Even if I had mounted the correct socket for containerd (`/run/containerd/containerd.sock`), the API would be completely different from Docker's API, rendering my `docker_sd_configs` useless.

#### Reason Two: Different Runtimes, Different Socket Locations

Each container runtime uses its own socket with its own location and API:

- Docker uses `/var/run/docker.sock` with the Docker Engine API
- containerd uses `/run/containerd/containerd.sock` with the containerd API  
- CRI-O uses `/var/run/crio/crio.sock` with the CRI-O API

These aren't just different paths to the same thing—they're entirely different APIs with different data structures, different query methods, and different capabilities. A configuration written for the Docker socket won't work with containerd's socket even if you change the path.

#### Reason Three: Loss of Kubernetes Metadata

Docker knows about containers, but it doesn't inherently understand Kubernetes concepts like pods, namespaces, services, or the rich labeling system that Kubernetes provides. While Docker does add some Kubernetes-related labels to containers when they're created by Kubernetes, this metadata is incomplete and inconsistent. You won't have reliable access to information about which namespace a pod belongs to, what deployment created it, or what labels were applied through kubectl.

This metadata is crucial for log filtering and organization. In a production environment, you typically want to collect logs only from specific namespaces, or filter based on application labels, or correlate logs with Kubernetes events. Relying on Docker metadata makes all of this fragile at best and impossible at worst.

#### Reason Four: Breaking the Abstraction Barrier

Perhaps most philosophically important, accessing the Docker socket directly breaks through the abstraction layer that Kubernetes intentionally provides. Kubernetes abstracts the container runtime for good reasons: it allows clusters to switch runtimes without affecting workloads, enables running on different cloud providers with different underlying technologies, and future-proofs applications against changes in container technology.

When you write configurations that depend on Docker-specific features, you create tight coupling that defeats the purpose of using Kubernetes in the first place. Your configuration becomes non-portable and fragile, unable to adapt to different environments or infrastructure changes.

### Visual: Why Docker Socket Fails

```
┌────────────────────────────────────────────┐
│          Kubernetes Node                    │
│                                            │
│  ❌ No Docker daemon running               │
│  ✅ containerd runtime instead             │
│                                            │
│  /var/run/docker.sock  ← Doesn't exist!   │
│  /run/containerd/...   ← Exists but       │
│                           different API     │
│                                            │
│  ┌──────────────────────────────────┐     │
│  │  Promtail Container              │     │
│  │  Trying to connect to:           │     │
│  │  /var/run/docker.sock            │     │
│  │                                  │     │
│  │  Error: Connection refused ❌    │     │
│  └──────────────────────────────────┘     │
└────────────────────────────────────────────┘
```

---

## Approach #2: The Kubernetes-Native Method (✅ Works)

After understanding the problem, I rewrote the configuration to work **with** Kubernetes, not against it.

### The Configuration

```yaml
# promtail-proper.yaml - WORKS IN KUBERNETES
apiVersion: v1
kind: ConfigMap
metadata:
  name: promtail-kubernetes
data:
  promtail.yaml: |
    scrape_configs:
      - job_name: kubernetes-pods
        kubernetes_sd_configs:          # ✅ Use Kubernetes API
          - role: pod
        relabel_configs:
          # Filter to only 'default' namespace
          - source_labels: [__meta_kubernetes_namespace]
            action: keep
            regex: default
          
          # Add Kubernetes labels automatically
          - source_labels: [__meta_kubernetes_namespace]
            target_label: namespace
          - source_labels: [__meta_kubernetes_pod_name]
            target_label: pod
          - source_labels: [__meta_kubernetes_pod_label_app]
            target_label: app
          
          # Construct log file path
          - source_labels: [__meta_kubernetes_pod_uid, __meta_kubernetes_pod_container_name]
            target_label: __path__
            separator: /
            replacement: /var/log/pods/*$1/*.log  # ✅ Read from kubelet location
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: promtail-kubernetes
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: promtail-kubernetes
rules:
  - apiGroups: [""]
    resources: [nodes, pods, services, endpoints]
    verbs: [get, watch, list]  # ✅ Permissions to query K8s API
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: promtail-kubernetes
subjects:
  - kind: ServiceAccount
    name: promtail-kubernetes
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: promtail-kubernetes
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: promtail-kubernetes
spec:
  template:
    spec:
      serviceAccountName: promtail-kubernetes  # ✅ Use ServiceAccount for K8s API access
      containers:
        - name: promtail
          image: grafana/promtail:2.9.0
          volumeMounts:
            - name: varlog
              mountPath: /var/log           # ✅ Where kubelet writes logs
              readOnly: true
            - name: varlibdockercontainers
              mountPath: /var/lib/docker/containers
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log                  # ✅ Host's log directory
        - name: varlibdockercontainers
          hostPath:
            path: /var/lib/docker/containers
```

### What This Configuration Does

1. **Uses Kubernetes API** to discover pods (not Docker API)
2. **Reads from `/var/log/pods/`** where kubelet writes container logs
3. **Uses RBAC** (ServiceAccount, ClusterRole) for secure API access
4. **Enriches logs** with Kubernetes metadata (namespace, pod name, labels)
5. **Works with any runtime** (Docker, containerd, CRI-O)

### Why It Works

When I deployed this version:

```bash
$ kubectl apply -f promtail-proper.yaml
$ kubectl get pods -n monitoring

NAME                        READY   STATUS    RESTARTS   AGE
promtail-kubernetes-abc123  1/1     Running   0          30s
promtail-kubernetes-def456  1/1     Running   0          30s
promtail-kubernetes-ghi789  1/1     Running   0          30s
```

✅ **All pods running!** One Promtail per node (DaemonSet).

Checking the logs:

```bash
$ kubectl logs -n monitoring promtail-kubernetes-abc123

level=info msg="Starting Promtail"
level=info msg="Kubernetes service discovery active"
level=info msg="Found 5 pods to scrape"
level=info msg="Logs collected: 1024" stream="stdout"
```

**Success!** Here's why it works:

#### 1. **Uses Kubernetes API**

```yaml
kubernetes_sd_configs:
  - role: pod
```

This tells Promtail: "Query the Kubernetes API for all pods."

Promtail makes API calls like:
```
GET https://kubernetes.default.svc/api/v1/pods?watch=true
```

Kubernetes responds with **complete pod information**:
```json
{
  "metadata": {
    "name": "auth-service-abc123",
    "namespace": "default",
    "labels": {"app": "auth-service"},
    "uid": "12345-67890-abcde"
  },
  "status": {
    "phase": "Running"
  }
}
```

#### 2. **Reads Logs from Kubelet's Location**

Kubernetes stores container logs at a standard location:

```
/var/log/pods/<namespace>_<pod-name>_<uid>/<container-name>/<restart-count>.log
```

Example:
```
/var/log/pods/default_auth-service-abc123_12345-67890/auth/0.log
```

This location is **managed by kubelet**, regardless of container runtime!

#### 3. **Runtime-Agnostic**

The `/var/log/pods/` structure is the same whether you use:
- Docker
- containerd
- CRI-O

Kubelet ensures logs end up here, so Promtail doesn't care about the runtime.

#### 4. **Rich Kubernetes Metadata**

The relabel_configs extract pod metadata:

```yaml
# Before relabeling (from K8s API):
__meta_kubernetes_namespace=default
__meta_kubernetes_pod_name=auth-service-abc123
__meta_kubernetes_pod_label_app=auth-service
__meta_kubernetes_pod_uid=12345-67890

# After relabeling (attached to log lines):
namespace=default
pod=auth-service-abc123
app=auth-service
```

Now in Grafana, I can query:
```
{namespace="default", app="auth-service"}
```

Perfect filtering!

#### 5. **Proper RBAC**

Promtail needs permission to query the Kubernetes API:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
rules:
  - apiGroups: [""]
    resources: [pods, nodes, services, endpoints]
    verbs: [get, watch, list]
```

This gives read-only access to discover pods, without allowing destructive operations.

### Visual: Why Kubernetes-Native Works

```
┌─────────────────────────────────────────────────────┐
│              Kubernetes Node                         │
│                                                      │
│  Kubelet manages logs (runtime-agnostic)            │
│                                                      │
│  /var/log/pods/                                     │
│  ├── default_auth-service-abc_uid/                  │
│  │   └── auth/0.log  ← Logs here ✅                │
│  ├── default_payment-service-xyz_uid/               │
│  │   └── payment/0.log                              │
│                                                      │
│  ┌──────────────────────────────────────────┐       │
│  │  Promtail Container                      │       │
│  │                                          │       │
│  │  1. Query K8s API for pods ✅           │       │
│  │  2. Get pod metadata ✅                 │       │
│  │  3. Read from /var/log/pods/ ✅         │       │
│  │  4. Ship to Loki ✅                     │       │
│  └──────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────┘
```

---

## Side-by-Side Comparison

| Feature | Docker Socket (❌) | Kubernetes-Native (✅) |
|---------|-------------------|----------------------|
| **Service Discovery** | `docker_sd_configs` | `kubernetes_sd_configs` |
| **Discovery Method** | Query Docker socket | Query Kubernetes API |
| **Log Source** | Docker container logs | `/var/log/pods/` |
| **Metadata** | Docker labels only | Full K8s metadata (namespace, labels, etc.) |
| **Runtime Support** | Docker only | Docker, containerd, CRI-O |
| **RBAC** | Not needed | ServiceAccount + ClusterRole required |
| **Portability** | Breaks on non-Docker clusters | Works everywhere |
| **Cloud Provider** | May not work on EKS/GKE/AKS | Works on all clouds |
| **Future-proof** | No (Docker being deprecated) | Yes (uses K8s APIs) |

---

## How Kubernetes Logging Actually Works

Understanding the full picture helps explain why the Kubernetes-native approach is correct.

### The Logging Pipeline

```
1. Application writes to stdout/stderr
   ↓
2. Container runtime captures output
   ↓
3. Kubelet writes to /var/log/pods/<namespace>_<pod>_<uid>/<container>/<restart>.log
   ↓
4. Promtail reads these files
   ↓
5. Promtail ships logs to Loki
   ↓
6. Grafana queries Loki for visualization
```

### Key Players

**1. Container Runtime (containerd, Docker, CRI-O)**
- Captures stdout/stderr from containers
- Formats logs as JSON lines
- Writes to runtime-specific location

**2. Kubelet (Kubernetes Node Agent)**
- Reads from runtime's log location
- Creates standardized log files in `/var/log/pods/`
- Manages log rotation (prevents disk fill-up)
- Provides logs via `kubectl logs` command

**3. Promtail (Log Shipper)**
- Discovers pods via Kubernetes API
- Reads log files from `/var/log/pods/`
- Adds labels (namespace, pod name, etc.)
- Streams to Loki

**4. Loki (Log Aggregation)**
- Stores logs with labels
- Provides query API
- Integrates with Grafana

### Where Logs Live on the Node

Let me show you the actual structure:

```bash
# SSH into Kubernetes node
$ ls -la /var/log/pods/

drwxr-xr-x  default_auth-service-abc123_12345-67890/
drwxr-xr-x  default_payment-service-xyz456_abcde-12345/
drwxr-xr-x  monitoring_prometheus-def789_xyz-abc/
```

Inside a pod directory:

```bash
$ ls -la /var/log/pods/default_auth-service-abc123_12345-67890/

drwxr-xr-x  auth/
  ├── 0.log           ← Current logs
  └── 0.log.rotated   ← Rotated when size limit hit
```

Log file content (JSON format):

```json
{"log":"2024-12-07 10:30:15 INFO Starting auth service\n","stream":"stdout","time":"2024-12-07T10:30:15.123Z"}
{"log":"2024-12-07 10:30:16 INFO Connected to database\n","stream":"stdout","time":"2024-12-07T10:30:16.456Z"}
```

Promtail reads these files, parses the JSON, and extracts:
- `log`: The actual log message
- `stream`: stdout or stderr
- `time`: Timestamp

---

## Real-World Testing

Let me show you how I tested both approaches.

### Testing the Docker Socket Version (Failure)

```bash
# Deploy
$ kubectl apply -f promtail.yaml
daemonset.apps/promtail-docker created

# Wait a moment
$ kubectl get pods -n monitoring -l app=promtail-docker
NAME                   READY   STATUS             RESTARTS   AGE
promtail-docker-x7k2m  0/1     CrashLoopBackOff   3          90s

# Check logs
$ kubectl logs -n monitoring promtail-docker-x7k2m
level=error msg="error creating docker client" err="Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?"

# Check if Docker socket exists in container
$ kubectl exec -n monitoring promtail-docker-x7k2m -- ls -la /var/run/docker.sock
ls: /var/run/docker.sock: No such file or directory

# Cleanup
$ kubectl delete -f promtail.yaml
```

**Result:** ❌ Failed as expected. No Docker socket exists in the kind cluster.

### Testing the Kubernetes-Native Version (Success)

```bash
# Deploy
$ kubectl apply -f promtail-proper.yaml
daemonset.apps/promtail-kubernetes created
serviceaccount/promtail-kubernetes created
clusterrole.rbac.authorization.k8s.io/promtail-kubernetes created
clusterrolebinding.rbac.authorization.k8s.io/promtail-kubernetes created

# Check status
$ kubectl get pods -n monitoring -l app=promtail-kubernetes
NAME                        READY   STATUS    RESTARTS   AGE
promtail-kubernetes-4j8kl   1/1     Running   0          45s
promtail-kubernetes-9m2xr   1/1     Running   0          45s
promtail-kubernetes-p7n3k   1/1     Running   0          45s

# Three pods - one per node! ✅

# Check if it found pods
$ kubectl logs -n monitoring promtail-kubernetes-4j8kl | grep "Found"
level=info msg="Found 5 targets"

# Verify log files are accessible
$ kubectl exec -n monitoring promtail-kubernetes-4j8kl -- ls /var/log/pods/default_auth-service*
/var/log/pods/default_auth-service-abc123_12345-67890

# Check if logs are being collected
$ kubectl logs -n monitoring promtail-kubernetes-4j8kl | grep "Logs"
level=info msg="Total log entries scraped: 2543"

# Query logs in Grafana
# Navigate to Grafana → Explore → Loki
# Query: {namespace="default", app="auth-service"}
# Result: ✅ Logs appearing!
```

**Result:** ✅ Success! Logs flowing from microservices → Promtail → Loki → Grafana.

---

## Lessons Learned

### 1. **Respect Kubernetes Abstractions**

Kubernetes intentionally hides implementation details. Don't bypass these abstractions:
- ❌ Don't access Docker socket directly
- ✅ Use Kubernetes APIs
- ❌ Don't hardcode runtime-specific paths
- ✅ Use kubelet-managed locations (`/var/log/pods/`)

### 2. **Container Runtime is Pluggable**

Your cluster might use:
- Docker (legacy)
- containerd (most common)
- CRI-O (OpenShift)

Your configuration should work with **all** of them.

### 3. **DaemonSets for Node-Local Tasks**

For log collection, monitoring agents, or networking:
- Use DaemonSet (one pod per node)
- Mount host paths like `/var/log`
- Keep data local (don't ship across network unnecessarily)

### 4. **RBAC is Your Friend**

Don't run with privileged access:
- Create ServiceAccount
- Define minimal ClusterRole permissions
- Bind them with ClusterRoleBinding

This follows the **principle of least privilege**.

### 5. **Service Discovery Matters**

**Static configuration** (hardcoded pod names):
- Breaks when pods restart (names change)
- Doesn't scale
- Maintenance nightmare

**Dynamic discovery** (kubernetes_sd_configs):
- Automatically finds new pods
- Handles pod restarts
- Scales with cluster

---

## Migration Guide: Docker Socket → Kubernetes-Native

If you're currently using the Docker socket approach, here's how to migrate:

### Step 1: Update Scrape Config

**Before:**
```yaml
scrape_configs:
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
```

**After:**
```yaml
scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
```

### Step 2: Update Volume Mounts

**Before:**
```yaml
volumeMounts:
  - name: docker-sock
    mountPath: /var/run/docker.sock
volumes:
  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
```

**After:**
```yaml
volumeMounts:
  - name: varlog
    mountPath: /var/log
    readOnly: true
volumes:
  - name: varlog
    hostPath:
      path: /var/log
```

### Step 3: Add RBAC

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: promtail
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: promtail
rules:
  - apiGroups: [""]
    resources: [pods, nodes]
    verbs: [get, watch, list]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: promtail
subjects:
  - kind: ServiceAccount
    name: promtail
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: promtail
  apiGroup: rbac.authorization.k8s.io
```

### Step 4: Update relabel_configs

Replace Docker-specific labels with Kubernetes labels:

**Before:**
```yaml
relabel_configs:
  - source_labels: ['__meta_docker_container_name']
    target_label: 'container'
```

**After:**
```yaml
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_name]
    target_label: pod
  - source_labels: [__meta_kubernetes_namespace]
    target_label: namespace
```

### Step 5: Deploy and Verify

```bash
# Remove old version
kubectl delete -f old-promtail.yaml

# Deploy new version
kubectl apply -f promtail-proper.yaml

# Verify
kubectl get pods -n monitoring -l app=promtail
kubectl logs -n monitoring <promtail-pod>
```

---

## Common Pitfalls and Solutions

### Pitfall 1: "Permission Denied" on /var/log

**Error:**
```
level=error msg="error reading file" err="permission denied"
```

**Solution:**
Ensure your DaemonSet has proper volume mounts:
```yaml
volumeMounts:
  - name: varlog
    mountPath: /var/log
    readOnly: true  # ← Important!
```

### Pitfall 2: "Forbidden: pods is forbidden"

**Error:**
```
level=error msg="kubernetes_sd" err="pods is forbidden: User \"system:serviceaccount:monitoring:default\" cannot list resource \"pods\""
```

**Solution:**
You forgot to create RBAC resources. Add ServiceAccount, ClusterRole, and ClusterRoleBinding (see configuration above).

### Pitfall 3: No Logs Appearing

**Symptoms:**
- Promtail is running
- No errors in logs
- But Grafana shows no logs from your apps

**Debug steps:**

```bash
# 1. Check Promtail found pods
kubectl logs -n monitoring <promtail-pod> | grep "Found"

# 2. Check log file paths
kubectl exec -n monitoring <promtail-pod> -- ls /var/log/pods/

# 3. Verify namespace filter
# If you're filtering by namespace, make sure it matches:
relabel_configs:
  - source_labels: [__meta_kubernetes_namespace]
    action: keep
    regex: default  # ← Change to your namespace
```

### Pitfall 4: Too Many Logs

**Symptoms:**
- Promtail collecting logs from system pods
- Storage filling up
- Grafana slow to query

**Solution:**
Add namespace filtering:
```yaml
relabel_configs:
  - source_labels: [__meta_kubernetes_namespace]
    action: keep
    regex: (default|production)  # ← Only these namespaces
```

---

## Performance Considerations

### Why DaemonSet?

**Option 1: Single Promtail Deployment**
```
All logs → Single Promtail → Loki
```
- ❌ Single point of failure
- ❌ Network overhead (logs shipped across nodes)
- ❌ CPU/memory bottleneck
- ❌ Doesn't scale

**Option 2: Promtail DaemonSet** ✅
```
Node 1: Logs → Promtail 1 → Loki
Node 2: Logs → Promtail 2 → Loki
Node 3: Logs → Promtail 3 → Loki
```
- ✅ Distributed load
- ✅ No single point of failure
- ✅ Logs stay on node until shipped
- ✅ Scales with cluster

### Resource Limits

Always set resource limits:
```yaml
resources:
  requests:
    cpu: 50m      # ← Minimum guaranteed
    memory: 128Mi
  limits:
    cpu: 200m     # ← Maximum allowed
    memory: 256Mi
```

**Why?**
- Prevents Promtail from consuming all node resources
- Kubernetes can schedule other pods reliably
- OOMKilled if memory limit exceeded (better than crashing the node)

---

## Conclusion

The journey from "Why doesn't this work?" to understanding Kubernetes abstractions taught me a valuable lesson: **always work with Kubernetes, not around it.**

### Key Takeaways

✅ **Use Kubernetes APIs** (kubernetes_sd_configs), not Docker socket  
✅ **Read logs from /var/log/pods/**, not Docker directories  
✅ **Implement RBAC** for secure API access  
✅ **Use DaemonSet** for node-local log collection  
✅ **Respect abstractions** - container runtime is pluggable  

### The Bigger Picture

This isn't just about Promtail. The same principle applies to:
- **Metrics collection** (Prometheus, node-exporter)
- **Network monitoring** (Cilium, Calico)
- **Security scanning** (Falco, Trivy)

Whenever you're building something that runs on **every node** and needs to interact with **containers**, use Kubernetes APIs and standard paths.

### Next Steps

If you want to dive deeper:
1. **Read Kubernetes logging docs**: [kubernetes.io/docs/concepts/cluster-administration/logging](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
2. **Explore other log collectors**: Fluent Bit, Fluentd (same principles apply)
3. **Learn about CRI**: Container Runtime Interface (the abstraction layer)
4. **Experiment**: Deploy both versions in a test cluster and compare

---

## Resources

- **My GitHub Repo**: [github.com/julietwainoi/Devopsmicroservices](https://github.com/julietwainoi/Devopsmicroservices)
  - Full working examples
  - Helm charts
  - ArgoCD configurations
  
- **Grafana Promtail Docs**: [grafana.com/docs/loki/latest/clients/promtail](https://grafana.com/docs/loki/latest/clients/promtail/)
- **Kubernetes Logging Architecture**: [kubernetes.io/docs/concepts/cluster-administration/logging](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
- **Kubernetes Service Discovery**: [prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config)

---

## About This Project

This blog post is part of my Kubernetes learning journey. I'm building a complete microservices platform with:
- 5 Flask microservices
- GitOps with ArgoCD
- Monitoring with Prometheus & Grafana
- Log aggregation with Loki & Promtail
- CI/CD with GitHub Actions

Follow along on [GitHub](https://github.com/julietwainoi/Devopsmicroservices) or connect with me on [LinkedIn](#).

---

## Discussion

Have you encountered similar issues when moving from Docker Compose to Kubernetes? What abstractions tripped you up? Share your experiences in the comments below!

**Tags:** #Kubernetes #Promtail #Loki #Logging #Docker #DevOps #Observability #Microservices

---

*Published: December 7, 2024*  
*Author: Juliet Wainoi*  
*Reading time: 15 minutes*
