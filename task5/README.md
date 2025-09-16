## Task 5 - Namespace Limits

### What I Did
- Created a new namespace `depi`.
- Added a `ResourceQuota` to limit:
  - Only **1 Pod**
  - Only **1 Deployment**
- Tried to create a Deployment with **3 replicas**.

### Expected Behavior
- The Deployment will be created, but the quota prevents more than 1 pod from running.
- When running:
  ```bash
  kubectl get pods -n depi
