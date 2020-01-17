# Kubernetes Dashboard Install & Setting
- - -
## Kubernetes Dashboard 이미지 업로드
```
docker load < dashboard.tar
docker load < metrics-scraper.tar
```
- - -

## 1) Dashboard 설치
```
kubectl apply -f recommended.yaml  
```

## 2) dashboard namespace 확인  
```
kubectl get pods --all-namespaces  
```
## 3) Cluster info 확인  
```
kubectl cluster-info
```
## 4) API Server 접근하여 Dashboard 설정
``` 
grep 'client-certificate-data' ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -d >> kubecfg.crt  
cat kubecfg.crt  
grep 'client-key-data' ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -d >> kubecfg.key  
cat kubecfg.key  
```
## 5) 생성한 키를 기반으로 P12 인증서 파일 생성  
```
openssl pkcs12 -export -clcerts -inkey kubecfg.key -in kubecfg.crt -out kubecfg.p12 -name "kubernetes-admin"  
ls -la kubecfg.p12  
```

## 클라이언트 브라우저에 인증서를 반영하기 위해서는 2개의 파일이 필요함  
kubecfg.p12, etc/kubernetes/pki/ca.crt  
두개의 파일을 로컬로 다운로드  


## CMD 관리자모드로 접속 
certutil.exe -addstore "Root" D:\cert\ca.crt (ca.crt 파일을 받은 절대경로 지정)    
certutil.exe -p [인증키 생성시 PW] -user -importPFX D:\cert\kubecfg.p12 (kubecfg.p12 파일을 받은 절대경로 지정)  
## certmgr.msc 명령어를 사용하여 인증서 확인  
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FblTeX8%2FbtqxeKd6dd6%2FLAfVazkbGKPmsK5anAyTp0%2Fimg.png)  


## Kubernetes 용 인증서는 개인용 인증서와 신뢰할 수 있는 루트 인증 기관 인증서이며 각각 다음과 같은 파일로 추가되어 있음
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FdSbi1X%2FbtqxbCgWHfk%2FD9CZiw3FALEwCU6QnHzOqk%2Fimg.png)

## [신뢰할 수 있는 루트 인증 기관 인증서]
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FcyRt1c%2FbtqxdqG6Q8O%2FsdiHYQkSclGd7iq9oHubHK%2Fimg.png)

## Dashboard 접근
https://[master_ip]:6443/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login  
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fnq8fp%2FbtqxdrF3dl1%2FoBKgUkyOoWAEib8rCxFEQK%2Fimg.png)  

확인을 누르면 아래와 같이 대시보드에 접근  
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FA5W9f%2FbtqxdrF3hN2%2Fh9vBgkZ4NphsX7WnQufJ5k%2Fimg.png)

## kubectl proxy 방식과 동일하게 Token 키를 생성하여 접근
```
# cat <<EOF | kubectl create -f -
  apiVersion: v1
  kind: ServiceAccount
  metadata:
    name: admin-user
    namespace: kube-system
EOF

# cat <<EOF | kubectl create -f -
apiVersion: rbac.authorization.k8s.io/v1 
kind: ClusterRoleBinding 
metadata: 
  name: admin-user 
roleRef: 
  apiGroup: rbac.authorization.k8s.io 
  kind: ClusterRole 
  name: cluster-admin 
subjects: 
- kind: ServiceAccount 
  name: admin-user 
  namespace: kube-system 
EOF

# kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}') 
```

## Token 값을 로그인창에 입력
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FDrRTx%2FbtqxdRkb7IV%2FuyEVh3MbjzQPlpqeHICM1K%2Fimg.png)









