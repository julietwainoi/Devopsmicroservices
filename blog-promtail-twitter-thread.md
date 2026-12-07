# Twitter/X Thread: Promtail Docker Socket vs Kubernetes API

---

**Tweet 1/10** 🧵
Your Promtail config worked in Docker Compose but crashes in Kubernetes with "Cannot connect to Docker socket"?

Here's why and how to fix it. 🔽

#Kubernetes #DevOps #Logging

---

**Tweet 2/10**
❌ THE WRONG WAY:

```yaml
docker_sd_configs:
  - host: unix:///var/run/docker.sock
```

This fails because modern Kubernetes uses containerd, NOT Docker.

There's no Docker socket to connect to! 🚫

---

**Tweet 3/10**
✅ THE RIGHT WAY:

```yaml
kubernetes_sd_configs:
  - role: pod
```

Use Kubernetes API for service discovery instead of Docker socket.

Works with ANY container runtime (Docker, containerd, CRI-O) 🎯

---

**Tweet 4/10**
Why does this matter?

Kubernetes ABSTRACTS the container runtime:
- EKS uses containerd
- GKE uses containerd  
- AKS uses containerd
- kind uses containerd

Only Docker Swarm uses Docker socket! 🐳

---

**Tweet 5/10**
Where do logs actually live in Kubernetes?

📁 /var/log/pods/<namespace>_<pod>_<uid>/<container>/0.log

Kubelet writes them here, regardless of runtime.

Your Promtail should read from THIS path, not Docker! 📂

---

**Tweet 6/10**
Here's what happens under the hood:

1️⃣ App writes to stdout
2️⃣ Container runtime captures it
3️⃣ Kubelet writes to /var/log/pods/
4️⃣ Promtail reads these files
5️⃣ Ships to Loki

No Docker socket involved! ✅

---

**Tweet 7/10**
Key configuration changes:

OLD:
```yaml
volumeMounts:
  - mountPath: /var/run/docker.sock
```

NEW:
```yaml
volumeMounts:
  - mountPath: /var/log
    readOnly: true
```

Point to where kubelet stores logs! 📌

---

**Tweet 8/10**
Don't forget RBAC! 🔐

Promtail needs permission to query the K8s API:

```yaml
kind: ClusterRole
rules:
  - resources: [pods, nodes]
    verbs: [get, watch, list]
```

Without this, you'll get "Forbidden" errors.

---

**Tweet 9/10**
Pro tip: Use DaemonSet! 

One Promtail per node = distributed load.

Benefits:
✅ No single point of failure
✅ Logs stay local (less network traffic)
✅ Scales automatically with cluster
✅ Better performance

---

**Tweet 10/10**
TL;DR:

❌ Docker socket → K8s-specific, breaks portability
✅ Kubernetes API → Runtime-agnostic, works everywhere

Respect Kubernetes abstractions and your configs will be cloud-portable! ☁️

Full blog post: [link]
GitHub: github.com/julietwainoi/Devopsmicroservices

---

**BONUS TWEET**
Visual comparison for the visual learners out there:

[Attach image showing:
Left: Docker socket (X mark)
Right: Kubernetes API (checkmark)
With arrows showing the flow]

---

**ENGAGEMENT TWEET**
Have you hit this issue when migrating from Docker Compose to Kubernetes?

What other "works locally, fails in prod" moments have you experienced?

Share below! 👇 I'd love to hear your stories.

#DevOps #Kubernetes #Docker #CloudNative
