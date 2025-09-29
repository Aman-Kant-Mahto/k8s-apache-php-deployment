# 🚀 Apache-PHP Deployment on Minikube

This project demonstrates how to deploy a simple **Apache Webserver with PHP** on a local **Kubernetes cluster** using **Minikube** and **kubectl**.

---

## 📌 Objectives

* Build and run a Kubernetes cluster locally using Minikube.
* Deploy an Apache-PHP application using a Deployment manifest.
* Expose the app externally using a Service (NodePort).
* Scale deployments and manage pods.

---

## ⚙️ Tools Used

* [Minikube](https://minikube.sigs.k8s.io/docs/start/)
* [Kubectl](https://kubernetes.io/docs/reference/kubectl/)
* [Docker](https://www.docker.com/)

---

## 🛠️ Setup Steps

### 1️⃣ Start Minikube

```bash
minikube start
kubectl get nodes
```

📸 **Screenshot here:** *(<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f700b506-1588-4f77-ac5f-4c26733c296b" />
)*

---

### 2️⃣ Create Deployment

**deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: apache-php-deployment
  labels:
    app: apache-php
    region: india
spec:
  replicas: 2
  selector:
    matchLabels:
      app: apache-php
  template:
    metadata:
      labels:
        app: apache-php
        region: india
    spec:
      containers:
      - name: apache-php-container
        image: vimal13/apache-webserver-php
        ports:
        - containerPort: 80
```

Apply the deployment:

```bash
kubectl apply -f deployment.yaml
kubectl get pods
```

📸 **Screenshot here:** *(<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0d76a968-27e8-42cd-9401-203d37cd11e7" />
)*

---

### 3️⃣ Expose Deployment with Service

**service.yaml**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: apache-php-service
spec:
  type: NodePort
  selector:
    app: apache-php
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30008
```

Apply the service:

```bash
kubectl apply -f service.yaml
kubectl get svc
```

📸 **Screenshot here:** *(<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bd74df50-6202-436b-a510-153d7fc818a2" />)*

---

### 4️⃣ Access Application

```bash
minikube service apache-php-service
```

Or open in browser:
`http://<minikube-ip>:30008`

📸 **Screenshot here:** *(<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fe9ca9f2-7525-41c9-84fe-09144ff360b7" />)*

---

### 5️⃣ Scale Deployment

```bash
kubectl scale deployment apache-php-deployment --replicas=4
kubectl get pods
```
📸 **Screenshot here:** *(<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d1d45cd7-2008-4ecb-83ee-c1140f2a3be9" />)*
---

### 6️⃣ Debug / Logs

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```
📸 **Screenshot here:** *(<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f3d8df33-97d6-4ee6-8b32-a9b90602dcf3" />)*
---

## 📂 Deliverables

* **YAML Files** → `deployment.yaml`, `service.yaml`
* **Screenshots** → Minikube start, Deployment, Service, Website output

---

## ✅ Conclusion

You have successfully:
✔ Started Minikube cluster
✔ Deployed an Apache-PHP web app
✔ Exposed it via NodePort service
✔ Scaled pods
✔ Verified application is accessible locally

---

