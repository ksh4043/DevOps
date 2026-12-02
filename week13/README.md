# 방명록 (DevOps)

이름과 메시지를 남기면 목록에 쌓이고 방문자 수를 세는 Flask 웹 앱을, 코드 변경부터 쿠버네티스 배포까지 자동으로 이어지도록 구성한 프로젝트입니다.

## 1. 아키텍처

```
코드 ──git push──▶ GitHub (저장소)
                     │ PR → main 병합
                     ▼
GitHub Actions ──검사 & 테스트 & 빌드──▶ ghcr.io/ksh4043/guestbook:커밋해시
                                              │ 이미지 pull
Argo CD ──main의 guestbook/k8s 감시·동기화──┐  │
                                            ▼  ▼
┌──────────────────── Kubernetes (minikube) ───────────────────────────┐
│ [Service: guestbook, NodePort 30080]                                  │
│      │ selector: app=guestbook                                        │
│ [Deployment: guestbook, replicas 2] ── Pod ── Pod ◀── ConfigMap, Secret│
│      │                                                                │
│ [Service: redis, ClusterIP] ── [Deployment: redis] ── Pod             │
└──────────────────────────────────────────────────────────────────────┘
      ▲
사용자 ──브라우저──┘
```

## 2. 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 앱 | Python 3.12, Flask |
| 저장소 | Redis 7 (`REDIS_HOST`가 없으면 메모리 모드) |
| 컨테이너 | Docker, Docker Compose |
| CI | GitHub Actions (ruff 린트, unittest, Buildx 멀티 아키텍처 빌드) |
| 레지스트리 | GitHub Container Registry (ghcr.io) |
| 배포 | Kubernetes (minikube), Argo CD |

## 3. 실행 방법

처음 받는 사람 기준입니다. Docker, minikube, kubectl, gh가 설치되어 있어야 합니다.

```bash
# 1. 클러스터 시작
minikube start --driver=docker

# 2. 저장소 받기
gh repo clone ksh4043/DevOps
cd DevOps/guestbook

# 3. Secret 만들기 (비밀번호가 들어 있어 저장소에는 예시 파일만 있음)
cp k8s/secret.yaml.example k8s/secret.yaml
nano k8s/secret.yaml          # REDIS_PASSWORD 값을 바꿈

# 4. 배포
kubectl apply -f k8s

# 5. 확인: guestbook Pod 2개, redis Pod 1개가 Running
kubectl get pods

# 6. 접속
minikube service guestbook
```

## 4. 배포 절차

```
코드 PR 및 병합
  ↓
GitHub Actions: 린트 → 테스트 → 이미지 빌드
  ↓
ghcr.io에 이미지 게시 (태그: 커밋 해시 7자리, latest)
  ↓
Git에서 이미지 태그 변경 (guestbook/k8s/deployment.yaml, PR)
  ↓
Argo CD가 main의 변경을 감지해 자동 동기화
  ↓
Kubernetes 롤링 업데이트
  ↓
모니터링 (Pod 상태, 로그, Argo CD 화면)
```

실제 명령 예시입니다.

```bash
# 1) 코드 변경 → PR → 병합
git switch -c feature/변경내용
git commit -am "변경 내용" && git push -u origin HEAD
gh pr create --fill
gh pr checks --watch          # Actions 검사 통과 확인
gh pr merge --squash --delete-branch

# 2) main의 새 커밋 해시 = 새 이미지 태그
git switch main && git pull --ff-only
gh run list --limit 1         # 빌드 성공 확인
git rev-parse --short HEAD

# 3) 배포 파일의 이미지 태그 변경 → PR → 병합
git switch -c ops/image-<해시>
nano guestbook/k8s/deployment.yaml     # image: ghcr.io/ksh4043/guestbook:<해시>
git commit -am "배포: <해시>" && git push -u origin HEAD && gh pr create --fill
gh pr merge --squash --delete-branch

# 4) Argo CD 동기화 후 확인
kubectl get pods -w
kubectl logs -l app=guestbook --tail=20
```

Argo CD 설정은 저장소 루트의 `argocd-application.yaml`에 있습니다.

- 감시 대상: `main` 브랜치의 `guestbook/k8s`
- `prune: true`: Git에서 지운 리소스는 클러스터에서도 삭제
- `selfHeal: true`: 클러스터를 손으로 바꾸면 Git 상태로 되돌림

```bash
kubectl apply -f argocd-application.yaml
kubectl port-forward svc/argocd-server -n argocd 8443:443   # https://localhost:8443
```

## 5. 설정

### ConfigMap (`guestbook-config`, `k8s/configmap.yaml`)

| 키 | 값 | 설명 |
|---|---|---|
| `APP_TITLE` | 방명록 (k8s) | 화면 제목 |
| `THEME_COLOR` | #16a34a | 테마 색상 |
| `REDIS_HOST` | redis | Redis Service 이름 (있으면 Redis 모드) |
| `REDIS_PORT` | 6379 | |

### Secret (`guestbook-secret`, `k8s/secret.yaml`)

| 키 | 설명 |
|---|---|
| `REDIS_PASSWORD` | Redis 비밀번호. 웹 Pod와 Redis Pod가 같은 값을 씀 |

- `k8s/secret.yaml`은 `.gitignore`에 들어 있어 저장소에 올라가지 않습니다. `secret.yaml.example`을 복사해서 만듭니다.
- 그래서 Argo CD는 Secret을 관리하지 않습니다. 클러스터에 직접 `kubectl apply`로 넣어야 합니다.
- 웹 Pod는 `envFrom`으로 ConfigMap과 Secret을 환경변수로 받습니다.

## 6. 트러블슈팅 기록

### 쿠버네티스가 이미지를 받아오지 못함 (9주차)

**증상**
배포를 만들었는데 Pod가 `ErrImagePull`과 `ImagePullBackOff` 사이를 오가며 뜨지 않았습니다.

```
NAME                         READY   STATUS             RESTARTS   AGE
guestbook-59d66dc85d-zs4f6   0/1     ErrImagePull       0          8s
guestbook-59d66dc85d-zs4f6   0/1     ImagePullBackOff   0          14s
```

**확인**
`kubectl describe pod`의 Events에서 403 응답을 확인했습니다.

```
Failed to pull image "ghcr.io/sikgong/guestbook:v1": ... failed to fetch anonymous token:
unexpected status from GET request to https://ghcr.io/token?scope=repository%3Asikgong%2Fguestbook%3Apull&service=ghcr.io: 403 Forbidden
```

처음에는 private 패키지라서 권한이 없는 것으로 판단했습니다. 그런데 GitHub Packages 목록을 열어 보니 이미지가 아예 없었습니다.

**원인**
- 이미지를 ghcr.io에 push한 적이 없었습니다. ghcr.io는 없는 이미지를 익명으로 요청해도 403을 돌려줍니다.
- 이미지 주소의 계정 부분도 GitHub 아이디(`ksh4043`)가 아니었습니다.

**조치**
1. 로컬 이미지(`guestbook-web:latest`)에 올바른 주소로 태그를 붙였습니다.
2. `write:packages` 권한이 있는 토큰으로 로그인한 뒤 push했습니다.
3. Packages에 이미지가 생긴 것을 확인했습니다.
4. 배포의 이미지 주소를 교체했습니다.

```bash
docker tag guestbook-web:latest ghcr.io/ksh4043/guestbook:v1
docker push ghcr.io/ksh4043/guestbook:v1
kubectl set image deployment/guestbook guestbook=ghcr.io/ksh4043/guestbook:v1
```

**결과**
새 Pod가 `1/1 Running`이 되었고, 실패하던 이전 Pod는 정리되었습니다.

```
guestbook-79978bbf4d-vzqwk   0/1     ContainerCreating   0   7s
guestbook-79978bbf4d-vzqwk   1/1     Running             0   12s
```

403이 항상 권한 문제라는 뜻은 아닙니다. 이미지 관련 에러가 나면 레지스트리에 이미지가 실제로 있는지부터 확인합니다.
