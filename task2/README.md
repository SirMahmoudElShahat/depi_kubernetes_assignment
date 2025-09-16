## Task 2 - MySQL Pod with Secret

- Created a Secret to hold MySQL root password.
- Created a PVC to persist MySQL data.
- Created a Pod running MySQL 5.7, with password taken from Secret.
- Created a ClusterIP Service to expose port 3306.

### Test
1. Apply all resources:
   ```bash
   kubectl apply -f secret.yaml
   kubectl apply -f pvc.yaml
   kubectl apply -f pod.yaml
   kubectl apply -f service.yaml
