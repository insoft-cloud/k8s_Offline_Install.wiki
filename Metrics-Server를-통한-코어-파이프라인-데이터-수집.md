metrics-server 다운
```
cd metrics-server
```

```
kubectl apply -f deploy/kubernetes/
```

```
kubectl top node

NAME          CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
masternode1   290m         7%     1713Mi          22%       
masternode2   268m         6%     802Mi           10%       
masternode3   293m         7%     889Mi           11%       
workernode1   111m         2%     503Mi           6%        
workernode2   60m          1%     514Mi           6%        
workernode3   104m         2%     480Mi           6%
```

```
error: metrics not available yet 
발생시 수정사항 

cd deploy/kubernetes/
vi metrics-server-deployment.yaml
or
kubectl edit deploy -n kube-system metrics-server

args:
- --kubelet-insecure-tls
- --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
- --metric-resolution=30s

spec.template아래에 동일한 레벨의 containers 에 내용을 추가
hostNetwork: true

[...]
spec:
  [...]
  template:
    metadata:
      creationTimestamp: null
      labels:
        k8s-app: metrics-server
      name: metrics-server
    spec:
      containers:
      - args:
        **- --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname**
        **- --kubelet-insecure-tls**
        **- --metric-resolution=30s**
        image: k8s.gcr.io/metrics-server-amd64:v0.3.3
        imagePullPolicy: Always
        name: metrics-server
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /tmp
          name: tmp-dir
      dnsPolicy: ClusterFirst
      **hostNetwork: true**
[...]
```

```
Error from server (ServiceUnavailable): the server is currently unable to handle the request (get nodes.metrics.k8s.io)
# cd kubernetes-sysdig-metrics-apiserver
# cp kube-apiserver.yaml kube-apiserver.yaml.bak
# rm kube-apiserver.yaml
# kubectl restart kubelet
**테스트 후 확인 필요 **
```