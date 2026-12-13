# 2026-12-13 백엔드 CI 추가

## 요약
- GitHub Actions로 **백엔드 CI**를 추가했다 (PR #4). PR을 올리거나 develop/main에 머지되면 자동으로 빌드하고 테스트한다.
- Ruleset에 **`Backend Check` 통과를 필수**로 걸었다. 이제 CI가 실패한 PR은 머지할 수 없다.
- 워크플로 파일은 AI의 설명을 들으면서 **블록 단위로 직접 작성**했다.

---

## 1. CI가 뭔지, 왜 필요한지
- CI(Continuous Integration)는 코드를 올릴 때마다 **깨끗한 새 컴퓨터에서 자동으로 빌드하고 테스트**해서, 깨진 코드가 develop/main에 섞이지 않게 막는 장치다.
- CI가 테스트를 만들어주지는 않는다. **내가 `src/test/java`에 작성한 테스트를 대신 돌려줄 뿐이다.** 그래서 CI의 효과는 테스트를 얼마나 잘 써두느냐에 달려 있다.
  - 테스트가 없어도 잡히는 것: 컴파일 에러, 커밋에서 빠진 파일
  - 테스트를 써둬야 잡히는 것: 기능 버그, 동시성 깨짐
- 이 프로젝트에서 특히 필요한 이유
  - 이전 작업에서 `application.yml` 내용이 커밋에서 빠졌는데, 로컬 빌드는 작업 폴더 기준이라 통과해 버렸다(project-setup 6-3). CI는 **커밋된 코드만으로** 빌드한다.
  - 앞으로 동시성 테스트가 쌓이면, 기능을 추가할 때마다 기존 동시성 처리가 깨지지 않았는지 PR마다 자동으로 검증된다.

## 2. 참고한 이전 프로젝트
| 프로젝트 | CI 방식 | 가져온 것 |
|---|---|---|
| NBE12-14-2/3-Team01 | `backend-ci.yml` 하나. PR과 push에서 `./gradlew check` | **뼈대 전체.** `backend/` 폴더, Java 25, Temurin까지 지금 구조와 같다 |
| NBE12-14-final-Alt-F4 | 변경 감지(paths-filter), 중복 실행 취소, 실패 시 리포트 업로드, main PR 출처 검사 | **중복 실행 취소, 실패 시 리포트 업로드** |

- `paths-filter`는 프론트가 아직 없어서 넣지 않았다.
- 최종 프로젝트 필터에는 `.github/workflows/ci.yml`이 적혀 있었는데 실제 파일명은 `develop-pr-test.yml`이었다. 워크플로 파일만 고쳤을 때는 CI가 돌지 않는 작은 버그였다.

### 실무 CI와 비교
실무 CI는 보통 빌드 → 스타일 검사 → 단위 테스트 → 통합 테스트(Testcontainers) → 커버리지(JaCoCo) → 정적 분석(SonarQube) → 보안 검사 순으로 쌓는다. 처음부터 다 넣지 않고 **필요해지는 시점에 하나씩** 추가하기로 했다.

| 시점 | 추가할 것 |
|---|---|
| 지금 | 빌드 + 테스트 |
| MySQL 붙일 때 | Testcontainers 통합 테스트 |
| 동시성 테스트가 쌓이면 | JaCoCo 커버리지 (선택) |
| 배포할 때 | Docker 이미지 빌드 → CD |

## 3. 워크플로 구조
파일 위치: **`.github/workflows/backend-ci.yml`** (저장소 최상위)
- GitHub은 **최상위의 `.github/workflows/`만** 읽는다. 백엔드용이라고 `backend/` 안에 넣으면 CI가 아예 돌지 않는다.

```yaml
name: Backend CI

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop, main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  backend-check:
    name: Backend Check
    runs-on: ubuntu-latest
    timeout-minutes: 15
    defaults:
      run:
        working-directory: backend

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up JDK 25
        uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '25'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6
        with:
          cache-provider: basic

      - name: Run backend checks
        run: ./gradlew check

      - name: Upload test reports
        if: failure()
        uses: actions/upload-artifact@v7
        with:
          name: backend-test-reports
          path: backend/build/reports/tests/test
          retention-days: 7
```

### 설정별 이유
| 설정 | 이유 |
|---|---|
| `pull_request` + `push` (develop, main) | PR에서 **머지 전에** 검사하고, 머지 후 최종 결과를 한 번 더 검사한다. PR 두 개가 각자는 통과해도 합치면 깨지는 경우를 잡는다. feature 브랜치 push에서는 돌리지 않는다(PR부터 검사하면 충분). |
| `permissions: contents: read` | CI 임시 토큰(GITHUB_TOKEN)에 **코드 읽기 권한만** 준다. 외부 액션에 문제가 있어도 저장소를 바꿀 수 없다. 최소 권한 원칙. |
| `concurrency` + `cancel-in-progress` | 같은 PR에 새로 push하면 **이전 실행을 취소**한다. 그룹 키로 PR 번호가 아니라 `github.ref`를 쓴 이유는 push 이벤트에는 PR 번호가 없기 때문이다. `github.ref`는 PR(`refs/pull/4/merge`)과 push(`refs/heads/develop`) 모두 값이 있다. |
| `name: Backend Check` | PR 화면과 **Ruleset 필수 검사 목록에 보이는 이름**이다. |
| `timeout-minutes: 15` | 기본값은 6시간이다. 동시성 테스트에서 **데드락**이 나도 15분 안에 끊긴다. |
| `working-directory: backend` | `gradlew`가 `backend/` 안에 있어서, `run:` 명령을 그 안에서 실행한다. |
| `distribution: temurin` | 로컬 JDK와 같은 배포판으로 맞춘다. |
| `java-version: '25'` (따옴표) | YAML은 따옴표 없는 숫자를 숫자로 읽어서 `3.10`이 `3.1`이 되는 사고가 난다. 버전은 문자열로 쓴다. |
| `cache-provider: basic` | setup-gradle의 기본 캐시는 별도 이용약관이 붙은 방식이라, GitHub 기본 캐시를 쓰는 오픈소스 방식을 지정했다(Team01과 같음). |
| `./gradlew check` (`test` 대신) | 지금은 `test`와 같지만, 나중에 Checkstyle, JaCoCo 같은 검사를 추가하면 `check`에 자동으로 연결된다. CI 파일을 다시 고칠 필요가 없다. |
| 실패 시 리포트 업로드 | 로그만으로는 어떤 테스트가 왜 실패했는지 보기 불편하다. HTML 리포트를 받아서 보면 된다. 가끔만 실패하는 동시성 테스트를 분석할 때 쓸모가 있다. |

## 4. Ruleset 연결
- Ruleset `protect-main-develop`에 **Require status checks to pass → `Backend Check`**를 추가했다.
- GitHub은 **최근에 한 번이라도 실행된 check만** 검색 목록에 보여준다. 그래서 CI를 먼저 PR에서 한 번 돌리고 나서 연결했다.
- **Require branches to be up to date before merging은 껐다.** 켜면 develop이 앞서갈 때마다 PR 브랜치를 갱신하고 CI를 다시 돌려야 한다. 혼자 하는 프로젝트라 PR이 동시에 쌓일 일이 적고, 머지 후 develop push CI가 한 번 더 검사해 준다.

## 5. 결과
- PR #4에서 첫 실행 **성공 (46초)**. `Upload test reports`는 `if: failure()` 조건대로 건너뛰었다.
- 머지 직후 develop에 대한 **push 이벤트 CI도 자동으로 실행**돼서 성공했다. PR 단계에서 한 번, 머지 후 한 번, 두 번 검사하는 구조가 동작한다.
- PR 화면의 `Backend Check` 옆에 `Required`가 붙었다. 이제 CI가 실패하면 머지 버튼이 잠긴다.

## 6. 트러블슈팅과 배운 점

### 6-1. YAML 배열에서 쉼표를 빠뜨림
```yaml
branches: [develop main]    # 잘못됨
branches: [develop, main]   # 맞음
```
- `[develop main]`은 항목 2개가 아니라 **`"develop main"`이라는 이름의 브랜치 1개**가 된다.
- 문법상으로는 맞아서 **에러 없이 CI가 조용히 실행되지 않는다.** 올리기 전에 잡아서 고쳤다.

### 6-2. `working-directory`는 `run:`에만 적용된다
- `defaults.run.working-directory: backend`는 `run:` 명령에만 적용되고, `uses:` 액션에는 적용되지 않는다.
- 그래서 리포트 업로드 경로는 저장소 최상위 기준인 `backend/build/reports/tests/test`로 써야 한다. `build/reports/...`로 쓰면 파일이 없다는 경고만 남기고 넘어간다.

### 6-3. IntelliJ의 "필수 프로퍼티 'jobs', 'on' 누락" 경고
- IntelliJ는 `.github/workflows/` 안의 yml을 GitHub Actions 파일로 인식해서 스키마 검사를 한다.
- 작성 도중에 필수 항목이 아직 없어서 뜬 경고다. 다 쓰면 사라진다. "누락된 프로퍼티 추가"를 누르면 빈 틀이 자동으로 들어가서 누르지 않았다.

### 6-4. `gradlew` 실행 권한
- 리눅스 CI에서 `./gradlew`를 실행하려면 git에 **실행 권한(100755)**으로 저장돼 있어야 한다. 없으면 `Permission denied`로 실패한다.
- Spring Boot 프로젝트를 만들 때 이미 실행 권한으로 커밋해 둬서 문제가 없었다.

### 6-5. 줄바꿈(CRLF)
- Windows IntelliJ에서 만든 파일은 줄 끝이 CRLF지만, Git 설정 `core.autocrlf=true`가 **커밋할 때 LF로 바꿔준다.** 리눅스 CI에서도 문제없다.

### 6-6. IntelliJ 터미널을 Git Bash로 변경
- Windows PowerShell은 프롬프트에 현재 브랜치를 보여주지 않아서, IntelliJ 터미널을 Git Bash로 바꿨다.
- 설정: Settings → Tools → Terminal → Shell path = `"C:\Program Files\Git\bin\bash.exe"`
- 처음에 경로가 `"C:\Program Files\Git\bin\bash.exe" Files\Git\bin\bash.exe`처럼 **중복으로 붙어서** 터미널이 열리자마자 꺼졌다. bash가 뒤에 붙은 문자열을 실행할 스크립트 파일로 받아들였기 때문이다. 입력칸을 비우고 다시 넣어서 해결했다.
- 경로에 공백(`Program Files`)이 있어서 따옴표로 감싸야 한다.

## 7. 다음 할 일
- [x] GitHub Actions CI 추가 (PR #4)
- [x] Ruleset에 "Require status checks to pass" 켜기
- [ ] 루트 `.gitignore` 추가 (`.idea/`가 루트에서 무시되지 않음)
- [ ] `docs/harness/`에 작업 규칙 정리 (구조, 커밋 규칙 등)
- [ ] `backend-ci.yml` 파일 끝 줄바꿈 추가 (다음에 이 파일을 고칠 때 같이)
- [ ] 실패 시 리포트 업로드가 실제로 동작하는지 확인 (테스트가 처음 실패할 때)
