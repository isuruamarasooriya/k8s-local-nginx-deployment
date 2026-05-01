# Local Kubernetes Deployment: Nginx Web Server ☁️🚢

This project demonstrates a local Kubernetes deployment of a highly available Nginx web server using Docker Desktop and Kubernetes manifests.

## 🛠️ Technologies Used
* **Kubernetes (K8s):** Container Orchestration
* **Docker Desktop:** Local K8s environment and containerization
* **YAML:** Infrastructure definition

## 📝 Project Structure
* `nginx-deployment.yaml`: Defines the ReplicaSet (2 pods) to ensure high availability.
* `nginx-service.yaml`: Configures a NodePort service to expose the application to the local environment.

## 🚀 How to Run Locally
1. Start Docker Desktop and enable Kubernetes.
2. Apply the deployment: `kubectl apply -f nginx-deployment.yaml`
3. Apply the service: `kubectl apply -f nginx-service.yaml`
4. Use Port-Forwarding to access the app: `kubectl port-forward service/my-nginx-service 8080:80`
5. Open your browser and navigate to `http://localhost:8080`.

## 💡 Troubleshooting Note
During this lab, I encountered an `ErrImagePull` error due to network instability. I successfully resolved it by:
1. Inspecting pod events using `kubectl describe`.
2. Manually pulling the image (`docker pull nginx:latest`) and utilizing the shared Docker/K8s image cache.