https://www.weave.works/docs/net/latest/kubernetes/kube-addon/#configuration-options

참조로 apply 할때 옵션을 줄 수 있습니다. 그중
ipalloc_range 가 잇으며 이것이 pod cird 를 옵션으로 줄수 있습니다. 안주면 디폴트로 10.32.0.0/12 로셋팅

적용 방법1
아래 10.200.200.0/24 옵션과 함께 바로 셋팅
kubectl apply -f https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')&ipalloc_range="10.200.200.0/24"

적용 방법2
curl -fsSLo weave-daemonset.yaml "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
다운 받은 weave-daemonset.yaml을 수정
env에 range 를 추가 합니다.
spec:
          containers:
            - name: weave
              command:
                - /home/weave/launch.sh
              env:
                - name: HOSTNAME
                  valueFrom:
                    fieldRef:
                      apiVersion: v1
                      fieldPath: spec.nodeName
                - name: IPALLOC_RANGE
                  value: 10.0.0.0/16

적용
kubectl apply -f  weave-daemonset.yaml


확인
기존 떠있던 pod 상태
[devops@kubemaster01 ~]$ kubectl describe pod my-nginx-75897978cd-lwzp7
Name:         my-nginx-75897978cd-lwzp7
Namespace:    default
Priority:     0
Node:         kubeworker01/172.30.30.21
Start Time:   Wed, 15 Jan 2020 15:18:27 +0900
Labels:       pod-template-hash=75897978cd
              run=my-nginx
Annotations:  <none>
Status:       Running
IP:           10.40.0.4
IPs:
  IP:           10.40.0.4

pod킬
kubectl delete pod my-nginx-75897978cd-lwzp7

새로 자동으로 생성된 pod 정보 ip 변경됨
[devops@kubemaster01 ~]$ kubectl describe pod my-nginx-75897978cd-kxl48
Name:         my-nginx-75897978cd-kxl48
Namespace:    default
Priority:     0
Node:         kubeworker03/172.30.30.23
Start Time:   Wed, 22 Jan 2020 17:00:52 +0900
Labels:       pod-template-hash=75897978cd
              run=my-nginx
Annotations:  <none>
Status:       Running
IP:           10.200.200.129
IPs:
  IP:           10.200.200.129
Controlled By:  ReplicaSet/my-nginx-758979

-- 수행 추가 내용
그리고 참고하자면 위에서 apply 하며 받아오는 파일을 까보니 아래와 같은 실행문구가 있어
          containers:
            - name: weave
              command:
                - /home/weave/launch.sh

따라 들어가 확인해보니 이런 인자값을가지고 launch.sh 가 수행하는것을 확인하였습니다.
/home/weave # ls -al
total 63316
drwxr-xr-x    1 root     root            30 Jan 22 08:00 .
drwxr-xr-x    1 root     root            19 Nov  5 17:45 ..
-rwxr-xr-x    1 root     root      24567808 Nov  5 17:45 kube-utils
-rwxrwxr-x    1 root     root          5519 Nov  5 17:38 launch.sh
-rw-r--r--    1 root     root             0 Jan 22 08:00 restart.sentinel
-rwxrwxr-x    1 root     root         52227 Nov  5 17:45 weave
-rwxr-xr-x    1 root     root      40203592 Nov  5 17:45 weaver
/home/weave # cat launch.sh | grep ipalloc
     --ipalloc-range=$IPALLOC_RANGE $NICKNAME_ARG \
     --ipalloc-init $IPALLOC_INIT \
/home/weave #