source: https://github.com/Stirling-Tools/Stirling-PDF

## preparations

We need to create a namespace and the required persistent storage for the application.

```sh
export Namespace=stirling-pdf
#kubectl apply -f 01_namespace.yaml
kubectl create ns ${Namespace}

kubectl apply -n ${Namespace} -f 02_storage.yaml
```

the file `01_namespace.yaml`:
<details>
<summary>yaml definition</summary>

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: stirling-pdf
```
</details>

the file `02_storage.yaml`:
<details>
<summary>yaml definition</summary>

```yaml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: stirling-pdf-training-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data/stirling-pdf/training"
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: stirling-pdf-configs-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data/stirling-pdf/configs"
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: stirling-pdf-custom-files-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data/stirling-pdf/custom-files"
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: stirling-pdf-logs-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data/stirling-pdf/logs"
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: stirling-pdf-pipeline-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data/stirling-pdf/pipeline"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: stirling-pdf-training-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: stirling-pdf-configs-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: stirling-pdf-custom-files-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: stirling-pdf-logs-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: stirling-pdf-pipeline-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```
</details>


## installation

```sh
kubectl apply -n ${Namespace} -f kubernetes-stirling-pdf.yaml
```

the file `kubernetes-stirling-pdf.yaml`:
<details>
<summary>yaml definition</summary>

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: stirling-pdf
  labels:
    app: stirling-pdf
spec:
  minReadySeconds: 300
  replicas: 1
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: stirling-pdf
  template:
    metadata:
      labels:
        app: stirling-pdf
    spec:
      containers:
      - name: stirling-pdf
        image: stirlingtools/stirling-pdf:latest-fat
        ports:
        - containerPort: 8080
        env:
        - name: DOCKER_ENABLE_SECURITY
          value: "false"
        - name: INSTALL_BOOK_AND_ADVANCED_HTML_OPS
          value: "false"
        - name: LANGS
          value: "en_US"
        volumeMounts:
        - name: training-data
          mountPath: /usr/share/tessdata
        - name: extra-configs
          mountPath: /configs
        - name: custom-files
          mountPath: /customFiles
        - name: logs
          mountPath: /logs
        - name: pipeline
          mountPath: /pipeline
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /
            port: 8080
          initialDelaySeconds: 300
          periodSeconds: 10
          timeoutSeconds: 5
        readinessProbe:
          httpGet:
            path: /
            port: 8080
          initialDelaySeconds: 300
          periodSeconds: 10
      volumes:
      - name: training-data
        persistentVolumeClaim:
          claimName: stirling-pdf-training-pvc
      - name: extra-configs
        persistentVolumeClaim:
          claimName: stirling-pdf-configs-pvc
      - name: custom-files
        persistentVolumeClaim:
          claimName: stirling-pdf-custom-files-pvc
      - name: logs
        persistentVolumeClaim:
          claimName: stirling-pdf-logs-pvc
      - name: pipeline
        persistentVolumeClaim:
          claimName: stirling-pdf-pipeline-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: stirling-pdf
spec:
  selector:
    app: stirling-pdf
  ports:
  - port: 8080
    targetPort: 8080
  type: LoadBalancer
```
</details>


## connect

```sh
kubectl get service -n ${Namespace} stirling-pdf
```

(read IP/port from load balancer)

- directly connect to external IP

- or, proxy forward: `kubectl port-forward -n ${Namespace} service/stirling-pdf 8081:8080`
  - open http://localhost:8081/

