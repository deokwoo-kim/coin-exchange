# 2026-12-13 프로젝트 세팅

## 요약
- 개인 프로젝트 주제를 **코인 모의 거래소(coin-exchange)**로 정했다.
- 개발 환경(JDK, Git)을 준비하고, GitHub 저장소와 브랜치 전략, 보호 규칙을 세팅했다.
- 폴더 구조를 만들고, Spring Boot 프로젝트를 PR로 추가했다.

---

## 1. 주제 선정
- 목표: 취업용 포트폴리오. 특히 **동시성 문제**를 깊게 다뤄보고 싶다.
- 관심 분야인 투자와 연결해 **거래소**를 주제로 골랐다. 잔고 차감, 주문 체결처럼 동시성 문제가 도메인 자체에서 자연스럽게 생긴다.
- 주식 대신 **코인**을 고른 이유
  - 주식은 장 시간이 정해져 있고, 무료 API가 주는 종목 수가 적다.
  - 코인은 24시간 거래되고, 거래소 공개 API(바이낸스)로 실시간 시세를 받을 수 있다.

## 2. 개발 환경
| 항목 | 내용 |
|---|---|
| JDK | Eclipse Temurin 25 (winget 설치, JAVA_HOME/PATH 자동 등록) |
| Git | Git for Windows 2.56, GitHub CLI(`gh`) |
| IDE | IntelliJ IDEA (맥에서 JetBrains Gateway로 데스크탑에 SSH 접속) |

- **Temurin을 고른 이유**: 특정 회사에 종속되지 않는 OpenJDK 배포판이고, Docker 공식 이미지(`eclipse-temurin`)와 맞추기 좋다.
- **Java 25를 고른 이유**: 원래 쓰던 버전이다. Java 24부터 가상 스레드가 `synchronized`에서 캐리어 스레드를 붙잡는 **피닝 문제가 해결**돼서, 동시성 실험에도 의미가 있다.

## 3. 저장소 구조
```
coin-exchange/
├─ CLAUDE.md          # AI가 자동으로 읽는 입구. 상세 규칙은 docs/harness/
├─ backend/           # Spring Boot
├─ frontend/          # 화면 (AI 작성 예정)
└─ docs/
   ├─ harness/        # AI 작업 규칙과 컨텍스트
   └─ devlog/         # 개발 과정 기록 (이 문서)
```
- 백엔드와 프론트를 **한 저장소 안에서 폴더로 분리**했다. GitHub 링크 하나로 전체를 보여줄 수 있고, 내가 짠 코드(backend)와 AI가 짠 코드(frontend)의 경계가 명확하다.

### 백엔드 패키지 구조
부트캠프 팀 프로젝트와 같은 규칙을 따른다.
```
io.github.deokwookim.coinexchange
├─ domain/
│  ├─ member/  asset/  order/  trade/  market/  matching/
│  │  └─ (각 도메인 안) controller/ dto/ entity/ event/ exception/ repository/ service/
└─ global/
```
- 패키지명에는 하이픈을 쓸 수 없어서 GitHub 아이디 `deokwoo-kim`에서 하이픈을 뺐다.
- 도메인 안쪽 폴더(controller 등)는 실제 코드를 쓸 때 만든다. 빈 폴더는 Git이 추적하지 않아서 `.gitkeep`을 넣어뒀다.

## 4. 브랜치 전략과 보호 규칙
```
feature/xxx ──PR──> develop ──PR──> main
```
- 혼자 하는 프로젝트지만 **PR을 올리고 직접 머지**하는 방식으로 진행한다. 작업 단위가 PR로 남는다.
- 기본 브랜치는 `develop`. PR을 만들면 대상이 자동으로 develop이 된다.

### Ruleset (`main`, `develop` 대상)
| 규칙 | 설정 | 이유 |
|---|---|---|
| Require a pull request | ✅ | 직접 push 금지 |
| Required approvals | **0** | GitHub에서는 자기 PR을 자기가 승인할 수 없다. 1 이상이면 혼자서는 머지가 불가능하다 |
| Require approval of the most recent push | ❌ | 켜면 마지막 push를 다른 사람이 승인해야 해서 혼자서는 머지 불가 |
| Restrict deletions | ✅ | 실수로 브랜치 삭제 방지 |
| Block force pushes | ✅ | 기록 덮어쓰기 방지 |
| Restrict updates | ❌ | **PR 머지도 업데이트에 포함**돼서, 켜면 브랜치가 완전히 얼어버린다 |
| Restrict creations | ❌ | 켜면 develop 브랜치 자체를 만들 수 없다 |
| Require status checks | ❌ (CI 추가 후 켤 예정) | 아직 검사할 CI가 없다 |
| Bypass list | 비움 | 본인도 예외 없이 PR 흐름을 따른다 |

### 머지 방식: 일반 머지(Merge commit)
- feature 브랜치의 커밋이 그대로 남아서 개발 과정이 보인다.
- develop → main을 **squash로 머지하면 기록이 어긋난다.** main에는 합쳐진 새 커밋이 생기는데 develop은 그 커밋을 모르기 때문에, 다음 develop → main PR에서 이미 들어간 내용까지 차이로 잡히고 충돌이 나기 쉽다. 일반 머지만 쓰면 이 문제가 생기지 않는다.

### 커밋, PR 제목 규칙
Conventional Commits 형식을 커밋과 PR 제목 모두에 쓴다.
`feat:` `fix:` `chore:` `docs:` `refactor:` `test:`

## 5. Spring Boot 프로젝트 (PR #1)
| 항목 | 값 |
|---|---|
| Spring Boot | 4.2.0 |
| Java | 25 |
| 빌드 | Gradle (Kotlin DSL) |
| 의존성 | Spring Web, Validation, Lombok |
| 설정 파일 | `application.yml` (부트캠프 프로젝트와 같은 yml 형식) |

- **의존성을 최소로 시작한 이유**: JPA와 MySQL을 넣으면 DB 연결 설정이 없을 때 서버와 테스트가 뜨지 않는다. 기능을 만들 때 필요한 것만 추가한다.
- Spring Boot 3.x는 무료 지원이 끝나서 4.x로 시작했다.
- `gradlew`, `gradle-wrapper.properties`, `.gitignore` 등은 Spring Initializr가 자동으로 만든 파일이다. 앞으로 직접 자주 고칠 파일은 `build.gradle.kts`(의존성)와 `application.yml`(설정)이다.

## 6. 트러블슈팅

### 6-1. push가 거절됨: `workflow` 권한 없음
```
refusing to allow an OAuth App to create or update workflow ... without `workflow` scope
```
- 원인: `gh` 로그인 토큰에 `.github/workflows/` 파일을 올릴 권한이 없었다.
- 해결: `gh auth refresh -h github.com -s workflow`
  - 밖에서 맥으로 원격 작업 중이라, 데스크탑에서 명령을 실행하고 맥 브라우저에서 `github.com/login/device`에 코드를 입력하는 **디바이스 코드 인증**으로 해결했다.

### 6-2. IntelliJ에 이전 프로젝트 모듈(`shadowex`)이 남아 있음
- 원인: 파일을 지워도 IntelliJ의 프로젝트 설정(`.idea/`)과 캐시에 이전 Gradle 모듈 정보가 남아 있었다.
- 해결: IntelliJ에서 프로젝트를 닫고 → `.idea/` 삭제 → 다시 열기.
- 주의: IntelliJ가 열려 있는 동안 `.idea`를 지우면 닫을 때 다시 만들어진다.

### 6-3. application.yml이 이름만 바뀌고 내용은 properties 형식으로 머지됨 (PR #2)
- 원인: `git mv`로 이름을 바꾼 뒤 내용을 고쳤는데, **내용 변경을 `git add` 하지 않고 커밋**했다. 로컬 빌드는 작업 폴더의 고친 파일로 돌아서 통과했기 때문에 문제를 못 잡았다.
- 해결: 내용을 yml 형식으로 고치는 PR #2를 올려서 머지했다.
- 배운 점
  - 커밋 전에 `git diff --cached`로 **실제로 커밋될 내용**을 확인한다.
  - GitHub에 올라간 내용 그대로 빌드하는 **CI가 있었다면 잡을 수 있었다.** 다음 작업으로 CI를 추가한다.

## 7. 다음 할 일
- [ ] GitHub Actions CI 추가 (PR마다 빌드, 테스트)
- [ ] CI 추가 후 Ruleset에 "Require status checks to pass" 켜기
- [ ] 루트 `.gitignore` 추가 (`.idea/`가 루트에서 무시되지 않음)
- [ ] `docs/harness/`에 작업 규칙 정리 (구조, 커밋 규칙 등)
