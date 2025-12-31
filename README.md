# Harbor on Kubernetes

이 프로젝트는 Helm을 사용하여 Kubernetes 클러스터에 Harbor를 설치하고 구성하기 위한 것입니다. 지속적인 데이터 저장을 위해 호스트 경로(HostPath) 기반의 정적 PV(Persistent Volume)와 PVC(Persistent Volume Claim)를 사용합니다.

## 📋 사전 준비 사항 (Prerequisites)

1.  **Kubernetes Cluster**: 동작 중인 K8s 클러스터 (Docker Desktop, Minikube, 또는 베어메탈 등).
2.  **Helm**: Helm 3.x 이상 설치.
3.  **데이터 디렉토리**:
    *   이 구성은 Node의 `/k8s-data/harbor` 경로를 데이터 저장소로 사용합니다.
    *   K8s Node(또는 Docker Desktop VM) 내에 해당 디렉토리가 생성되어 있거나, 자동으로 생성될 수 있는 권한이 있어야 합니다.
    *   **주의**: Windows WSL/Docker Desktop 사용 시, 이 경로는 WSL VM 내부의 경로입니다.

## 🛠️ 구성 요소 설명

*   **`pv.yaml`**: 50Gi 용량의 Persistent Volume. `ReadWriteMany` 모드와 `local-storage` 클래스를 사용하며, 호스트의 `/k8s-data/harbor` 경로에 매핑됩니다.
*   **`pvc.yaml`**: 위 PV와 바인딩되는 Persistent Volume Claim. 모든 Harbor 컴포넌트(Registry, JobService, DB, Redis, Trivy)가 이 PVC를 공유합니다.
*   **`harbor-values.yaml`**: Harbor Helm Chart의 사용자 정의 설정 파일.
    *   **Service Type**: `NodePort`
    *   **Ports**: HTTP(`31030`), HTTPS(`31030`)
    *   **Persistence**: `harbor-pvc`를 기존 클레임(`existingClaim`)으로 사용하여 모든 데이터를 한곳에 저장합니다.

## 🚀 설치 방법 (Installation)

### 1. 네임스페이스 및 스토리지 구성

먼저 Harbor가 사용할 네임스페이스를 생성하고(선택 사항), PV와 PVC를 배포합니다.

```bash
# 네임스페이스 생성 (필요 시)
kubectl create namespace harbor

# PV 및 PVC 생성
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
```

**확인**: PV와 PVC가 `Bound` 상태인지 확인합니다.
```bash
kubectl get pvc -n harbor
kubectl get pv
```

### 2. Helm 저장소 추가

Harbor 공식 Helm 저장소를 추가하고 업데이트합니다.

```bash
helm repo add harbor https://helm.goharbor.io
helm repo update
```

### 3. Harbor 설치

`harbor-values.yaml` 설정을 적용하여 설치를 진행합니다.

```bash
helm install harbor harbor/harbor -n harbor -f harbor-values.yaml --version 1.16.0

helm upgrade harbor harbor/harbor -n harbor -f harbor-values.yaml
```
*(참고: 차트 버전은 상황에 맞게 최신 버전으로 조정 가능)*

## 🌐 접속 정보 (Access)

설치가 완료되면 잠시 후 Pod들이 모두 `Running` 상태가 됩니다.

*   **웹 포털 접속 주소**: `https://<NODE_IP>:31030`
    *   Docker Desktop/Local 환경일 경우: `https://localhost:31030` 또는 `https://127.0.0.1:31030`
    *   설정된 외부 IP: `https://10.175.232.21:31030` (환경에 따라 IP 변경 필요)
*   **초기 관리자 암호**:
    *   아이디: `admin`
    *   암호: `Harbor12345` (또는 values 파일의 `harborAdminPassword` 참조)

## 🗑️ 삭제 방법 (Uninstallation)

Harbor 및 관련 리소스를 삭제합니다.

```bash
# Helm 릴리스 삭제
helm uninstall harbor -n harbor

# PV/PVC 삭제 (데이터도 삭제하려면 호스트 경로의 파일도 정리 필요)
kubectl delete -f pvc.yaml -f pv.yaml
```

## ⚠️ 트러블슈팅 (Troubleshooting)

1.  **PVC가 바인딩되지 않음 (`Pending`)**:
    *   `storageClassName`이 PV와 PVC 간에 일치하는지 확인하세요 (`local-storage`).
    *   PV의 용량(`50Gi`)이 PVC 요청량보다 크거나 같은지 확인하세요.

2.  **Pod가 `Pending` 상태**:
    *   `kubectl describe pod <pod-name> -n harbor` 명령어로 이벤트를 확인하세요.
    *   주로 스토리지 마운트 실패나 리소스 부족이 원인일 수 있습니다.

3.  **접속 불가**:
    *   `kubectl get svc -n harbor`로 `harbor-portal` 서비스의 NodePort가 `30003`인지 확인하세요.
    *   방화벽 설정이나 네트워크 정책을 확인하세요.
