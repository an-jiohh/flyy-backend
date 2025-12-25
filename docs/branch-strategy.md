# Branch Strategy (GitHub Flow)

이 프로젝트는 **GitHub Flow**를 기반으로 브랜치 전략을 운영한다.  
단순한 구조를 유지하고 CI/CD 자동화와 잘 연동되도록 설계하는 것을 목표로 한다.

---

## 1. 브랜치 구성

### main
- 항상 **배포 가능한 상태**를 유지한다.
- 직접 push는 금지하며, **Pull Request(PR)** 를 통해서만 변경한다.
- `main`에 머지되는 시점이 배포 트리거가 된다.

### feature 브랜치
- 모든 작업은 `main`에서 **새 브랜치로 분기**하여 진행한다.
- 기능, 버그 수정, 리팩터링, 설정 변경 등 **모든 변경은 feature 브랜치에서 수행**한다.
- 브랜치는 **짧게 사용**하고, 작업 완료 후 즉시 삭제한다.

#### 네이밍 규칙

feature/

#### 예시

feature/login  
feature/fix-auth-token  
feature/refactor-user-service  

> GitHub Flow에서는 브랜치 이름의 의미보다  
> **PR → 검증 → 빠른 main 머지** 흐름이 핵심이다.

---

## 2. 작업 흐름

1. `main`에서 feature 브랜치를 생성한다.
2. 기능 개발 및 커밋을 진행한다.
3. Pull Request를 생성한다.
4. CI(빌드/테스트) 통과를 확인한다.
5. PR을 **Squash Merge** 방식으로 `main`에 병합한다.
6. 병합 후 feature 브랜치는 삭제한다.

---

## 3. Pull Request 규칙

- 모든 변경은 반드시 PR을 통해서만 `main`에 병합한다.
- PR 조건
    - CI(빌드/테스트) 통과 필수
    - Self-review 또는 리뷰 완료 후 머지
- 머지 방식은 **Squash Merge**를 기본으로 한다.
    - main 브랜치 히스토리를 단순하게 유지하기 위함

---

## 4. 긴급 수정(Hotfix)

- 운영 중 긴급 수정이 필요한 경우에도 **동일한 흐름**을 따른다.
- `main`에서 feature 브랜치를 생성하여 수정 후 PR로 병합한다.

#### 예시

feature/hotfix-token-expire

> 별도의 장기 hotfix 브랜치는 운영하지 않는다.

---

## 5. 이 전략을 사용하는 이유

- 브랜치 수가 적어 관리가 단순하다.
- CI/CD 파이프라인 설계가 쉽다.
- 작은 변경을 자주 배포할 수 있다.
- 초기 프로젝트부터 대규모 서비스까지 확장 가능하다.

---

## 6. 요약

- 브랜치 전략: **GitHub Flow**
- 브랜치 구성: `main` + 짧은 feature 브랜치
- main 직접 push 금지
- 모든 변경은 PR을 통해 병합
- 머지 방식: **Squash Merge**