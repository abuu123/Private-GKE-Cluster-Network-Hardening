# Private-GKE-Cluster-Network-Hardening
🔹 Step 1 — Enable Required APIs
gcloud services enable \
  container.googleapis.com \
  compute.googleapis.com \
  cloudresourcemanager.googleapis.com

  Step 2 — Create Private Cluster
gcloud container clusters create secure-cluster \
  --zone us-west1-b \
  --num-nodes 3 \
  --enable-ip-alias \
  --enable-private-nodes \
  --enable-private-endpoint \
  --master-ipv4-cidr 172.16.0.32/28 \
  --workload-pool=$DEVSHELL_PROJECT_ID.svc.id.goog

  🔹 Step 3 — Setup Cloud NAT for Node Internet Access
  # Create a Cloud Router
gcloud compute routers create gke-nat-router \
  --network default \
  --region us-west1

# Create Cloud NAT
gcloud compute routers nats create gke-nat \
  --router=gke-nat-router \
  --auto-allocate-nat-external-ips \
  --region us-west1
  
🔹 Step 4 — Deploy Your Secure App on Private Cluster
kubectl create deployment secure-app \
  --image=us-west1-docker.pkg.dev/$DEVSHELL_PROJECT_ID/abu-repo/secure-app:v1

kubectl expose deployment secure-app \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080

  🔹 Step 5 — Apply Network Policy for Pod Isolation

Create network-policy.yaml:

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-only-ingress
spec:
  podSelector:
    matchLabels:
      app: secure-app
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: secure-app
    ports:
    - protocol: TCP
      port: 8080

Apply:

kubectl apply -f network-policy.yaml

Step 6 — Restrict LoadBalancer Access
gcloud compute firewall-rules create allow-secure-app \
  --allow tcp:80 \
  --source-ranges 172.101.1.106/32 \
  --target-tags secure-app

  
  
