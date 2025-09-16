## Task 1 - Nginx Pod with ConfigMap, PV/PVC, and ClusterIP Service

- Created a ConfigMap to change nginx default port from 80 to 82.
- Created a PersistentVolume and PersistentVolumeClaim to mount index.html from host path `/data/nginx`.
- Created a Pod running nginx with mounted config and html.
- Created a ClusterIP Service exposing port 80 → targetPort 82.
- Tested using curl:
  - `kubectl run curlpod --image=nginx -it --rm -- bash`
  - Inside curlpod: `curl <PodIP>:80` and `curl <ClusterIP>`.
