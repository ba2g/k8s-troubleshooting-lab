# Kubernetes Troubleshooting & Hands-on Lab 🚀

This project demonstrates advanced Kubernetes troubleshooting techniques, debugging workflows, and container inspection methods.

## 🛠 Skills Demonstrated
* **Cluster Management:** Operating with Minikube and Kubectl.
* **Fault Diagnosis:** Identifying `CrashLoopBackOff` and `Exit Code` errors.
* **Pod Inspection:** Using `describe`, `logs`, and `exec` for deep-dive analysis.
* **Network & Env Validation:** Verifying service discovery and egress traffic from within pods.

## 🕵️‍♂️ Troubleshooting Workflow

### 1. Identifying the "Failed" State
When a pod is failing, the first step is to check the status and event logs:
```bash
kubectl get pods
kubectl describe pod <pod-name>