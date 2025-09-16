## Task 4 - Pod with Two Nginx Containers

### What I Did
- Created a ConfigMap to run the second Nginx container on port 50.
- Created a Pod with 2 containers:
  - First container: Nginx listening on port 80.
  - Second container: Nginx listening on port 50 (via ConfigMap).
- Shared an `emptyDir` volume to allow editing `index.html` for both containers.
- Created a ClusterIP Service exposing both ports (80 and 50).

### Test
1. Apply resources:
   ```bash
   kubectl apply -f configmap.yaml
   kubectl apply -f pod.yaml
   kubectl apply -f service.yaml
