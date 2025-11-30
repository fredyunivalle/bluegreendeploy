# Blue/Green Deployment Lab — Kubernetes (k3d + Codespaces)

Application: **Chontaduroholics**  
Versions used in this lab: `0.0.1`, `0.0.2`, `0.0.3`

---

# 🎯 Objective

This lab teaches students how to:

- Deploy multiple versions of an application in Kubernetes  
- Use the Blue/Green deployment pattern  
- Switch production traffic with zero downtime  
- Understand how Blue/Green **roles alternate**  
- Perform updates 0.0.1 → 0.0.2 → 0.0.3  
- Roll back instantly  
- Test each version through port-forward

---

# 📁 Folder Structure

```
k8s/
 ├── deployment-blue.yaml
 ├── deployment-green.yaml
 └── service.yaml
```

---

# 1️⃣ Blue Deployment (Production 0.0.1)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chontaduroholics-blue
  labels:
    app: chontaduroholics
    color: blue
spec:
  replicas: 2
  selector:
    matchLabels:
      app: chontaduroholics
      color: blue
  template:
    metadata:
      labels:
        app: chontaduroholics
        color: blue
    spec:
      containers:
        - name: chontaduroholics
          image: fredyball/chontaduroholics-app:0.0.1
          ports:
            - containerPort: 80
```

---

# 2️⃣ Green Deployment (Next Version 0.0.2)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chontaduroholics-green
  labels:
    app: chontaduroholics
    color: green
spec:
  replicas: 0
  selector:
    matchLabels:
      app: chontaduroholics
      color: green
  template:
    metadata:
      labels:
        app: chontaduroholics
        color: green
    spec:
      containers:
        - name: chontaduroholics
          image: fredyball/chontaduroholics-app:0.0.2
          ports:
            - containerPort: 80
```

---

# 3️⃣ Service (Traffic Router)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: chontaduroholics-service
spec:
  type: ClusterIP
  selector:
    app: chontaduroholics
    color: blue
  ports:
    - port: 80
      targetPort: 80
```

---

# 4️⃣ Apply Manifests

```
kubectl apply -f k8s/
kubectl get pods
```

---

# 5️⃣ Expose Production (Blue: 0.0.1)

```
kubectl port-forward svc/chontaduroholics-service 8080:80
```

Visit: http://localhost:8080  
✔ You should see **version 0.0.1**

---

# 6️⃣ Activate Green (0.0.2)

```
kubectl scale deployment/chontaduroholics-green --replicas=2
kubectl get pods
```

➡ This prepares Green but **does not receive traffic yet**.

---

# 7️⃣ Switch Traffic (Blue → Green)

```
kubectl patch svc chontaduroholics-service   --type='merge'   -p '{"spec":{"selector":{"color":"green"}}}'
```

### 🔁 Restart port-forward (required)
```
kubectl port-forward svc/chontaduroholics-service 8080:80
```

Now accessing http://localhost:8080 shows **version 0.0.2**.

---

# 🔵🟢 Version Role Rotation Explained

Before switch:
```
Blue  = 0.0.1 (production)
Green = 0.0.2 (staging)
```

After switch:
```
Blue  = 0.0.1 (idle)
Green = 0.0.2 (production)
```

➡ Green becomes the new “production baseline”.

Next release will update **Blue**.

---

# 8️⃣ Update Blue for Next Release (0.0.3)

```
kubectl set image deployment/chontaduroholics-blue   chontaduroholics=fredyball/chontaduroholics-app:0.0.3
kubectl scale deployment/chontaduroholics-blue --replicas=2
```

Now:

```
Green (production) = 0.0.2
Blue  (staging)    = 0.0.3
```

---

# 9️⃣ Switch Traffic (Green → Blue)

```
kubectl patch svc chontaduroholics-service   --type='merge'   -p '{"spec":{"selector":{"color":"blue"}}}'
```

### 🔁 Restart port-forward (required)
```
kubectl port-forward svc/chontaduroholics-service 8080:80
```

Now version 0.0.3 is production.

---

# 🔟 Rollback (Blue → Green)

If something breaks:

```
kubectl patch svc chontaduroholics-service   --type='merge'   -p '{"spec":{"selector":{"color":"green"}}}'
```

### 🔁 Restart port-forward (required)
```
kubectl port-forward svc/chontaduroholics-service 8080:80
```

Production returns to version 0.0.2.

---

# 🧠 Final Summary Table

| Step | Blue | Green | Production |
|------|------|--------|-------------|
| Start | 0.0.1 | — | Blue |
| Deploy 0.0.2 | 0.0.1 | 0.0.2 | Blue |
| Switch | 0.0.1 | 0.0.2 | **Green** |
| Deploy 0.0.3 | 0.0.3 | 0.0.2 | Green |
| Switch | 0.0.3 | 0.0.2 | **Blue** |

✔ Zero downtime  
✔ Safe staging environment  
✔ Instant rollbacks  
✔ Roles alternate each release  
✔ Port-forward restarted after every switch  

