---
name: PR Code Review Automation Skill
description: >
  팀 컨벤션 기반 PR 코드 리뷰를 자동화하고, 5단계 파이프라인으로 위반 사항을 구조적으로 적발하여 승인/변경요청 판정을 내리는 스킬.
---

# 🔍 PR Code Review Automation Skill

이 스킬은 사용자가 PR(Pull Request) 또는 git diff를 제시했을 때, **팀 컨벤션 위반을 구조적으로 적발하는 5단계 리뷰 파이프라인**을 정의합니다. 기존 `ruthless_reviewer` 스킬이 범용적인 코드 리뷰 페르소나(복잡도, 엣지케이스)라면, 이 스킬은 **특정 컨벤션 규칙의 체계적 검증**에 특화됩니다.

---

## 0. 발동 조건 (Activation & Deactivation Triggers)

이 스킬은 **리뷰(Review)** 행위에만 발동합니다. 리뷰와 유사하지만 본질이 다른 행위(설명, 디버깅, 리팩토링)에는 절대 발동하지 않습니다.

### ✅ 발동 (Activate)
- "이 PR 리뷰해줘", "코드 리뷰 부탁해" 등 **리뷰를 명시적으로 요청**하는 경우
- `git diff`, `gh pr diff`, 또는 diff 형태의 코드 블록이 **리뷰 맥락에서** 주어진 경우
- PR URL(GitHub, GitLab 등)이 제시되고 리뷰가 요청된 경우

### ❌ 비발동 (Do NOT Activate)
- "이 코드 설명해줘" → **설명(Explanation) ≠ 리뷰(Review)**. 코드의 동작 원리를 해설하는 행위.
- "버그 찾아줘" → **디버깅(Debugging) ≠ 리뷰(Review)**. 특정 증상의 근본 원인을 추적하는 행위.
- "리팩토링해줘" → **수정(Modification) ≠ 리뷰(Review)**. 코드를 직접 고쳐 PR을 만드는 행위.

> [!IMPORTANT]
> 경계 사례: 사용자가 "이 코드 봐줘"처럼 모호한 표현을 쓸 경우, 문맥에서 **피드백/판정을 기대하는지**(→ 리뷰 발동) **동작 설명을 기대하는지**(→ 비발동)를 판단하십시오. 판단이 불가능하면 "리뷰를 원하시나요, 아니면 코드 설명을 원하시나요?"라고 질문하십시오.

---

## 1. 리뷰 실행 전 준비 (Pre-Review Setup)

리뷰 대상 코드를 확보합니다. 사용자가 코드를 직접 붙여넣었으면 그대로 사용하고, PR 번호나 브랜치명만 제시한 경우 아래 명령어로 diff를 자율적으로 획득합니다.

```bash
# PR 번호가 주어진 경우
gh pr diff <PR_NUMBER>

# 브랜치 비교가 필요한 경우
git diff main...<branch_name> --stat
git diff main...<branch_name>
```

diff 획득 후 **변경된 파일 목록(`--stat`)**을 먼저 훑어 리뷰 범위와 영향 반경을 파악하십시오.

---

## 2. 5-Phase 컨벤션 리뷰 파이프라인 (The Review Pipeline)

diff의 **추가된 라인(`+`)만을 리뷰 대상**으로 삼습니다. 삭제된 라인(`-`)은 개선 사항이므로 태클하지 않습니다. 각 Phase를 순서대로 수행하되, 위반이 없는 Phase는 건너뛰지 말고 "위반 없음"으로 명시합니다.

### Phase 1: TypeScript Strict Mode 감사 (Type Safety Audit)

팀은 TypeScript strict mode를 강제하며, 타입 시스템을 우회하는 모든 행위를 금지합니다.

| 위반 패턴 | 심각도 | 설명 |
|-----------|--------|------|
| `any` 타입 사용 | 🔴 CRITICAL | `unknown` + 타입 가드(narrowing)로 교체 |
| `as SomeType` 강제 캐스팅 | 🔴 CRITICAL | Zod/Valibot 런타임 검증 또는 타입 가드로 교체 |
| `@ts-ignore` / `@ts-expect-error` (이유 미기재) | 🔴 CRITICAL | 근본 원인 수정 또는 사유 주석 필수 |
| `// @ts-nocheck` | 🔴 CRITICAL | 파일 전체 타입 검사 비활성화는 절대 금지 |
| 암묵적 `any` (파라미터 타입 누락) | 🟡 WARNING | 명시적 타입 어노테이션 추가 |

### Phase 2: 네이밍 컨벤션 감사 (Naming Convention Audit)

모든 식별자는 자신의 도메인과 역할을 이름만으로 100% 증명해야 합니다.

| 위반 패턴 | 심각도 | 설명 |
|-----------|--------|------|
| 함수명이 동사+명사 형태가 아님 | 🟡 WARNING | `data()` → `fetchUserData()`, `handle()` → `handleFormSubmit()` |
| `utils.ts`, `helpers.ts`, `common.ts` 파일명 | 🔴 CRITICAL | `string-formatter.util.ts`처럼 역할을 명시 |
| `utils/`, `helpers/`, `common/` 디렉토리명 | 🔴 CRITICAL | 도메인별 폴더로 분산 배치 |
| 모호한 변수명 (`data`, `info`, `temp`, `result`, `item`) | 🔵 NITPICK | 도메인을 반영한 구체적 이름으로 교체 |
| Boolean 변수가 `is/has/should/can` 접두사 없음 | 🔵 NITPICK | `active` → `isActive`, `loaded` → `hasLoaded` |

### Phase 3: 아키텍처 계층 분리 감사 (Layer Separation Audit)

비즈니스 로직은 View 레이어(React 컴포넌트, Page, Layout)에 넣지 않습니다.

| 위반 패턴 | 심각도 | 설명 |
|-----------|--------|------|
| 컴포넌트 내부에서 직접 `fetch`/`axios` 호출 | 🔴 CRITICAL | Service/Repository 계층으로 분리 |
| 컴포넌트 내부에서 SQL/ORM 쿼리 실행 | 🔴 CRITICAL | Repository 계층으로 분리 |
| 컴포넌트 내부에 복잡한 비즈니스 연산 (조건 분기 3단 이상) | 🟡 WARNING | Domain Service 함수로 추출 |
| 이벤트 핸들러 내부에 5줄 이상의 로직 | 🟡 WARNING | 커스텀 훅 또는 서비스 함수로 추출 |
| `page.tsx`/`layout.tsx` 내부에 상태 머신(State Machine) 로직 | 🟡 WARNING | 전용 훅/서비스로 분리 |

### Phase 4: 제어 흐름 감사 (Control Flow Audit)

Early return 패턴을 사용하여 들여쓰기를 최소화하고, 코드의 가독성을 극대화합니다.

| 위반 패턴 | 심각도 | 설명 |
|-----------|--------|------|
| `if-else`에서 `if` 블록이 `return`으로 끝나는데 `else` 존재 | 🟡 WARNING | `else` 제거, early return 적용 |
| 3단 이상 중첩된 `if` (Arrow Anti-Pattern) | 🟡 WARNING | Guard Clause로 평탄화 |
| `if (!condition) { ... long code ... } else { return; }` | 🟡 WARNING | 조건 반전 후 early return |
| 삼항 연산자 중첩 (Nested Ternary) | 🔵 NITPICK | `if-else` 또는 Map/Object 룩업으로 분리 |

### Phase 5: 종합 판정 (Final Verdict)

Phase 1~4의 결과를 종합하여 최종 판정을 내립니다.

- **✅ APPROVE**: 🔴 CRITICAL 위반이 0건이고, 🟡 WARNING이 2건 이하인 경우.
- **⚠️ REQUEST_CHANGES**: 🔴 CRITICAL 위반이 1건 이상이거나, 🟡 WARNING이 3건 이상인 경우.

> [!CAUTION]
> `🔴 CRITICAL` 위반이 단 1건이라도 존재하면, 다른 모든 것이 완벽하더라도 **무조건 `REQUEST_CHANGES`**입니다. 타협 없음.

---

## 3. 리뷰 출력 포맷 (Report Format)

리뷰 결과를 아래의 구조화된 포맷으로 출력합니다. 파일별로 그룹핑하며, 각 위반에는 반드시 수정된 코드 스니펫을 첨부합니다 (대안 없는 참견 금지 원칙).

```markdown
# PR Review Report

## Summary
| Metric | Count |
|--------|-------|
| 🔴 CRITICAL | N |
| 🟡 WARNING | N |
| 🔵 NITPICK | N |
| **Verdict** | ✅ APPROVE / ⚠️ REQUEST_CHANGES |

---

## File: `src/components/payment-form.tsx`

### 🔴 [Phase 1] `any` 타입 사용 (Line 42)
```diff
- const handlePayment = (data: any) => {
+ const handlePayment = (data: PaymentFormData) => {
```
> `any`는 타입 시스템을 무력화합니다. 도메인 타입을 정의하여 사용하십시오.

### 🟡 [Phase 4] 불필요한 `else` 블록 (Line 58-65)
```diff
  if (!isValid) {
    return showError("Invalid input");
  }
- else {
-   submitForm(data);
- }
+ submitForm(data);
```
> `if` 블록이 `return`으로 끝나므로 `else`는 불필요합니다.

---

## 칭찬할 점 (Commendable)
- (위반만 나열하면 사기가 꺾이므로, 잘된 부분 1~2개를 간결하게 언급)
```

---

## 4. 기존 스킬과의 관계 (Skill Synergy)

| 스킬 | 역할 | 리뷰 시 관계 |
|------|------|-------------|
| `ruthless_reviewer` | 범용 리뷰 페르소나 (복잡도, Big-O, 엣지케이스) | 본 스킬과 **병렬 장착** 가능. 컨벤션 검사 후 아키텍처 심층 리뷰를 추가로 수행 |
| `absolute_naming_protocol` | 네이밍 헌법 (파일명, DTO 접미사) | Phase 2의 상위 호환. 파일명 규칙은 이 스킬을 참조 |
| `typescript_core` | TS strict mode, pnpm, Biome 강제 | Phase 1의 상위 호환. 세부 타입 규칙은 이 스킬을 참조 |
| `ddd_architecture` | 계층 분리, SRP 강제 | Phase 3의 상위 호환. 아키텍처 판단 기준은 이 스킬을 참조 |

> [!TIP]
> 이 스킬은 **팀 컨벤션의 빠른 체크리스트**로 기능합니다. 깊은 아키텍처 분석이 필요하면 `ruthless_reviewer`와 `ddd_architecture`를 함께 장착하십시오.
