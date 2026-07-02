# Online Boutique DevOps Project

Manual Kubernetes deployment for the **Online Boutique** microservices application.

This project deploys a real microservices-based e-commerce application on a local Kubernetes cluster using custom Kubernetes YAML files written manually under the `kuburnetes-files/` directory.

The goal of this project is to understand how microservices are containerized, deployed, connected, exposed, and troubleshooted on Kubernetes.

---

## Project Overview

Online Boutique is a microservices-based e-commerce application where users can browse products, add items to the cart, change currency, and complete checkout.

In this project, I deployed the main application services manually on Kubernetes.

I used the source code from the `src/` directory, built the required container images manually, imported them into `containerd`, and created my own Kubernetes YAML files.

---

## Architecture

The frontend is the entry point of the application.

Users access the application through the frontend NodePort service. The frontend then communicates with the backend services inside the Kubernetes cluster.

Most backend services are exposed internally using ClusterIP services because they only need to communicate inside the cluster.

Redis is used by the cart service to store shopping cart data. 

<img width="1435" height="822" alt="architecture" src="https://github.com/user-attachments/assets/6135fae6-2463-43e9-bc7b-768afefe012c" />


---

## Deployed Services

| Service | Purpose | Service Type | Port |
|---|---|---:|---:|
| frontendservice | Web UI accessed by the user | NodePort | 30080 → 8080 |
| productcatalogservice | Provides product information | ClusterIP | 3550 |
| cartservice | Handles shopping cart logic | ClusterIP | 7070 |
| redis-cart | Stores cart data | ClusterIP | 6379 |
| currencyservice | Handles currency conversion | ClusterIP | 7000 |
| paymentservice | Simulates payment processing | ClusterIP | 50051 |
| shippingservice | Calculates shipping information | ClusterIP | 50051 |
| emailservice | Simulates confirmation emails | ClusterIP | 8080 |
| checkoutservice | Coordinates the checkout process | ClusterIP | 5050 |
| recommendationservice | Provides product recommendations | ClusterIP | 8080 |
| adservice | Provides ads to the frontend | ClusterIP | 9555 |

---

## Final Result

The application was successfully deployed and accessed from the browser using the frontend NodePort service.

Final access URL:

```text
http://192.168.1.14:30080


```

**Screenshot:** Application running in the browser.

<img width="1917" height="977" alt="app-running" src="https://github.com/user-attachments/assets/85958a86-fa59-45e2-87e3-db509890ae90" />


---

## Project Structure

The repository was cleaned to keep only the files required for this manual Kubernetes deployment.

```text
OnlineBoutiqueDevops/
├── src/
│   ├── adservice/
│   ├── cartservice/
│   ├── checkoutservice/
│   ├── currencyservice/
│   ├── emailservice/
│   ├── frontend/
│   ├── paymentservice/
│   ├── productcatalogservice/
│   ├── recommendationservice/
│   └── shippingservice/
│
├── kuburnetes-files/
│   ├── adservice.yaml
│   ├── cartservice.yaml
│   ├── checkoutservice.yaml
│   ├── currencyservice.yaml
│   ├── emailservice.yaml
│   ├── frontendservice.yaml
│   ├── paymentservice.yaml
│   ├── productcatalogservice.yaml
│   ├── recommendationservice.yaml
│   ├── redis-cart.yaml
│   └── shippingservice.yaml
│
├── README.md
├── .gitignore
└── LICENSE
```

---

## What I Built Manually

In this project, I manually completed the following steps:

1. Built the required Docker images from the source code.
2. Imported the images into `containerd` because Kubernetes uses `containerd` as the runtime.
3. Created custom Kubernetes YAML files manually.
4. Deployed all resources inside the `online-boutique` namespace.
5. Created Deployments and Services for the microservices.
6. Added Redis persistent storage using PV and PVC.
7. Exposed the frontend using NodePort.
8. Verified that the application works from the browser.


---

## ClusterIP and NodePort

In this project, I used two Kubernetes Service types:

### ClusterIP

`ClusterIP` is used for internal communication inside the Kubernetes cluster.

Most backend services use ClusterIP because they do not need to be accessed directly from outside the cluster.

Examples:

```text
productcatalogservice:3550
cartservice:7070
redis-cart:6379
checkoutservice:5050
```

This means other Pods inside the same namespace can communicate using Kubernetes DNS names.

### NodePort

`NodePort` is used to expose the frontend outside the cluster.

The frontend service uses:

```text
NodePort: 30080
Container port: 8080
```

The traffic flow is:

```text
Browser
  ↓
192.168.1.14:30080
  ↓
frontendservice
  ↓
frontend Pod on port 8080
```

---

## Building the Images

Each microservice has its own Dockerfile inside the `src/` directory.

I built the required images manually from the source code.

Example:

```bash
cd src/productcatalogservice
sudo docker build -t online-boutique/productcatalogservice:v1 .
```

The same process was repeated for the required services:

```text
adservice
cartservice
checkoutservice
currencyservice
emailservice
frontend
paymentservice
productcatalogservice
recommendationservice
shippingservice
```

---

## Why Images Were Imported into containerd

The Kubernetes cluster uses `containerd` as the container runtime.

Docker was used only to build the images, but Kubernetes does not directly use Docker images from the Docker engine.

Because of that, every image was exported from Docker and imported into `containerd`.

Example:

```bash
sudo docker save online-boutique/productcatalogservice:v1 -o /tmp/productcatalogservice.tar
sudo ctr -n k8s.io images import /tmp/productcatalogservice.tar
sudo rm -f /tmp/productcatalogservice.tar
```

After importing the image into `containerd`, Kubernetes could use it to start the Pods.

---

## Why imagePullPolicy Was Set to Never

The Kubernetes YAML files use:

```yaml
imagePullPolicy: Never
```

This tells Kubernetes:

```text
Do not pull the image from Docker Hub.
Use the local image that already exists inside containerd.
```

This was required because the images were built locally inside the VM and imported manually into `containerd`.

If the image is missing from `containerd`, the Pod will fail with:

```text
ErrImageNeverPull
```

---

## Environment Variables

Environment variables were used to pass runtime configuration to the containers.

Instead of hardcoding service addresses inside the application code, Kubernetes passes them when the container starts.

Example from `cartservice`:

```yaml
env:
  - name: REDIS_ADDR
    value: "redis-cart:6379"
```

This tells `cartservice` to connect to Redis using:

```text
redis-cart:6379
```

Example from `checkoutservice`:

```yaml
env:
  - name: PRODUCT_CATALOG_SERVICE_ADDR
    value: "productcatalogservice:3550"
  - name: SHIPPING_SERVICE_ADDR
    value: "shippingservice:50051"
  - name: PAYMENT_SERVICE_ADDR
    value: "paymentservice:50051"
  - name: EMAIL_SERVICE_ADDR
    value: "emailservice:8080"
  - name: CURRENCY_SERVICE_ADDR
    value: "currencyservice:7000"
  - name: CART_SERVICE_ADDR
    value: "cartservice:7070"
```

The checkout service needs these values because it coordinates the checkout process and communicates with multiple backend services.

---

## Redis Persistent Storage

Redis is used by `cartservice` to store shopping cart data.

For Redis, I created:

```text
PersistentVolume
PersistentVolumeClaim
Deployment
Service
```

The Redis container stores its data inside:

```text
/data
```

This path is connected to a PersistentVolumeClaim, so Redis data is not only stored inside the container filesystem.

Redis is accessed inside the cluster using:

```text
redis-cart:6379
```

The storage flow is:

```text
cartservice
  ↓
redis-cart:6379
  ↓
Redis Pod
  ↓
/data
  ↓
PersistentVolumeClaim
```

---

## Deployment Order

The services were deployed in a controlled order to avoid dependency issues.

First, I deployed the namespace:

```bash
kubectl create namespace online-boutique
```

Then I deployed the base services:

```bash
kubectl apply -f kuburnetes-files/productcatalogservice.yaml
kubectl apply -f kuburnetes-files/currencyservice.yaml
kubectl apply -f kuburnetes-files/paymentservice.yaml
kubectl apply -f kuburnetes-files/shippingservice.yaml
kubectl apply -f kuburnetes-files/emailservice.yaml
kubectl apply -f kuburnetes-files/redis-cart.yaml
```

After that, I deployed the services that depend on them:

```bash
kubectl apply -f kuburnetes-files/cartservice.yaml
kubectl apply -f kuburnetes-files/recommendationservice.yaml
kubectl apply -f kuburnetes-files/checkoutservice.yaml
kubectl apply -f kuburnetes-files/adservice.yaml
kubectl apply -f kuburnetes-files/frontendservice.yaml
```

---

## Verification

### Pods

I verified that all main application Pods were running successfully.

```bash
kubectl get pods -n online-boutique
```

**Screenshot:** Pods running successfully.

<img width="911" height="232" alt="pods-running" src="https://github.com/user-attachments/assets/434ec5d3-0ab9-4fe6-93a4-2d2b5f8303cb" />

---

### Services

I verified that all Kubernetes Services were created successfully.

Most backend services are exposed internally using `ClusterIP`.

The frontend service is exposed externally using `NodePort`.

```bash
kubectl get svc -n online-boutique
```


**Screenshot:** Kubernetes services.


<img width="897" height="242" alt="services" src="https://github.com/user-attachments/assets/9e96c7a8-a0dd-4eaf-b1d7-3ecb79c95c3d" />


---

### Redis Persistent Storage

I verified that Redis persistent storage was created and bound successfully.

```bash
kubectl get pv,pvc -n online-boutique
```

Redis uses a PersistentVolumeClaim to store cart data outside the container filesystem.

This allows Redis data to be stored on persistent storage instead of depending only on the running container.

**Screenshot:** Redis PV and PVC.


<img width="902" height="180" alt="pv-pvc" src="https://github.com/user-attachments/assets/7a199805-6916-46b6-8714-3122c4eb52f0" />

---

### Images in containerd

I verified that the custom-built application images were imported successfully into `containerd`.

```bash
sudo crictl images | grep online-boutique
```

This confirms that Kubernetes can find and run the locally built images.

**Screenshot:** Custom images available in containerd.

<img width="901" height="212" alt="containerd-images" src="https://github.com/user-attachments/assets/452bb89a-f793-467c-8fa0-34be61394e3a" />

---

---

## Problems Faced and Solutions

### 1. Docker images were not visible to Kubernetes

At the beginning, the images were built using Docker, but Kubernetes could not find them.

This happened because the Kubernetes cluster uses `containerd` as the container runtime, while Docker stores images inside the Docker engine.

**Solution:**

I exported each Docker image as a `.tar` file and imported it into `containerd`.

```bash
sudo docker save online-boutique/productcatalogservice:v1 -o /tmp/productcatalogservice.tar
sudo ctr -n k8s.io images import /tmp/productcatalogservice.tar
sudo rm -f /tmp/productcatalogservice.tar
```

---

### 2. ErrImageNeverPull

Some Pods failed with `ErrImageNeverPull`.

This happened because the YAML files used:

```yaml
imagePullPolicy: Never
```

So Kubernetes did not try to pull the image from the internet. It expected the image to already exist locally inside `containerd`.

**Solution:**

I rebuilt the missing images and imported them again into `containerd`.

---

### 3. DiskPressure

The Kubernetes node entered `DiskPressure`.

This happened because Docker builds, image layers, and temporary `.tar` files consumed a lot of disk space.

**Solution:**

I cleaned unused Docker cache, removed temporary image tar files, and deleted unused images to free disk space.

---

### 4. Swap caused node issues

Swap was enabled temporarily during heavy builds, but Kubernetes requires swap to be disabled by default.

When swap was enabled, the node became unstable.

**Solution:**

I disabled swap before running the Kubernetes workloads again.

```bash
sudo swapoff -a
sudo systemctl restart kubelet
```

---

---

## Final Status

The Online Boutique application was successfully deployed manually on Kubernetes.

Final result:

```text
All main application Pods are Running.
All backend services are reachable inside the cluster.
Redis persistent storage is configured.
Frontend is exposed using NodePort.
The application is accessible from the browser.
```
---
## Summary

This project demonstrates a manual Kubernetes deployment of a real microservices application.

The main concepts practiced in this project were:

- Kubernetes Deployments
- Kubernetes Services
- ClusterIP and NodePort
- Environment variables
- Redis persistent storage using PV and PVC
- Docker image building
- containerd image import
- Local image usage with `imagePullPolicy: Never`
- Service-to-service communication inside Kubernetes
- Kubernetes troubleshooting
