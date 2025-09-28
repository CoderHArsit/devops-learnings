
# **Kubernetes (K8s) Basics Notes**

## **1. Cluster**

A Kubernetes **cluster** is a set of machines (nodes) that run containerized applications.

* **Control Plane (Master Node)** – manages the cluster (API server, scheduler, controller manager).
* **Worker Node** – runs the actual workloads (Pods).

---

## **2. Node**

A **node** is a single machine (VM or physical) in a cluster.

* **Components:**

  * `kubelet` – agent that runs on every node, communicates with the control plane.
  * `kube-proxy` – handles networking & load balancing.
  * Container runtime (Docker, containerd, etc.) – runs containers.

---

## **3. Pod**

* Smallest deployable unit in Kubernetes.
* One or more containers inside a pod share **networking and storage**.
* Pods are **ephemeral**; they can be destroyed & recreated by the system.

---

## **4. Deployment**

* Manages **replicas of pods**.
* Ensures **desired state** (number of pods, image version).
* Supports **rolling updates** and **rollbacks**.

---

## **5. Service**

* Exposes pods to **internal or external traffic**.
* Types:

  * `ClusterIP` → internal only
  * `NodePort` → accessible via node IP
  * `LoadBalancer` → cloud-managed external load balancer
  * `ExternalName` → DNS alias

---

## **6. Namespace**

* Virtual partition of a cluster.
* Useful for **environment separation** (dev/staging/prod) or **multi-team setups**.

---

## **7. ConfigMap**

* Stores **non-sensitive configuration data** for pods.
* Can be mounted as files or environment variables.

---

## **8. Secret**

* Stores **sensitive data** (passwords, tokens, keys).
* Encrypted in etcd (unlike ConfigMap).

---

## **9. Volume**

* Persistent storage for pods.
* Types: `emptyDir`, `hostPath`, `PersistentVolume (PV)`, `PersistentVolumeClaim (PVC)`.

---

## **10. StatefulSet**

* Manages **stateful applications** (databases).
* Provides **stable pod identity and storage**.

---

## **11. DaemonSet**

* Ensures a **pod runs on every node** (or subset).
* Useful for logging, monitoring, or network agents.

---

## **12. Job / CronJob**

* **Job:** Runs a task **once** until completion.
* **CronJob:** Runs a task on a **schedule** (like cron in Linux).

---

## **13. Ingress**

* Manages **HTTP/HTTPS traffic** to services.
* Provides **path-based routing**, TLS termination, and virtual hosts.

---

## **14. kubectl**

* CLI tool to interact with Kubernetes.
* Examples:

  ```bash
  kubectl get pods
  kubectl describe deployment my-app
  kubectl logs my-pod
  kubectl apply -f deployment.yaml
  ```

---

## **15. Kubeconfig**

* Configuration file that stores **cluster, user, and context info** for kubectl.

---

## **16. Helm**

* Kubernetes **package manager**.
* Helps deploy **charts** (predefined Kubernetes manifests) easily.

---

## **17. K9s**

* Terminal-based **UI for managing clusters**.
* Real-time view of pods, deployments, logs, and resource status.

---

This covers the **core terminology** for beginners.

---


![alt text](image.png)