# Kubernetes deployment file
```yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: shb-app
spec:
  replicas: 5
  selector:
    matchLabels:
      app: shb-app
  template:
    metadata:
      labels:
        app: shb-app
    spec:
      containers:
        - name: shb-app
          image: shb-app:latest
          ports:
            - containerPort: 80

```
# Service ClusterIP, NodePort and LoadBalancer
## ClusterIP
```yaml

apiVersion: v1
kind: Service
metadata:
  name: shb-service
spec:
  selector:
    app: shb-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

## NodePort
```yaml

apiVersion: v1
kind: Service
metadata:
  name: shb-service
spec:
  selector:
    app: shb-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
  type: NodePort

```

## LoadBalancer
```yaml
apiVersion: v1
kind: Service
metadata:
  name: shb-service
spec:
  selector:
    app: shb-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: Loadbalancer
  
