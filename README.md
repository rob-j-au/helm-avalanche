### Avalanche Helm Chart

## Installation

```
helm install --namespace blockchain avalanche ./helm-avalanche
```

### Chart Configuraiton

Args

```
args:
   - --db-dir=/data
   - --network-id=mainnet
   - --http-host=0.0.0.0
   - --http-port=9650
   - --http-allowed-hosts=*
   - --http-allowed-origins=*
   - --staking-port=9651
   - --api-metrics-enabled=true
   - --log-level=info
```

Ports

```
  ports:
    - name: api
      port: 9650
      targetPort: 9650
      protocol: TCP
    - name: p2p
      port: 9651
      targetPort: 9651
      protocol: TCP
```

Volumes

```
# PVC for avalanche data persistence

persistence:
  enabled: true
  size: 2000Gi
  storageClass: # use default
  accessModes:
    - ReadWriteOnce
  mountPath: /data
  name: avalanche-data

# Additional volumeMounts on the output Deployment definition

volumeMounts:
  - name: avalanche-data
    mountPath: /data   
```