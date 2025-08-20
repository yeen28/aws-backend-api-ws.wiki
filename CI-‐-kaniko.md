# Kaniko란?
- Docker Daemon 없이 Container Image를 build할 수 있는 도구
    - 사용자 공간(container) 내에서 이미지 빌드를 수행
    - Docker 소켓 노출 없이 안전하게 사용 가능
- K8S & CI/CD 환경에 최적화
    - GitLab CI, GitHub Actions, Tekton, Argo Workflows 등과 쉽게 통합되며, GitHub Repository나 S3/GCS 같은 컨텍스트 소스도 활용 가능
- 레이어 캐싱 지원
    - `--cache` 옵션과 함께 원격 repository를 지정하면 build 단계별로 생성된 레이어를 재활용하여 build 시간을 절약 가능
- 멀티스테이지 빌드 지원
    - Dockerfile의 멀티스테이지 사용을 통해 경량화된 이미지 생성 가능
- 보안 측면
    - Docker 소켓을 Mount하지 않기 때문에 Infra 보안 규제를 준수하기에 유리

<br/>

# 현재 Kaniko는 과거의 기술로 여겨짐
현재 Kaniko는 종종 과거의 기술로 여겨지고 있으며, 많은 실무 현장에서 더 현대적이고 유지보수가 활발한 빌드 툴로 이전 중입니다.

#### 프로젝트 종료 및 유지보수 중단
- 공식적으로 아카이브(archived) 처리되었으며, 더 이상 Google에서 유지보수하지 않습니다.
- 일부에서는 Chainguard가 Kaniko 유지보수를 이어가려는 움직임이 있지만, 전반적으로는 지원이 약화된 상태입니다.

#### BuildKit로의 전환 사례
- 실무 환경에서 Kaniko를 사용해오던 기업들이 BuildKit으로 전환하는 사례가 증가하고 있습니다.
- BuildKit은 최대 3배 빠른 빌드 속도, 병렬 처리, 멀티 아키텍처 지원, 우수한 캐시 반영, 보안 기능 등을 제공하며, 현업에서 속도와 안정성 면에서 큰 이점을 주고 있습니다. [link](https://hervekhg.medium.com/migrating-from-kaniko-to-buildkit-for-docker-builds-on-kubernetes-eks-1-33-4af5aee4b447)
- 예시로 Fortune 500 기업에서는 다음과 같은 개선 효과를 보았습니다:
    - 빌드 시간: 247초 → 92초 (약 63% 감소)
    - 실패율: 8.7% → 1.3%
    - 이미지 크기: 1.2GB → 785MB [link](https://www.nabilnoh.com/posts/buildkit-kaniko-replacement/?utm_source=chatgpt.com)

#### 실무자들의 의견 (Reddit 인용)
- “Kaniko is a dead project. It is unmaintained with (serious) known security issues.”
- “Kaniko can build a docker image … but Kaniko is unmaintained and has several unmitigated security issues.”
- 또한 많은 인프라 엔지니어들이 Podman, Buildah, 혹은 BuildKit으로 이동 중이라는 언급도 있습니다. [link](https://www.reddit.com/r/kubernetes/comments/1j7xewx/building_container_images_in_k8s_clusters_carvel/?utm_source=chatgpt.com)
