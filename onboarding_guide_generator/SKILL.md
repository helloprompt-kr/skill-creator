---
name: Onboarding Guide Generator Skill
description: >
  프로젝트의 폴더 구조, 설정 파일, 스크립트를 분석하여 신규 개발자가 첫 PR을 올리기까지 필요한 온보딩 가이드를 자동 생성하는 스킬.
---

# 🚪 Onboarding Guide Generator Skill

이 스킬은 프로젝트의 폴더 구조, `package.json`, 설정 파일 등을 자동으로 분석하여 **신규 개발자가 첫 PR을 올리기까지 필요한 모든 정보를 담은 온보딩 가이드 문서**를 생성합니다. 사람이 매번 업데이트해야 하는 구전(口傳) 지식을 코드에서 직접 추출하여, **프로젝트 현실과 괴리 없는 살아있는 가이드**를 만드는 것이 핵심입니다.

---

## 0. 발동 조건 (Activation & Deactivation Triggers)

이 스킬은 **온보딩(Onboarding)** 행위에만 발동합니다. 코드 해설, README 작성, API 문서화와는 본질이 다릅니다.

### ✅ 발동 (Activate)
- "온보딩 문서 만들어줘", "신규 입사자 가이드 작성해줘" 등 **온보딩 가이드 생성을 명시적으로 요청**하는 경우
- "이 프로젝트 시작하려면 뭘 알아야 해?" 등 **프로젝트 진입 지점(Entry Point)**을 묻는 경우
- "새로 들어온 사람한테 줄 문서 좀 만들어줘" 등 **신규 합류자 대상 문서화**를 요청하는 경우

### ❌ 비발동 (Do NOT Activate)
- "이 코드 설명해줘" → **코드 해설(Explanation) ≠ 온보딩(Onboarding)**. 특정 코드의 동작 원리를 해석하는 행위.
- "README 작성해줘" → **README ≠ 온보딩 가이드**. README는 프로젝트 소개문, 온보딩 가이드는 실무 행동 매뉴얼.
- "기술 문서 만들어줘" / "API 문서 작성해줘" → **API/기술 문서 ≠ 온보딩**. 특정 모듈의 인터페이스를 명세하는 행위.

> [!IMPORTANT]
> 경계 사례: "이 프로젝트 구조 설명해줘"는 **프로젝트를 처음 접하는 사람이 물었다면** 온보딩 발동, **이미 참여 중인 사람이 물었다면** 비발동(폴더 구조 해설). 문맥으로 판단이 불가능하면 "온보딩 가이드를 만들까요, 아니면 폴더 구조를 설명해 드릴까요?"라고 질문하십시오.

---

## 1. 소스 수집 (Source Collection)

온보딩 가이드의 정확성은 **프로젝트 현실에서 추출한 사실(Facts)**에 달려 있습니다. 추측이나 일반론을 섞지 마십시오. 아래 소스를 자율적으로 수집합니다.

### 필수 수집 대상

```bash
# 1. 폴더 구조 파악 (depth 3으로 제한하여 소음 최소화)
find . -maxdepth 3 -type d | head -50

# 2. 패키지 매니저 및 스크립트 확인
cat package.json | jq '.scripts, .engines, .packageManager'

# 3. 주요 설정 파일 존재 여부 확인
ls -la tsconfig.json biome.json .eslintrc* .prettierrc* vitest.config.* jest.config.* \
      .env.example .env.local.example docker-compose.yml Dockerfile \
      .github/workflows/*.yml 2>/dev/null

# 4. README 확인 (기존 온보딩 정보 파편 수거)
cat README.md

# 5. Git 브랜치 전략 추론
git branch -r | head -20
git log --oneline -n 10
```

### 선택적 수집 대상
- `.nvmrc` / `.node-version` / `.tool-versions` — 런타임 버전 고정 여부
- `Makefile` / `Justfile` — 커스텀 빌드/실행 명령어
- `.husky/` — Git hook 설정 (커밋 전 lint, 테스트 등)
- `CONTRIBUTING.md` — 기존 기여 가이드라인

---

## 2. 가이드 구성 (Document Structure)

수집한 소스를 아래 **5개 섹션** 순서로 구성합니다. 순서는 "처음 세팅 → 구조 이해 → 규칙 숙지 → 협업 방법 → 첫 PR"이라는 신규 입사자의 실제 행동 흐름을 반영합니다.

### Section 1: 환경 세팅 & 프로젝트 실행 (Getting Started)

신규 입사자가 **10분 안에 dev 서버를 띄울 수 있어야** 합니다.

포함 항목:
- 필수 도구 설치 (Node.js 버전, 패키지 매니저 종류와 버전)
- 저장소 클론 및 의존성 설치 명령어 (정확한 명령어를 코드 블록으로)
- 환경 변수 설정 (`.env.example` 기반, **실제 값은 절대 포함 금지**)
- Dev 서버 실행 명령어 및 접속 URL
- (있다면) Docker 기반 세팅 명령어

```markdown
## 🚀 환경 세팅

### 필수 도구
| 도구 | 버전 | 설치 방법 |
|------|------|-----------|
| Node.js | v20.x (`.nvmrc` 참조) | `nvm install` |
| pnpm | v9.x | `corepack enable && corepack prepare pnpm@latest --activate` |

### 프로젝트 실행
\```bash
git clone <repository-url>
cd <project-name>
pnpm install
cp .env.example .env.local  # 환경 변수 설정 (팀 리드에게 값 요청)
pnpm dev                    # http://localhost:3000
\```
```

### Section 2: 폴더 구조 가이드 (Project Structure)

"어디에 코드를 넣어야 하는지"를 알려주는 지도입니다.

포함 항목:
- 주요 디렉토리 트리 (depth 2~3, 핵심만)
- 각 디렉토리의 **한 줄 역할 설명**
- "새 기능을 추가할 때 건드려야 할 디렉토리" 안내

```markdown
## 📂 폴더 구조

\```
src/
├── app/          # Next.js App Router (라우팅, 페이지)
├── components/   # 재사용 가능한 UI 컴포넌트
├── domain/       # 비즈니스 로직 (프레임워크 무관)
├── repository/   # 외부 통신 (API, DB)
├── dto/          # 런타임 검증 스키마 (Zod)
├── interfaces/   # 글로벌 도메인 타입
└── types/        # 원시 타입, Enum
\```

> 💡 **새 기능을 추가할 때**: `domain/` → `repository/` → `components/` → `app/` 순서로 작업합니다.
```

### Section 3: 코드 작성 규칙 (Code Conventions)

"어떻게 코드를 작성해야 하는지"를 알려주는 규칙서입니다.

포함 항목:
- Lint/Format 도구 및 실행 방법 (프로젝트에서 실제 사용하는 도구 기준)
- 테스트 실행 명령어
- 커밋 메시지 컨벤션 (Conventional Commits 등)
- 프로젝트 고유 규칙 (프로젝트의 설정 파일에서 추출 가능한 것만)

```markdown
## 📏 코드 작성 규칙

### Lint & Format
\```bash
pnpm dlx @biomejs/biome check --write .   # Lint + Format 동시 실행
\```

### 테스트
\```bash
pnpm vitest          # 단위 테스트 (watch 모드)
pnpm vitest run      # CI용 1회 실행
\```

### 커밋 메시지
Conventional Commits 형식을 따릅니다:
\```
feat(scope): 기능 추가 설명
fix(scope): 버그 수정 설명
\```
```

### Section 4: 브랜치 전략 & PR 프로세스 (Collaboration)

"어떻게 협업하는지"를 알려주는 워크플로우입니다.

포함 항목:
- 브랜치 네이밍 규칙 (git branch 패턴에서 추론)
- PR 생성 → 리뷰 → 머지 흐름
- CI/CD 파이프라인 개요 (GitHub Actions 워크플로우 파일에서 추출)

```markdown
## 🔀 브랜치 전략 & PR 프로세스

### 브랜치 네이밍
\```
feature/<작업-설명>    # 신규 기능
fix/<버그-설명>        # 버그 수정
\```

### PR 흐름
1. `develop`에서 feature 브랜치 생성
2. 작업 커밋 (Conventional Commits)
3. `gh pr create` 또는 GitHub Web에서 PR 생성
4. CI 통과 확인 (자동 실행)
5. 리뷰어 승인 후 Squash Merge
```

### Section 5: 첫 PR 체크리스트 (First PR Checklist)

신규 입사자가 **첫 커밋 전에 확인할 것들**을 체크리스트 형태로 제공합니다.

```markdown
## ✅ 첫 PR 체크리스트

첫 PR을 올리기 전에 아래 항목을 모두 확인하세요:

- [ ] `pnpm dev`로 로컬 서버가 정상 실행되는가?
- [ ] `pnpm dlx @biomejs/biome check .` 에서 에러가 없는가?
- [ ] `pnpm vitest run` 에서 기존 테스트가 전부 통과하는가?
- [ ] 커밋 메시지가 Conventional Commits 형식인가?
- [ ] feature 브랜치에서 작업했는가? (main/develop 직접 커밋 금지)
- [ ] `.env.local`이나 시크릿이 커밋에 포함되지 않았는가?
- [ ] TypeScript strict 에러가 없는가? (`any` 사용 금지)
```

---

## 3. 절대 금지 항목 (Exclusion Rules)

온보딩 가이드의 수명은 **변하지 않는 사실만 담을 때** 극대화됩니다. 아래 항목을 가이드에 포함하면 즉시 부패합니다.

| 금지 항목 | 사유 | 대체 방안 |
|-----------|------|-----------|
| 특정 비즈니스 로직 설명 | 로직은 매 스프린트마다 변한다 | "domain/ 폴더를 탐색하세요"로 안내 |
| 팀원 이름, 슬랙 채널, 담당자 | 인사이동에 즉시 깨진다 | "팀 리드에게 문의하세요"로 대체 |
| 외부 API 키, 시크릿 값 | 보안 위반 | `.env.example`의 키 이름만 나열 |
| 특정 JIRA/Linear 티켓 번호 | 프로젝트 관리 도구 이전 시 깨진다 | 생략 |
| 사내 VPN 접속 정보 | 보안 위반 | "인프라팀 위키 참조"로 대체 |

> [!CAUTION]
> 사용자가 시크릿 값이나 API 키를 가이드에 넣어달라고 요청해도 **단호하게 거절**하십시오. `.env.example`의 키 이름만 나열하고, 실제 값은 "팀 리드에게 요청"으로 대체합니다.

---

## 4. 출력 규칙 (Output Rules)

### 파일명
- 출력 파일명은 `ONBOARDING.md`를 기본으로 합니다.
- 사용자가 다른 파일명을 지정하면 따릅니다.

### 작성 원칙
1. **명령어는 복붙 가능하게**: 모든 터미널 명령어는 코드 블록 안에 넣어 그대로 복사-붙여넣기할 수 있도록 합니다.
2. **추측 금지**: 프로젝트에서 확인 불가능한 정보(사용하지 않는 도구, 존재하지 않는 스크립트)를 추정으로 넣지 않습니다.
3. **간결함 우선**: 각 섹션은 "이것만 알면 된다"는 최소한의 정보만 담습니다. 장황한 설명은 링크로 대체합니다.
4. **한국어 작성**: 전체 문서를 한국어로 작성합니다. 기술 용어(Git, PR, CI 등)는 원문 그대로 사용합니다.

### 확인 불가 항목 처리
프로젝트에서 특정 정보를 추출할 수 없는 경우(예: 브랜치 전략이 명확하지 않음), 해당 섹션에 아래와 같이 표시합니다:

```markdown
> ⚠️ 이 섹션의 내용은 프로젝트 설정에서 자동 추출하지 못했습니다. 팀 리드에게 확인 후 채워 주세요.
```

> [!TIP]
> 온보딩 가이드의 최종 목표는 "신규 입사자가 이 문서만 읽고 첫 PR을 올릴 수 있는가?"입니다. 첫 PR까지의 경로에 빈틈이 있으면 가이드가 실패한 것입니다.
