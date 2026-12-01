minikube start --cpus=3 --memory=3500m --driver=docker
 
# Step 2: Build and load images
# Build sidecar and load
docker build -t logshield-sidecar:latest -f sidecar/Dockerfile .
docker save logshield-sidecar:latest -o sidecar.tar
docker cp sidecar.tar minikube:/home/docker/sidecar.tar
docker exec minikube ctr --namespace k8s.io images import /home/docker/sidecar.tar
docker exec minikube rm -f /home/docker/sidecar.tar
Remove-Item -Force sidecar.tar
 
# Build target app
minikube image build -t logshield-protected-app:latest -f target-app/Dockerfile target-app/
 
# Build dashboard and load
docker build -t logshield-dashboard:latest -f dashboard/Dockerfile dashboard/
docker save logshield-dashboard:latest | minikube image load --overwrite=true -
 
# Step 3: Deploy to Kubernetes
kubectl apply -f k8s/rbac.yaml
kubectl apply -f k8s/microservices.yaml
 
# Step 4: Verify all 7 pods reach 2/2 Running
kubectl get pods -n logshield-protected -w