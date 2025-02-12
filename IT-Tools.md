source: https://github.com/CorentinTh/it-tools

## installation

```sh
Namespace=it-tools

kubectl apply -n ${Namespace} -f kubernetes-it-tools.yaml
```

## usage

`kubectl get service -n ${Namespace} it-tools`

(read IP/port from load balancer)

- directly connect to external IP

- or, proxy forward: `kubectl port-forward -n ${Namespace} service/it-tools 8080:80`
  - open http://localhost:8080/
