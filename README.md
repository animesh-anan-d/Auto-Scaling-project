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
<img width="1369" height="663" alt="Screenshot 2025-09-25 154156" src="https://github.com/user-attachments/assets/96ad7492-f313-439d-b2f5-5312d6b152f9" />
<img width="1919" height="716" alt="Screenshot 2025-09-25 154738" src="https://github.com/user-attachments/assets/49831c8f-9fda-4d31-a751-cd601cce3bd0" />
<img width="1919" height="779" alt="Screenshot 2025-09-25 160952" src="https://github.com/user-attachments/assets/2b9d22f5-26c5-4ad5-af6d-1a982de7e9fd" />
<img width="1916" height="903" alt="Screenshot 2025-09-25 164135" src="https://github.com/user-attachments/assets/24098af6-e41e-4fac-adbf-7e26cba7cf68" />
<img width="1568" height="85" alt="Screenshot 2025-09-25 171356" src="https://github.com/user-attachments/assets/9d5360d7-7ab0-4c33-b89f-e1f9db06323e" />
<img width="1919" height="643" alt="Screenshot 2025-09-25 172437" src="https://github.com/user-attachments/assets/2c4dd976-1357-41d3-8ad7-2a612934d9ac" />
<img width="1919" height="406" alt="Screenshot 2025-09-25 172701" src="https://github.com/user-attachments/assets/a8b261ef-bbf7-4ebd-8cad-61f31e2ab8d9" />
<img width="1919" height="735" alt="Screenshot 2025-09-25 172909" src="https://github.com/user-attachments/assets/e34c677f-da81-43cf-8f52-ddcf12a91b39" />
<img width="1919" height="157" alt="Screenshot 2025-09-25 173243" src="https://github.com/user-attachments/assets/e49504ca-0661-45b8-99eb-13303947f276" />
<img width="1652" height="244" alt="Screenshot 2025-09-25 173335" src="https://github.com/user-attachments/assets/7124438d-f9f1-432f-8564-31fd8c9d8f79" />
<img width="1019" height="285" alt="Screenshot 2025-09-25 173849" src="https://github.com/user-attachments/assets/7dbaa172-8e4c-4e10-878b-99c08f1d4af4" />
<img width="1452" height="149" alt="Screenshot 2025-09-25 174023" src="https://github.com/user-attachments/assets/ae19c393-e2cd-4231-96fd-9337b51427d2" />
<img width="1919" height="834" alt="Screenshot 2025-09-25 175615" src="https://github.com/user-attachments/assets/75851548-2dd5-41d6-8cd3-5e5c1ccfee00" />
<img width="1919" height="360" alt="Screenshot 2025-09-25 181057" src="https://github.com/user-attachments/assets/96c94411-962d-4a19-96a7-7c618ecae9d5" />
