# Docker Socket vs Kubernetes API: Why Your Promtail Config is Failing

## The Problem

You configured Promtail to collect logs from your Kubernetes pods, but it keeps crashing with:

```
error: Cannot connect to Docker socket at /var/run/docker.sock
```

Sound familiar? Here's what's happening and how to fix it.

---

## ❌ The Wrong Way (Docker Socket)

```yaml
# This DOESN'T work in Kubernetes
scrape_configs:
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock  # ❌ Fails!
```

**Why it fails:**
- Modern Kubernetes uses **containerd**, not Docker
- No Docker socket exists at `/var/run/docker.sock`
- Even if it did, it lacks Kubernetes metadata (namespaces, pod names, labels)

---

## ✅ The Right Way (Kubernetes API)

```yaml
# This WORKS in Kubernetes
scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:        # ✅ Use K8s API
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_namespace]
        action: keep
        regex: default
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
```

**Why it works:**
- Uses Kubernetes API for service discovery
- Reads logs from `/var/log/pods/` (managed by kubelet)
- Works with **any** container runtime (Docker, containerd, CRI-O)
- Gets full Kubernetes metadata automatically

---

## Side-by-Side Comparison

| Feature | Docker Socket | Kubernetes API |
|---------|--------------|----------------|
| **Works in K8s?** | ❌ No | ✅ Yes |
| **Runtime-agnostic?** | ❌ Docker only | ✅ All runtimes |
| **K8s metadata?** | ❌ Limited | ✅ Full access |
| **Cloud portable?** | ❌ No | ✅ Yes |

---

## The Fix: 3 Steps

### 1. Update scrape config
```yaml
kubernetes_sd_configs:
  - role: pod
```

### 2. Change volume mount
```yaml
volumeMounts:
  - name: varlog
    mountPath: /var/log  # ← Where kubelet stores logs
```

### 3. Add RBAC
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
```

---

## Key Takeaway

> When working with Kubernetes, always use Kubernetes APIs, not Docker-specific features.

Kubernetes abstracts the container runtime for good reasons:
- Portability across clouds
- Flexibility to switch runtimes
- Future-proofing

Respect the abstraction, and your configs will work everywhere.

---

## Full Configuration

**Working Promtail DaemonSet:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: promtail
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: promtail
  template:
    spec:
      serviceAccountName: promtail
      containers:
        - name: promtail
          image: grafana/promtail:2.9.0
          volumeMounts:
            - name: config
              mountPath: /etc/promtail
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: promtail-config
        - name: varlog
          hostPath:
            path: /var/log
```

---

## Want to Learn More?

I wrote a detailed blog post comparing both approaches with:
- Complete working examples
- Visual diagrams
- Debugging tips
- Performance considerations

👉 Read the full article: [link to full blog]

🔗 GitHub repo with working configs: [github.com/julietwainoi/Devopsmicroservices](https://github.com/julietwainoi/Devopsmicroservices)

---

**Have you hit this issue?** Drop a comment with your experience! 👇

#Kubernetes #Promtail #DevOps #Logging #Observability
