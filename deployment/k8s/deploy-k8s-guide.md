# Phonebill 프론트엔드 서비스 Kubernetes 배포 가이드

## 시스템 정보
- 시스템명: phonebill
- 서비스명: phonebill-front
- ACR명: acrdigitalgarage03
- k8s명: aks-digitalgarage-03
- 네임스페이스: phonebill-dg0509
- 파드수: 1
- 리소스(CPU): 256m/1024m
- 리소스(메모리): 256Mi/1024Mi
- Gateway Host: http://phonebill-dg0509-api.20.249.191.180.nip.io

## 배포가이드 검증 결과

### ✅ 객체 이름 네이밍룰 준수 여부
- ✅ Ingress: phonebill-front
- ✅ ConfigMap: cm-phonebill-front
- ✅ Service: phonebill-front
- ✅ Deployment: phonebill-front

### ⚠️ Ingress Controller External IP 확인 필요
**중요**: 배포 전 반드시 실제 External IP 확인 및 ingress.yaml 수정 필요
```bash
kubectl get svc ingress-nginx-controller -n ingress-nginx
```
출력된 EXTERNAL-IP를 확인하여 `ingress.yaml`의 `{EXTERNAL_IP}` 부분을 실제 IP로 교체

### ✅ 포트 설정 확인
- ✅ Ingress backend.service.port.number: 8080
- ✅ Service port: 8080
- ✅ Service targetPort: 8080

### ✅ 이미지명 확인
- ✅ Image: acrdigitalgarage03.azurecr.io/phonebill/phonebill-front:latest

### ✅ ConfigMap 'cm-phonebill-front' 내용 확인
- ✅ Key: runtime-env.js
- ✅ Value: 각 백엔드 API 주소가 Gateway Host(http://phonebill-dg0509-api.20.249.191.180.nip.io)로 설정됨

## 사전 확인 방법

### 1. Azure 로그인 상태 확인
```bash
az account show
```

### 2. AKS Credential 확인
```bash
kubectl cluster-info
```

### 3. Namespace 존재 확인
```bash
kubectl get ns phonebill-dg0509
```

### 4. **🔴 필수: Ingress Controller External IP 확인 및 매니페스트 수정**
```bash
# External IP 확인
kubectl get svc ingress-nginx-controller -n ingress-nginx

# 확인된 External IP로 ingress.yaml 파일 수정
# 예: EXTERNAL_IP가 20.214.196.128인 경우
# phonebill.{EXTERNAL_IP}.nip.io → phonebill.20.214.196.128.nip.io
```

## 매니페스트 적용 가이드

### 1. 매니페스트 파일 적용
```bash
kubectl apply -f deployment/k8s
```

### 2. 개별 적용 (문제 발생시)
```bash
kubectl apply -f deployment/k8s/configmap.yaml
kubectl apply -f deployment/k8s/deployment.yaml
kubectl apply -f deployment/k8s/service.yaml
kubectl apply -f deployment/k8s/ingress.yaml
```

## 객체 생성 확인 가이드

### 1. ConfigMap 확인
```bash
kubectl get configmap cm-phonebill-front -n phonebill-dg0509
kubectl describe configmap cm-phonebill-front -n phonebill-dg0509
```

### 2. Deployment 확인
```bash
kubectl get deployment phonebill-front -n phonebill-dg0509
kubectl describe deployment phonebill-front -n phonebill-dg0509
```

### 3. Pod 상태 확인
```bash
kubectl get pods -n phonebill-dg0509 -l app=phonebill-front
kubectl describe pod <pod-name> -n phonebill-dg0509
```

### 4. Service 확인
```bash
kubectl get service phonebill-front -n phonebill-dg0509
kubectl describe service phonebill-front -n phonebill-dg0509
```

### 5. Ingress 확인
```bash
kubectl get ingress phonebill-front -n phonebill-dg0509
kubectl describe ingress phonebill-front -n phonebill-dg0509
```

### 6. 로그 확인
```bash
kubectl logs -f deployment/phonebill-front -n phonebill-dg0509
```

## 배포 후 확인사항

### 1. Pod 상태 확인
- Pod가 Running 상태인지 확인
- Ready 상태가 1/1인지 확인
- Restart 횟수가 과도하지 않은지 확인

### 2. 서비스 접속 확인
확인된 External IP로 브라우저에서 접속:
```
http://phonebill.<EXTERNAL_IP>.nip.io
```

### 3. Health Check 확인
```bash
kubectl exec -it <pod-name> -n phonebill-dg0509 -- curl http://localhost:8080/health
```

## 문제 해결 가이드

### 1. Pod 시작 실패시
```bash
kubectl describe pod <pod-name> -n phonebill-dg0509
kubectl logs <pod-name> -n phonebill-dg0509
```

### 2. Ingress 접속 불가시
- External IP가 올바르게 설정되었는지 확인
- DNS 전파 시간 고려 (몇 분 소요될 수 있음)
- Ingress Controller 상태 확인

### 3. ConfigMap 마운트 실패시
```bash
kubectl describe pod <pod-name> -n phonebill-dg0509
# Volume mount 상태 확인
```

## 주의사항

1. **External IP 확인 필수**: 배포 전 반드시 실제 External IP를 확인하여 ingress.yaml 수정
2. **이미지 존재 확인**: ACR에 이미지가 정상적으로 업로드되어 있는지 확인
3. **네임스페이스 권한**: 지정된 네임스페이스에 리소스 생성 권한이 있는지 확인
4. **ImagePullSecrets**: ACR 접근을 위한 Secret이 생성되어 있는지 확인

## 생성된 매니페스트 파일

- `deployment/k8s/configmap.yaml`: ConfigMap 설정
- `deployment/k8s/deployment.yaml`: Deployment 설정
- `deployment/k8s/service.yaml`: Service 설정
- `deployment/k8s/ingress.yaml`: Ingress 설정 (**External IP 수정 필요**)