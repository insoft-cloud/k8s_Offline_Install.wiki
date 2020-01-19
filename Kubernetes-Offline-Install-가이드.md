# HAProxy 서버 설치 (LB 서버에만 설치)
### HAProxy 관련 RPM 파일 설치
```
HAProxy RPM 파일 설치
```

### Disable SELINUX
```
# sed -i &#39;s/^SELINUX=enforcing$/SELINUX=disabled/&#39; /etc/selinux/config
# setenforce 0
```
### HAProxy.cnf 수정
```
# cat /etc/haproxy/haproxy.cfg

#---------------------------------------------------------------------
# Example configuration for a possible web application.  See the
# full configuration options online.
#
#   http://haproxy.1wt.eu/download/1.4/doc/configuration.txt
#
#---------------------------------------------------------------------

#---------------------------------------------------------------------
# Global settings
#---------------------------------------------------------------------
global
    # to have these messages end up in /var/log/haproxy.log you will
    # need to:
    #
    # 1) configure syslog to accept network log events.  This is done
    #    by adding the '-r' option to the SYSLOGD_OPTIONS in
    #    /etc/sysconfig/syslog
    #
    # 2) configure local2 events to go to the /var/log/haproxy.log
    #   file. A line like the following can be added to
    #   /etc/sysconfig/syslog
    #
    #    local2.*                       /var/log/haproxy.log
    #
    log         127.0.0.1 local2

    chroot      /var/lib/haproxy
    pidfile     /var/run/haproxy.pid
    maxconn     4000
    user        haproxy
    group       haproxy
    daemon

    # turn on stats unix socket
    stats socket /var/lib/haproxy/stats

#---------------------------------------------------------------------
# common defaults that all the 'listen' and 'backend' sections will
# use if not designated in their block
#---------------------------------------------------------------------
defaults
    mode tcp
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
#---------------------------------------------------------------------
# main frontend which proxys to the backends
#---------------------------------------------------------------------
frontend k8s-api-front
#    bind 192.168.255.37:6443
    bind *:6443
    #option tcplog
    default_backend k8s-api-back

#---------------------------------------------------------------------
# static backend for serving up images, stylesheets and such
#---------------------------------------------------------------------

#---------------------------------------------------------------------
# round robin balancing between the various backends
#---------------------------------------------------------------------
backend k8s-api-back
    #mode tcp
    option tcplog
    option tcp-check
    balance roundrobin
    default-server inter 10s downinter 5s rise 2 fall 2 slowstart 60s maxconn 250 maxqueue 256 weight 100
    server kubemaster01 192.168.0.11:6443 check
    server kubemaster02 192.168.0.12:6443 check
    server kubemaster03 192.168.0.13:6443 check
# 마스터 Node 아이피 넣기 
```
### HAProxy Restart
```
# systemctl enable haproxy
# systemctl restart haproxy
```

### HAProxy 서비스 확인
```
# netstat -anp|grep 6443
tcp        0      0 0.0.0.0:6443            0.0.0.0:*               LISTEN      4350/haproxy
```

# Docker install (모든 Node에 Docker 설치)

### 방화벽 해제
```
# systemctl stop firewalld  
# systemctl disable firewalld  
```

### docker file drevers 설치
```
# yum install -y --cacheonly --disablerepo=* /root/docker/dm/*.rpm  
# yum install -y --cacheonly --disablerepo=* /root/docker/lvm2/*.rpm  
```

### container-selinux 설치
```
# yum install -y --cacheonly --disablerepo=* /root/docker/se/*.rpm  
```
### Docker-ce 설치
```
# yum install -y --cacheonly --disablerepo=* /root/docker/docker-ce/*.rpm  
```

### enable, start docker service
```
# systemctl enable docker  
# systemctl start docker  
```

### docker status & docker version 확인
```
# systemctl status docker   
# docker version 
```  

>**2019-12-31 docker version 19.03.5 버전**

# Kubernetes Docker-Distribution Local Repository Create Secret
### Docker-distribution 설치 및 보안 레지스트리 구성 (LB 서버)
```
# mkdir docker-distribution
# yum install -y --skip-broken --cacheonly --disablerepo=* /root/docker-distribution/*.rpm
```
### Docker-distribution 보안 레지스트리 구성 SSL/TLS 인증서 작성
```
# openssl req -newkey rsa:2048 -nodes -sha256 -x509 -days 365 -keyout /etc/pki/tls/private/registry.key -out /etc/pki/tls/registry.crt
Country Name (2 letter code) [XX]:
State or Province Name (full name) []:
Locality Name (eg, city) [Default City]:
Organization Name (eg, company) [Default Company Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (eg, your name or your server's hostname) []:LB HOST NAME[여긴 반드시 입력해야되며 IP로 하면 안된다]
Email Address []: Email Address []:

```
### Http-tools 설치
```
# httpd-tools RPM 설치
```

### 접근 계정 생성
```
# htpasswd -c -B /etc/docker-distribution/dockerpasswd admin

아이디는 admin 으로 설정함
```
### Docker Registry 구성 파일 편집
```
# vi /etc/docker-distribution/registry/config.yml
version: 0.1
log:
  fields:
    service: registry
storage:
    cache:
        layerinfo: inmemory
    filesystem:
        rootdirectory: /var/lib/registry
http:
    addr: kubelb:5000 [distribution 설치한 Hostname:5000]
    tls:
        certificate: /etc/pki/tls/registry.crt
        key: /etc/pki/tls/private/registry.key
auth:
    htpasswd:
        realm: example.com
        path: /etc/docker-distribution/dockerpasswd
```

### 서비스 활성화 및 기동
```
# systemctl enable docker-distribution
# systemctl start docker-distribution
```
### Docker 호스트에 Secured Docker Regitry 등록 (모든 Node)
>위에서 인증서 생성시 common name을 도메인으로 한경우 아래 와같이 hosts에 적용
```
# cat >> /etc/hosts << EOF
192.168.0.10 kubelb
EOF
```

### Docker 호스트에 TLS/SSL 인증서 설치 (모든 Node)
>디렉토리 생성후 인증서 복사 인증서가 없으면 이미지 풀링이 안된다.
```
# mkdir -p /etc/docker/certs.d/[distribution 설치한 hostname]:5000
# scp root@192.168.0.10:/etc/pki/tls/registry.crt /etc/docker/certs.d/[distribution 설치한 hostname]\:5000/
```

### 테스트 이미지 가져와서 테그 붙이기 (아무 호스트 테스트)
>여기서는 alpine 이미지 사용
```
# docker tag alpine [distribution 설치한 hostname:5000]/alpine
```

### distribution 로그인 및 푸시
```
# docker login [distribution 설치한 hostname:5000]
```
>만약 아래와 같은 에러가 나오면 인증서 관련 문제 이니 인증서 복사가 잘되었나 확인
Error response from daemon: Get https://kubelb:5000/v2/: x509: certificate signed by unknown authority
```
# docker push [distribution 설치한 hostname:5000]/alpine
```

# kubernetes 설치
```
# yum install -y --skip-broken --cacheonly --disablerepo=* /root/kube/*.rpm
```

### images list 확인 (여기서는 1.16.4 버전을 사용)
```
# kubeadm config images list

k8s.gcr.io/kube-apiserver:v1.16.4
k8s.gcr.io/kube-controller-manager:v1.16.4
k8s.gcr.io/kube-scheduler:v1.16.4
k8s.gcr.io/kube-proxy:v1.16.4
k8s.gcr.io/pause:3.1
k8s.gcr.io/etcd:3.3.15-0
k8s.gcr.io/coredns:1.6.2

```

### Load Kubernetes Images
```
# docker load < kube-apiserver_v1.16.4.tar
```

### Install Kubernetes networking files
```
# docker load < flannel_v0.11.0-amd64.tar
```
### Install Kubernetes networking files 
```
# docker load < scope.tar
# docker load < weave-kube.tar
# docker load < weave-npc.tar
```

### Deploying Kubernetes cluster
```
# swapoff -a
# sudo -i bash
# echo "kernel.sem = 250 32000 32 4096" >> /etc/sysctl.conf
# echo "vm.max_map_count = 5242880" >> /etc/sysctl.conf

# echo "source <(kubectl completion bash)" >> ~/.bashrc
```

## 마스터 노드에서 kubernetes 설치 진행
```
# kubectl version

# vi ./kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta1
kind: ClusterConfiguration
kubernetesVersion: 1.16.2
controlPlaneEndpoint: "192.168.0.10:6443"
networking:
podSubnet: 10.244.0.0/16

# kubeadm init --config=./kubeadm-config.yaml --upload-certs
```

### 마스터 HA 구성을위해 control-plane join key 를 나머지 2번, 3번 노드에서 진행
>You can now join any number of the control-plane node running the following command on each as root:

  kubeadm join 192.168.0.10:6443 --token rfthql.q908317x2pfz9jn3 \
    --discovery-token-ca-cert-hash sha256:0958f00d84b5bed5ca88e71e99dea5a845eba2e88851d5c8000c59c8241b6776 \
    --control-plane --certificate-key 5a2ce911805091e624e1df3caca9f752de4824ae6293fa9e9597f8917a3273be
### 마스터 HA 구성 후 worker node 조인키를 각 워커 노드에서 진행 
> Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.0.10:6443 --token rfthql.q908317x2pfz9jn3 \
    --discovery-token-ca-cert-hash sha256:0958f00d84b5bed5ca88e71e99dea5a845eba2e88851d5c8000c59c8241b6776 
### 초기화 완료 후 kubectl 명령어 사용을 위해 각 마스터 노드에서 진행
```
# mkdir -p $HOME/.kube
# sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
# sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### kubelet.service를 시작하고 활성화
```
# systemctl enable kubelet.service
# systemctl start kubelet.service
```

### pod network install (flannel CNI 설치시)
```
# kubectl apply -f kube-flannel.yml
```

### pod network install (weave CNI 설치시)
```
# kubectl apply -f net.yaml
# kubectl apply -f scope.yaml
```
### weave scope 설치시 Node Port 사용하여 대시보드 띄우는 방법
```
# pod=$(kubectl get pod -n weave --selector=name=weave-scope-app -o jsonpath={.items..metadata.name})
# kubectl expose pod $pod -n weave --external-ip="172.17.0.71" --port=4040 --target-port=4040 --type=NodePort
# kubectl get services --all-namespaces
```

### 노드 확인
```
# kubectl get nodes
```
# kubernetes 설치시 에러 및 실패가 난다면 다시 초기화 하고 설치하는 방법
```
$ kubeadm reset
$ systemctl stop kubelet
$ systemctl stop docker
$ rm -rf /var/lib/cni/
$ rm -rf /var/lib/kubelet/*
$ rm -rf /etc/cni/
$ /sbin/ifconfig cni0 down
$ /sbin/ifconfig flannel.1 down
$ /sbin/ifconfig docker0 down
$ /sbin/ip link delete cni0
$ /sbin/ip link delete flannel.1
$ systemctl start docker
$ systemctl start kubelet
```
>CNI 같은경우에는 예시에는 flannel 이지만 다른 CNI를 사용 한다면 찾아서 지워야한다.
>참고)  
--pod-network-cidr : Pod Container의 네트워크 사용 대역  
--service-cidr : 서버 클러스터 네트워크 입력안하면 10.96.0.0/16 으로 잡히며 dns는 10.96.0.10 으로 기본 셋팅 위같이 셋팅시  10.128.0.10 이 자동으로 dns로 잡힌다. 바꾸려면 10-kubeadm.conf 파일을 통해 바꿔야 하는듯 하다.  
--service-dns-domain : 도메인 이름 입력 안하면 cluster.local 로 잡힌다.  
--apiserver-advertise-address : 마스터 서버IP  

# Kubernetes Docker-Distribution Local Repository Create Secret
### Docker Reposity 간 Secret 생성 방법1 도커 로그인 정보 이용 (On KubeMaster01)
>해당 방법은 기존 Docker를 로그인한 정보를 바탕으로 Secret 을 만드는 것이다.  
Kubernetes Secret 생성 .docker 폴더가 없다면 docker login 을 한번도 하지 안았기 때문 이다 수동으로 docker login 하여 로그인을 하면 생성됨  
```
Ex) kubectl create secret generic regcred --from-file=.dockerconfigjson=/root/.docker/config.json --type=kubernetes.io/dockerconfigjson
secret/regcred created

* /root/.docker/config.json config.json파일 경로 확인
```
### config.json 파일에는 아래와 같은 정보가 들어 있다
```
{
        "auths": {
                "kubelb:5000": {
                        "auth": "YWRtaW46YWRtaW4="
                }
        },
        "HttpHeaders": {
                "User-Agent": "Docker-Client/19.03.4 (linux)"
        }
}

```
### Docker Reposity 간 Secret 생성 방법2 명령어 생성 (On KubeMaster01)
>#해당 방법은 명령어를 이용하여 직접 Secret을 만드는 것이다.  
#명령어 참고 kubectl create secret docker-registry regcred --docker-server=<your-registry-server> --docker-username=<your-name> --docker-password=<your-pword> --docker-email=<your-email>  
#생성 email은 안넣어도 된다.
```
# kubectl create secret docker-registry regcred-cli --docker-server=https://kubelb:5000 --docker-username=admin --docker-password=admin

# kubectl get secret
```
### 생성된 Secret 정보 확인(On KubeMaster01)
>생성된 정보를 디코딩하여 보여준다.
```
# kubectl get secret regcred-cli --output="jsonpath={.data.\.dockerconfigjson}" | base64 --decode
```
### 실제 Docker Local Repository 에서 Pulling 하여 PoD 생성 테스트 (On KubeMaster01)
```
# vi testapachepod.yaml

apiVersion: v1
kind: Pod
metadata:
  name: test-apache
spec:
  containers:
  - name: test-apache
    image: kubelb:5000/apacheload:0.1
  imagePullSecrets:
- name: regcred-cli
```

### 생성
```
# kubectl apply -f testapachepod.yaml
```

### 확인
```
# kubectl get pod 
```


