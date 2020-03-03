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

args:
          - --kubelet-insecure-tls
          - --kubelet-preferred-address-types=InternalIP

클러스터 내에서 사용하는 인증서가 신뢰되지 않은 경우와 호스트 이름을 찾지 못하는 경우를 방지하기위해 위와 같은 설정
```

```
Error from server (ServiceUnavailable): the server is currently unable to handle the request (get nodes.metrics.k8s.io)
# cd kubernetes-sysdig-metrics-apiserver
# cp kube-apiserver.yaml kube-apiserver.yaml.bak
# rm kube-apiserver.yaml
# kubectl restart kubelet

```