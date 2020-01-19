### Namespaces 및 Role, Configmap 생성 (On Master01)
>모니터링 네임스페이스 구성 모니터링을 위한 파드들은 moniroing namespaces로 설정 하기로 한다.
```
# cat monitoring_namespaces.yaml

{
  "kind": "Namespace",
  "apiVersion": "v1",
  "metadata": {
    "name": "monitoring",
    "labels": {
      "name": "monitoring"
    }
  }
}

# kubectl apply -f monitoring_namespaces.yaml
```
### 모니터링을 위한 클러스터 롤 생성 및 바인딩
```
# cat monitoring_cluster_roles.yaml

apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRole
metadata:
  name: prometheus
rules:
- apiGroups: [""]
  resources:
  - nodes
  - nodes/proxy
  - services
  - endpoints
  - pods
  verbs: ["get", "list", "watch"]
- apiGroups:
  - extensions
  resources:
  - ingresses
  verbs: ["get", "list", "watch"]
- nonResourceURLs: ["/metrics"]
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: prometheus
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: prometheus
subjects:
- kind: ServiceAccount
  name: default
  namespace: monitoring

# kubectl apply -f monitoring_cluster_roles.yaml
```

### Configmap 작성 및 생성
```
# cat prometheus_config_map.yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-server-conf
  labels:
    name: prometheus-server-conf
  namespace: monitoring
data:
  prometheus.yml: |-
    global:
      scrape_interval: 5s
      evaluation_interval: 5s

    scrape_configs:
      - job_name: 'kubernetes-apiservers'
        kubernetes_sd_configs:
        - role: endpoints
        scheme: https
        tls_config:
          ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
        relabel_configs:
        - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_service_name, __meta_kubernetes_endpoint_port_name]
          action: keep
          regex: default;kubernetes;https

      - job_name: 'kubernetes-nodes'
        scheme: https
        tls_config:
          ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
        kubernetes_sd_configs:
        - role: node
        relabel_configs:
        - action: labelmap
          regex: __meta_kubernetes_node_label_(.+)
        - target_label: __address__
          replacement: kubernetes.default.svc:443
        - source_labels: [__meta_kubernetes_node_name]
          regex: (.+)
          target_label: __metrics_path__
          replacement: /api/v1/nodes/${1}/proxy/metrics

      - job_name: 'kubernetes-pods'
        kubernetes_sd_configs:
        - role: pod
        relabel_configs:
        - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
          action: keep
          regex: true
        - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
          action: replace
          target_label: __metrics_path__
          regex: (.+)
        - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
          action: replace
          regex: ([^:]+)(?::\d+)?;(\d+)
          replacement: $1:$2
          target_label: __address__
        - action: labelmap
          regex: __meta_kubernetes_pod_label_(.+)
        - source_labels: [__meta_kubernetes_namespace]
          action: replace
          target_label: kubernetes_namespace
        - source_labels: [__meta_kubernetes_pod_name]
          action: replace
          target_label: kubernetes_pod_name

      - job_name: 'kubernetes-cadvisor'
        scheme: https
        tls_config:
          ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
        kubernetes_sd_configs:
        - role: node
        relabel_configs:
        - action: labelmap
          regex: __meta_kubernetes_node_label_(.+)
        - target_label: __address__
          replacement: kubernetes.default.svc:443
        - source_labels: [__meta_kubernetes_node_name]
          regex: (.+)
          target_label: __metrics_path__
          replacement: /api/v1/nodes/${1}/proxy/metrics/cadvisor

      - job_name: 'kubernetes-service-endpoints'
        kubernetes_sd_configs:
        - role: endpoints
        relabel_configs:
        - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scrape]
          action: keep
          regex: true
        - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scheme]
          action: replace
          target_label: __scheme__
          regex: (https?)
        - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_path]
          action: replace
          target_label: __metrics_path__
          regex: (.+)
        - source_labels: [__address__, __meta_kubernetes_service_annotation_prometheus_io_port]
          action: replace
          target_label: __address__
          regex: ([^:]+)(?::\d+)?;(\d+)
          replacement: $1:$2
        - action: labelmap
          regex: __meta_kubernetes_service_label_(.+)
        - source_labels: [__meta_kubernetes_namespace]
          action: replace
          target_label: kubernetes_namespace
        - source_labels: [__meta_kubernetes_service_name]
          action: replace
          target_label: kubernetes_name

# kubectl apply -f prometheus_config_map.yaml
```
>kubernetes-apiservers: Kubernetes API에 대한 메트릭을 가져옵니다.  
kubernetes-nodes: Kubernetes 노드에서 메트릭을 가져옵니다.  
kubernetes-pods: 메타 데이터에 prometheus.io/scrape 및 prometheus.io/port 주석이 정의 된 포드에서 메트릭을 가져옵니다.  
kubernetes-cadvisor: Kubernetes 클러스터에서보고 된 cAdvisor 지표를 가져옵니다.  
kubernetes-service-endpoints: 메타 데이터에 정의 된 prometheus.io/scrape및 prometheus.io/port주석 이있는 서비스에서 메트릭을 가져 옵니다  

### Deployment Prometheus (On Master01)
>Prometheus 용 Service 작성
```
# cat service_prometheus.yaml

apiVersion: v1
kind: Service
metadata:
  name: prometheus-service
  namespace: monitoring
  annotations:
      prometheus.io/scrape: 'true'
      prometheus.io/port:   '9090'

spec:
  selector:
    app: prometheus-server
  type: NodePort
  ports:
    - port: 8080
      targetPort: 9090
      nodePort: 30001

# kubectl apply -f service_prometheus.yaml
```

### Prometheus 용 deployment yaml 파일 작성
```
# cat deployment_Prometheus.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus-deployment
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus-server
  template:
    metadata:
      labels:
        app: prometheus-server
    spec:
      containers:
        - name: prometheus
          image: prom/prometheus:v2.2.1
          args:
            - "--config.file=/etc/prometheus/prometheus.yml"
            - "--storage.tsdb.path=/prometheus/"
          ports:
            - containerPort: 9090
          volumeMounts:
            - name: prometheus-config-volume
              mountPath: /etc/prometheus/
            - name: prometheus-storage-volume
              mountPath: /prometheus/
      volumes:
        - name: prometheus-config-volume
          configMap:
            defaultMode: 420
            name: prometheus-server-conf

        - name: prometheus-storage-volume
          emptyDir: {}

# kubectl apply -f deployment_Prometheus.yaml
```
### yaml 파일 내용 설명
>#설명
prometheus-config-volumeConfigMap을 사용하여 관리 할 예정 prometheus.yml이며, 이는 볼륨 섹션에 반영됩니다.  
이것이 prometheus-server-confPrometheus 배포와 함께 ConfigMap 을 사용하는 방법 입니다. 의 경우 prometheus-storage-volume, Prometheus 데이터를 저장하기 위해 emptyDir을 작성하고 있습니다.  
이 볼륨은 일시적이며 포드로 생성 및 소멸됩니다. 즉, 어떤 이유로 든 포드를 삭제하면 해당 포드의 데이터 prometheus-storage-volume가 삭제됩니다. 이 데이터를 지속적으로 유지하려면 영구 볼륨을 대신 사용해야합니다  

### Prometheus 를 위한 kube-state-metrics 설치
>yaml 파일 확인
```
cluster-role-binding.yaml  
cluster-role.yaml  
deployment.yaml  
service-account.yaml  
service.yaml  

# kubectl apply -f kube-state-metrics-configs/
```
###  확인 
```
# kubectl get deployments kube-state-metrics -n kube-system
```

###  프로메테우스 수정
```
# kubectl edit configmap prometheus-server-conf -n monitoringtarget_label: kubernetes_namespace

        - source_labels: [__meta_kubernetes_service_name]
          action: replace
          target_label: kubernetes_name
      - job_name: 'kube-state-metrics'
        static_configs:
         - targets: ['kube-state-metrics.kube-system.svc.cluster.local:8080']
kind: ConfigMap
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |

* join name 구문 추가
* 수정후 prometheus pod 재시작
```
# Kubernetes Monitoring Grafana 설치
### Namespaces 및 Role, Configmap 생성 
>모니터링 네임스페이스 구성 모니터링을 위한 파드들은 moniroing namespaces로 설정
```
~]# cat service_grafana.yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    kubernetes.io/name: grafana-app
  name: grafana-app
  namespace: monitoring
spec:
  ports:
  - port: 3000
    targetPort: 3000
    nodePort: 30002
  selector:
    k8s-app: grafana
  type: NodePort

# kubectl apply -f service_grafana.yaml
```
### grafana deployment
```
# cat deployment_grafana.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana-app
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      k8s-app: grafana
  template:
    metadata:
      labels:
        k8s-app: grafana
    spec:
      containers:
      - name: grafana
        image: grafana/grafana:5.2.3
        ports:
        - containerPort: 3000
          protocol: TCP
        env:
        - name: GF_SERVER_HTTP_PORT
          value: "3000"
        - name: GF_AUTH_BASIC_ENABLED
          value: "false"
        - name: GF_AUTH_ANONYMOUS_ENABLED
          value: "true"
        - name: GF_AUTH_ANONYMOUS_ORG_ROLE
          value: Admin
        - name: GF_SERVER_ROOT_URL
          value: /

# kubectl apply -f deployment_grafana.yaml
```







