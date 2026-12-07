# Promtail Log Collection Approaches - Learning Guide

This document explains the different approaches to collecting logs in Kubernetes and why some work while others don't.

## Overview of Files

| File | Approach | Status | Use Case |
|------|----------|--------|----------|
| `promtail.yaml` | Docker socket | ❌ Doesn't work in K8s | Learning: Shows wrong approach |
| `promtail-proper.yaml` | Kubernetes-native | ✅ Production-ready | Real production use |
| `log-forwarder.yaml` | kubectl logs polling | ✅ Works but hacky | Simple development setup |

## Comparison

### 1. promtail.yaml (Docker Socket Approach)

**How it works:**
```
Promtail → Docker socket (/var/run/docker.sock) → Container logs
```

**Configuration:**
```yaml
scrape_configs:
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
```

**Why it fails in Kubernetes:**
- ❌ Kubernetes abstracts container runtime (could be Docker, containerd, CRI-O)
- ❌ In kind clusters, runtime is containerd, not Docker
- ❌ Docker socket doesn't expose all Kubernetes pod metadata
- ❌ Breaks container runtime portability

**When this WOULD work:**
- ✅ Plain Docker Compose environments
- ✅ Docker Swarm clusters
- ✅ Servers running standalone Docker containers

**Learning value:**
- Shows the difference between Docker and Kubernetes log collection
- Demonstrates why K8s abstracts the container runtime
- Good example of "works locally, fails in production"

---

### 2. promtail-proper.yaml (Kubernetes-Native)

**How it works:**
```
Promtail → Kubernetes API (discovers pods) → /var/log/pods/ → Log files
```

**Configuration:**
```yaml
scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod  # ← Uses K8s API for discovery
    relabel_configs:
      - source_labels: [__meta_kubernetes_namespace]
        action: keep
        regex: default
```

**Why it works:**
- ✅ Uses Kubernetes API for pod discovery
- ✅ Reads logs from kubelet-managed location (/var/log/pods/)
- ✅ Works with any container runtime (Docker, containerd, CRI-O)
- ✅ Gets rich metadata from Kubernetes (namespace, pod name, labels)
- ✅ Industry standard approach

**Volume mounts:**
```yaml
volumeMounts:
  - name: varlog
    mountPath: /var/log           # ← Where kubelet writes pod logs
  - name: varlibdockercontainers
    mountPath: /var/lib/docker/containers  # ← Fallback for some runtimes
```

**DaemonSet benefits:**
- One Promtail pod per node
- Scales automatically with cluster
- Each Promtail only reads logs from its node

**Production features:**
- Namespace filtering (only collect from specific namespaces)
- Label enrichment (add pod/app/namespace labels automatically)
- RBAC (ServiceAccount with minimal permissions)
- Resource limits (CPU/memory)

---

### 3. log-forwarder.yaml (kubectl logs Polling)

**How it works:**
```
log-forwarder → kubectl logs (K8s API) → Loki
```

**Configuration:**
```bash
# Polls every 30 seconds
kubectl logs -n default $pod --tail=5 --since=30s
curl -X POST http://loki:3100/loki/api/v1/push
```

**Why it works:**
- ✅ Uses Kubernetes API (kubectl logs)
- ✅ Simple to understand
- ✅ Works in any Kubernetes cluster
- ✅ No hostPath volumes needed

**Limitations:**
- ⚠️ Polls every 30 seconds (not real-time)
- ⚠️ Higher API server load
- ⚠️ Hardcoded list of apps (not dynamic)
- ⚠️ Uses shell script (harder to manage)
- ⚠️ Not standard industry practice

**When to use:**
- ✅ Development/learning environments
- ✅ Small clusters with few pods
- ✅ When you can't use hostPath volumes
- ✅ Quick prototyping

---

## Technical Deep Dive

### Where Logs Live in Kubernetes

```
Kubernetes Node Filesystem:
/var/log/pods/
├── default_auth-service-abc123_uid/
│   └── auth/
│       ├── 0.log          ← Current log file
│       └── 0.log.rotated  ← Rotated logs
├── default_payment-service-xyz456_uid/
│   └── payment/
│       └── 0.log
└── monitoring_prometheus-def789_uid/
    └── prometheus/
        └── 0.log
```

**How kubelet manages logs:**
1. Container writes to stdout/stderr
2. Container runtime captures output
3. Kubelet writes to `/var/log/pods/<namespace>_<pod>_<uid>/<container>/`
4. Kubelet rotates logs when they get too large

### Why DaemonSet for Promtail?

```
Cluster with 3 nodes:

Node 1                Node 2                Node 3
├── Promtail          ├── Promtail          ├── Promtail
├── Pod A             ├── Pod D             ├── Pod G
├── Pod B             ├── Pod E             ├── Pod H
└── Pod C             └── Pod F             └── Pod I

Each Promtail reads logs from its own node only
```

**Benefits:**
- Low network overhead (logs stay on node until sent to Loki)
- Scales automatically with cluster size
- No single point of failure
- Each Promtail has bounded resource usage

### Kubernetes Service Discovery

**How kubernetes_sd_configs works:**

1. **Promtail queries Kubernetes API:**
   ```
   GET /api/v1/pods?watch=true
   ```

2. **Kubernetes returns pod metadata:**
   ```json
   {
     "metadata": {
       "name": "auth-service-abc123",
       "namespace": "default",
       "labels": {"app": "auth-service"},
       "uid": "12345-67890"
     }
   }
   ```

3. **relabel_configs transforms metadata:**
   ```
   __meta_kubernetes_namespace=default  → namespace=default
   __meta_kubernetes_pod_name=auth-...  → pod=auth-service-abc123
   __meta_kubernetes_pod_label_app=auth → app=auth-service
   __meta_kubernetes_pod_uid=12345...   → __path__=/var/log/pods/*12345*/
   ```

4. **Promtail reads from constructed path:**
   ```
   /var/log/pods/default_auth-service-abc123_12345-67890/auth/0.log
   ```

---

## Hands-On Testing

### Test 1: Deploy Docker Socket Version (Will Fail)

```bash
# Deploy
kubectl apply -f monitoring/promtail.yaml

# Check status (will be CrashLoopBackOff or Error)
kubectl get pods -n monitoring -l app=promtail-docker

# Check logs to see error
kubectl logs -n monitoring -l app=promtail-docker

# Expected error: Can't connect to Docker socket or no containers found

# Clean up
kubectl delete -f monitoring/promtail.yaml
```

### Test 2: Deploy Kubernetes-Native Version (Should Work)

```bash
# Deploy
kubectl apply -f monitoring/promtail-proper.yaml

# Check status (should be Running)
kubectl get pods -n monitoring -l app=promtail-kubernetes

# Verify log discovery
kubectl exec -n monitoring <promtail-pod> -- ls /var/log/pods/

# Check Promtail is collecting logs
kubectl logs -n monitoring <promtail-pod> | grep "Logs collected"

# Query in Grafana
# Go to Explore → Loki
# Query: {namespace="default", app="auth-service"}

# Clean up
kubectl delete -f monitoring/promtail-proper.yaml
```

### Test 3: Compare with log-forwarder

```bash
# log-forwarder is already running
kubectl get pods -n monitoring -l app=log-forwarder

# Check its logs
kubectl logs -n monitoring -l app=log-forwarder

# See the polling behavior (every 30 seconds)
# Notice: kubectl logs command visible in output
```

---

## Production Recommendations

### For Production Clusters:
✅ **Use promtail-proper.yaml** (Kubernetes-native)

**Why:**
- Industry standard
- Real-time log streaming
- Rich metadata from K8s API
- Scales with cluster
- Low resource usage

### For Development/Learning:
✅ **Use log-forwarder.yaml**

**Why:**
- Simple to understand
- Easy to debug
- No hostPath volumes
- Works everywhere

### Never Use in Production:
❌ **promtail.yaml** (Docker socket)

**Why:**
- Breaks on non-Docker runtimes
- Missing K8s metadata
- Not portable

---

## Key Learning Points

1. **Container Runtime Abstraction:**
   - Kubernetes hides container runtime details
   - Don't depend on Docker-specific features
   - Use Kubernetes APIs instead

2. **Log Storage Location:**
   - Logs are in `/var/log/pods/` (managed by kubelet)
   - Not in Docker socket or containerd socket
   - Structure: `<namespace>_<pod>_<uid>/<container>/`

3. **DaemonSet Pattern:**
   - One pod per node for node-local tasks
   - Used for logging, monitoring, networking
   - Examples: Promtail, Fluent Bit, node-exporter

4. **Service Discovery:**
   - kubernetes_sd_configs uses K8s API
   - Automatic pod discovery
   - Rich metadata (labels, annotations, namespace)

5. **Volume Types:**
   - **ConfigMap:** Configuration files
   - **hostPath:** Access node's filesystem
   - **emptyDir:** Temporary scratch space

6. **RBAC:**
   - ServiceAccount for pod identity
   - ClusterRole for permissions
   - ClusterRoleBinding to connect them

---

## Further Reading

- [Grafana Promtail Documentation](https://grafana.com/docs/loki/latest/clients/promtail/)
- [Kubernetes Logging Architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Kubernetes Service Discovery](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config)
- [DaemonSet Concept](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)

---

## Quick Reference

```bash
# View pod logs (kubectl way)
kubectl logs -n default <pod-name>

# View pod logs on node (direct file access)
kubectl exec -n monitoring <promtail-pod> -- cat /var/log/pods/default_<pod>_<uid>/<container>/0.log

# Check Loki has logs
curl http://localhost:3100/loki/api/v1/labels  # (after port-forward)

# Query logs in Grafana
{namespace="default"}
{app="auth-service"}
{namespace="default", app="payment-service"} |= "error"
```
