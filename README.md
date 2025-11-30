# Blue/Green Deployment Lab — Kubernetes (k3d + Codespaces)

Application: **Chontaduroholics**  
Versions: `0.0.1`, `0.0.2`, `0.0.3`  
Environment: GitHub Codespaces + k3d

## Objective

This lab teaches students how to:

- Deploy multiple versions of the same application in Kubernetes
- Route traffic between versions using a Blue/Green strategy
- Perform zero-downtime switches between deployments
- Validate a new version before going live
- Roll back instantly without deleting resources

## Folder Structure

```
k8s/
 ├── deployment-blue.yaml
 ├── deployment-green.yaml
 └── service.yaml
```

## 1. Blue Deployment (Production Version)

File: `k8s/deployment-blue.yaml`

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

## 2. Green Deployment (New Version, No Traffic)

File: `k8s/deployment-green.yaml`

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

## 3. Service (Traffic Controller)

File: `k8s/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: chontaduroholics-service
  labels:
    app: chontaduroholics
spec:
  type: ClusterIP
  selector:
    app: chontaduroholics
    color: blue
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

## 4. Apply the Manifests

```
kubectl apply -f k8s/deployment-blue.yaml
kubectl apply -f k8s/deployment-green.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods
kubectl get svc
```

## 5. Expose the App

```
kubectl port-forward svc/chontaduroholics-service 8080:80
```

Open: http://localhost:8080

## 6. Activate Green (No Traffic Yet)

```
kubectl scale deployment chontaduroholics-green --replicas=2
kubectl get pods
```

## 7. Switch Blue ➜ Green

```
kubectl edit svc/chontaduroholics-service
```

Change selector:

```
color: blue → color: green
```

## 8. Update Green to Version 0.0.3

```
kubectl set image deployment/chontaduroholics-green \
  chontaduroholics=fredyball/chontaduroholics-app:0.0.3
```

## 9. Rollback (Green ➜ Blue)

```
kubectl edit svc/chontaduroholics-service
```

Change:

```
color: green → color: blue
```

## Summary

Blue = current production  
Green = next version  
Switch traffic with a simple label change  
Rollback instantly  
