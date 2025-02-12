source: https://github.com/CorentinTh/it-tools

## installation

```sh
Namespace=it-tools

kubectl apply -n ${Namespace} -f kubernetes-it-tools.yaml
```

<details>
<summary>the yaml definition</summary>

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: it-tools
  labels:
    app: it-tools
spec:
  minReadySeconds: 10
  replicas: 1
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: it-tools
  template:
    metadata:
      labels:
        app: it-tools
    spec:
      containers:
      - name: it-tools
        image: ghcr.io/corentinth/it-tools:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "500m"
            memory: "256Mi"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: it-tools
spec:
  selector:
    app: it-tools
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: it-tools
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: it-tools
  minReplicas: 1
  maxReplicas: 2
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
```
</details>

## usage

```sh
kubectl get service -n ${Namespace} it-tools
```

(read IP/port from load balancer)

- directly connect to external IP

- or, proxy forward: `kubectl port-forward -n ${Namespace} service/it-tools 8080:80`
  - open http://localhost:8080/
