# Auto-Scaling Project on AWS EKS

## Project Overview
This project demonstrates deploying a containerized Python Flask application on Amazon EKS (Elastic Kubernetes Service) with auto-scaling at both the pod level (using Horizontal Pod Autoscaler) and the node level (using Cluster Autoscaler). It ensures the application remains highly available and can scale dynamically during high traffic loads.

## Technologies Used
- AWS EKS – Managed Kubernetes cluster
- Kubernetes – Container orchestration
- Docker – Containerization
- Horizontal Pod Autoscaler (HPA) – Pod auto-scaling
- Cluster Autoscaler – Node auto-scaling
- AWS IAM – Role-based permissions
- kubectl – Kubernetes CLI
- Flask – Python web framework

## Project Structure
```
high-availability-app/
│── app.py                        # Flask application
│── Dockerfile                    # Docker build instructions
│── requirements.txt              # Python dependencies
│── deployment.yaml               # Kubernetes Deployment manifest
│── service.yaml                  # Kubernetes Service (LoadBalancer)
│── hpa.yaml                      # Horizontal Pod Autoscaler
│── cluster-autoscaler.yaml       # Cluster Autoscaler Deployment
│── README.md                     # Project Documentation
```

## Setup and Deployment

### Create EKS Cluster
Create a cluster via AWS Console or eksctl. Add a managed Node Group with at least 2 nodes. Attach correct IAM roles to allow autoscaling.

### Attach IAM Policy
Create IAM policy ClusterAutoscalerPolicy. Attach it to the Node Group IAM Role.

### Build and Push Docker Image
```bash
docker build -t flask-autoscale-app .
docker tag flask-autoscale-app:latest <ECR_REPO_URI>:latest
docker push <ECR_REPO_URI>:latest
```

### Deploy Application on EKS
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```
Verify:
```bash
kubectl get pods
kubectl get svc
```

### Apply Horizontal Pod Autoscaler
```bash
kubectl apply -f hpa.yaml
kubectl get hpa
```

### Deploy Cluster Autoscaler
```bash
kubectl apply -f cluster-autoscaler.yaml
kubectl -n kube-system get pods -l app=cluster-autoscaler
```

### Run Stress Test (Optional)
```bash
kubectl run -i --tty load-generator --rm --image=busybox -- /bin/sh
while true; do wget -q -O- http://<LoadBalancerDNS>; done
```

## Verification
- Pods Scaling: Run `kubectl get pods -w` and observe pods scaling based on CPU usage.
- Nodes Scaling: Run `kubectl get nodes -w` and check AWS Console → EC2 → Instances for new nodes.
- Service Exposure: Application accessible via LoadBalancer DNS.

## Expected Outcomes
- Application is deployed on AWS EKS.
- LoadBalancer provides external access.
- HPA increases/decreases pod replicas based on CPU load.
- Cluster Autoscaler adds/removes EC2 nodes dynamically.
- Stress test demonstrates scaling in action.

## Screenshots to Include
- AWS EKS cluster creation
- Node group IAM role with attached policy
- `kubectl get pods` showing scaling
- HPA status with CPU thresholds
- Cluster Autoscaler logs
- EC2 instances scaling in/out
- GitHub repository with code and manifests

## Conclusion
This project showcases a high-availability Kubernetes setup on AWS EKS with both pod-level and node-level auto-scaling. It ensures cost efficiency and reliability by scaling up during peak loads and scaling down during idle times.

## Author
Animesh Anand  
📧 animesh.anand2001@gmail.com

## ScreenShots

![alt text](<Screenshot 2025-09-25 164135.png>) ![alt text](<Screenshot 2025-09-25 171356.png>) ![alt text](<Screenshot 2025-09-25 172437.png>) ![alt text](<Screenshot 2025-09-25 172701.png>) ![alt text](<Screenshot 2025-09-25 172909.png>) ![alt text](<Screenshot 2025-09-25 173243.png>) ![alt text](<Screenshot 2025-09-25 173335.png>) ![alt text](<Screenshot 2025-09-25 173849.png>) ![alt text](<Screenshot 2025-09-25 174023.png>) ![alt text](<Screenshot 2025-09-25 175615.png>) ![alt text](<Screenshot 2025-09-25 181057.png>) ![alt text](<Screenshot 2025-09-25 154156.png>) ![alt text](<Screenshot 2025-09-25 154738.png>) ![alt text](<Screenshot 2025-09-25 160952.png>)
