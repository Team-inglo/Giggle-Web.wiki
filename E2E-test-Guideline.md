# 🎭 E2E 테스트 가이드 (Playwright)

## 📋 개요

Giggle Web 프로젝트는 유닛 테스트(Vitest + RTL)와 E2E 테스트(Playwright)의 완전한 테스트 환경을 구축했습니다.

### 🎯 테스트 전략

```
📊 테스트 피라미드
        /     \
       /  E2E  \     ← 실제 사용자 시나리오 (Playwright)
      /_________\
     /Integration\    ← API 통합 테스트
    /_____________\
   /   Unit Tests  \  ← 컴포넌트/함수 테스트 (Vitest + RTL)
  /_________________\
```

---

## 🛠️ E2E 테스트 설정

### 📦 설치된 도구

- @playwright/test - E2E 테스트 프레임워크
- Chromium, Firefox, Safari 브라우저 지원
- 모바일 기기 에뮬레이션 지원

### 📁 프로젝트 구조

```
e2e/
├── example.spec.ts        # 기본 E2E 테스트 예시
├── talent-search.spec.ts  # 인재 검색 기능 E2E 테스트
├── screenshots/           # 브라우저별 스크린샷 (자동 생성)
└── ...

playwright.config.ts      # Playwright 설정 파일
playwright-report/         # 테스트 결과 리포트 (자동 생성)
```

---

## ⚡ 실행 명령어

### 🎭 기본 명령어

```bash
# 모든 E2E 테스트 실행
pnpm e2e

# UI 모드로 실행 (브라우저에서 시각적으로 확인)
pnpm e2e:ui

# 브라우저를 띄운 상태로 실행 (디버깅용)
pnpm e2e:headed

# 디버그 모드로 실행
pnpm e2e:debug

# 테스트 결과 리포트 보기
pnpm e2e:report

# Playwright 브라우저 재설치
pnpm e2e:install
```

### 🎯 특정 조건으로 실행

```bash
# 특정 브라우저에서만 실행
pnpm e2e --project=chromium
pnpm e2e --project=firefox
pnpm e2e --project=webkit

# 특정 테스트 파일만 실행
pnpm e2e e2e/talent-search.spec.ts

# 특정 테스트만 실행 (grep)
pnpm e2e --grep "검색"

# 모바일 뷰포트로 실행
pnpm e2e --project="Mobile Chrome"
```

---

## 📝 E2E 테스트 작성 가이드

### 🎯 테스트 작성 원칙

1. 사용자 시나리오 중심: 실제 사용자가 하는 행동을 모방
2. 독립적인 테스트: 각 테스트는 서로 영향을 주지 않아야 함
3. 안정적인 선택자: `data-testid` 사용 권장
4. 명확한 설명: Given-When-Then 패턴 사용

### 📋 기본 테스트 템플릿

```typescript
import { test, expect } from '@playwright/test';

test.describe('기능명 E2E 테스트', () => {
  test.beforeEach(async ({ page }) => {
    // 매 테스트마다 초기 설정
    await page.goto('/');
  });

  test('사용자는 [구체적인 행동]을 할 수 있어야 한다', async ({ page }) => {
    // Given: 초기 상태 설정
    await page.goto('/target-page');

    // When: 사용자 행동
    await page.locator('[data-testid="target-element"]').click();

    // Then: 결과 검증
    await expect(page.locator('[data-testid="result"]')).toBeVisible();
  });
});
```

### 🎭 주요 Playwright API

```typescript
// 페이지 이동
await page.goto('/path');

// 요소 선택 및 상호작용
await page.locator('[data-testid="button"]').click();
await page.fill('[data-testid="input"]', 'text');
await page.selectOption('[data-testid="select"]', 'value');

// 대기
await page.waitForLoadState('networkidle');
await page.waitForSelector('[data-testid="element"]');

// 검증
await expect(page).toHaveTitle(/Title/);
await expect(page).toHaveURL(/.*\/path/);
await expect(page.locator('[data-testid="element"]')).toBeVisible();
await expect(page.locator('[data-testid="element"]')).toContainText('text');

// 스크린샷
await page.screenshot({ path: 'screenshot.png' });
```

---

## 🎯 QA 시나리오별 테스트 예시

### 1. 🔍 인재 검색 기능

```typescript
test('키워드 검색 → 필터 적용 → 상세 조회 플로우', async ({ page }) => {
  // 검색 페이지 이동
  await page.goto('/talent-search');

  // 키워드 검색
  await page.fill('[data-testid="search-input"]', 'React Developer');
  await page.click('[data-testid="search-button"]');

  // 필터 적용
  await page.click('[data-testid="skill-filter"]');
  await page.click('[data-testid="skill-react"]');
  await page.click('[data-testid="apply-filters"]');

  // 첫 번째 결과 클릭
  await page.click('[data-testid="talent-card"]:first-child');

  // 상세 페이지 확인
  await expect(page).toHaveURL(/.*\/talent\/\d+/);
  await expect(page.locator('[data-testid="talent-profile"]')).toBeVisible();
});
```

### 2. 📱 반응형 테스트

```typescript
test('모바일에서 인재 검색이 정상 작동해야 한다', async ({ page }) => {
  await page.setViewportSize({ width: 375, height: 667 });
  await page.goto('/talent-search');

  // 모바일 네비게이션 확인
  await expect(page.locator('[data-testid="mobile-menu"]')).toBeVisible();

  // 검색 기능 테스트
  await page.fill('[data-testid="search-input"]', 'Designer');
  await page.click('[data-testid="search-button"]');

  await expect(page.locator('[data-testid="search-results"]')).toBeVisible();
});
```

### 3. 🌐 다중 브라우저 테스트

```typescript
test('모든 브라우저에서 동일하게 작동해야 한다', async ({
  page,
  browserName,
}) => {
  await page.goto('/talent-search');

  // 기본 기능 테스트
  await page.fill('[data-testid="search-input"]', 'Full Stack');
  await page.click('[data-testid="search-button"]');

  // 브라우저별 스크린샷 저장
  await page.screenshot({
    path: `e2e/screenshots/search-${browserName}.png`,
    fullPage: true,
  });

  await expect(page.locator('[data-testid="search-results"]')).toBeVisible();
});
```

---

## 🚀 CI/CD 통합

### 📊 GitHub Actions 워크플로우

E2E 테스트는 다음 조건에서 자동 실행됩니다:

- Pull Request 생성/업데이트 시
- main 브랜치에 push 시
- 매일 밤 12시 (scheduled)

### 📸 실패 시 자동 수집 자료

- 스크린샷: 실패한 테스트의 마지막 상태
- 비디오: 전체 테스트 실행 과정
- 트레이스: 상세한 실행 로그
- 리포트: HTML 형태의 종합 보고서

---

## 🔧 트러블슈팅

### ❗ 일반적인 문제들

#### 1. 테스트가 느려요

```bash
# 병렬 실행 늘리기
pnpm e2e --workers=4

# 특정 브라우저만 실행
pnpm e2e --project=chromium
```

#### 2. 요소를 찾을 수 없어요

```typescript
// 대기 시간 늘리기
await page.locator('[data-testid="element"]', { timeout: 10000 }).click();

// 네트워크 대기
await page.waitForLoadState('networkidle');
```

#### 3. 로컬에서는 되는데 CI에서 실패해요

```typescript
// CI 환경 감지
if (process.env.CI) {
  await page.waitForTimeout(2000); // CI에서만 추가 대기
}
```

### 🐛 디버깅 팁

```bash
# 디버그 모드로 실행 (단계별 실행)
pnpm e2e:debug

# 브라우저를 띄운 상태로 실행
pnpm e2e:headed

# 특정 테스트만 디버그
pnpm e2e:debug e2e/talent-search.spec.ts
```

---

## 📈 모니터링 및 분석

### 📊 테스트 리포트 활용

1. 성공률 추적: 매주 E2E 테스트 성공률 모니터링
2. 실행 시간 분석: 느린 테스트 식별 및 최적화
3. 브라우저별 결과: 특정 브라우저에서만 발생하는 문제 파악

### 🎯 성능 메트릭

```typescript
// 페이지 로드 시간 측정
test('페이지 로드 성능', async ({ page }) => {
  const startTime = Date.now();
  await page.goto('/talent-search');
  const loadTime = Date.now() - startTime;

  expect(loadTime).toBeLessThan(3000); // 3초 이내
});
```

---

## 🤝 팀 가이드라인

### ✅ E2E 테스트 작성 시 체크리스트

- [ ] `data-testid` 속성 사용
- [ ] 명확한 테스트 이름 작성
- [ ] Given-When-Then 구조 준수
- [ ] 독립적인 테스트 작성
- [ ] 적절한 대기 시간 설정
- [ ] 실패 시 디버깅 정보 확보

### 🎯 언제 E2E 테스트를 작성하나요?

작성 우선순위:

1. 핵심 사용자 플로우 (로그인, 검색, 결제 등)
2. 크로스 브라우저 이슈 가능성이 높은 기능
3. 복잡한 상호작용이 있는 페이지
4. 회귀 버그가 자주 발생하는 영역

작성하지 않는 경우:

- 이미 유닛 테스트로 충분히 커버된 단순 로직
- 자주 변경되는 UI 디테일
- 외부 의존성이 너무 많은 기능

---

## 📚 추가 학습 자료

- [Playwright 공식 문서](https://playwright.dev/)
- [Best Practices](https://playwright.dev/docs/best-practices)
- [Debugging](https://playwright.dev/docs/debug)
- [CI/CD Integration](https://playwright.dev/docs/ci)

---

## 🎉 마무리

**Happy Testing! 🎭✨**
