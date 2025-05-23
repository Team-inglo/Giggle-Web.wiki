# 테스트 가이드라인 📋

> Giggle Web 프로젝트의 테스트 작성 및 관리를 위한 종합 가이드

## 목차

- [테스트 환경 및 도구](#테스트-환경-및-도구)
- [프로젝트 테스트 구조](#프로젝트-테스트-구조)
- [디렉토리 및 파일 규칙](#디렉토리-및-파일-규칙)
- [테스트 작성 규칙](#테스트-작성-규칙)
- [테스트 유형별 가이드라인](#테스트-유형별-가이드라인)
- [공통 테스트 유틸리티](#공통-테스트-유틸리티)
- [Mock 가이드라인](#mock-가이드라인)
- [커버리지 기준](#커버리지-기준)
- [PR 및 협업 규칙](#pr-및-협업-규칙)
- [디버깅 및 문제해결](#디버깅-및-문제해결)
- [성능 및 접근성 테스트](#성능-및-접근성-테스트)
- [CI/CD 연동](#cicd-연동)
- [참고 자료](#참고-자료)

---

## 테스트 환경 및 도구

### 📦 사용 중인 도구

- **테스트 러너**: Vitest
- **React 테스트**: React Testing Library
- **모킹**: Vitest의 내장 모킹 기능
- **타입 지원**: TypeScript
- **환경**: jsdom

### 🚀 설치 및 실행

```bash
# 패키지 설치
pnpm add -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom

# 테스트 실행
pnpm test              # 모든 테스트 실행
pnpm test --watch      # 감시 모드
pnpm test:coverage     # 커버리지 포함
pnpm test TalentCard   # 특정 테스트만 실행
```

---

## 프로젝트 테스트 구조

```
src/
├── components/
│   ├── TalentCard/
│   │   ├── TalentCard.tsx
│   │   ├── TalentCard.test.tsx        # 컴포넌트 테스트
│   │   └── index.ts
│   └── common/
│       └── Button/
│           ├── Button.tsx
│           ├── Button.test.tsx
│           └── Button.stories.tsx     # Storybook (선택사항)
├── hooks/
│   ├── useTalentSearch.ts
│   └── useTalentSearch.test.ts        # 커스텀 훅 테스트
├── utils/
│   ├── formatters.ts
│   └── formatters.test.ts             # 유틸리티 테스트
├── api/
│   ├── talent.ts
│   └── talent.test.ts                 # API 함수 테스트
└── __tests__/
    ├── setup.ts                       # 테스트 환경 설정
    ├── utils/                         # 테스트 유틸리티
    └── mocks/                         # 공통 모킹
```

---

## 디렉토리 및 파일 규칙

### 📁 파일 위치 규칙

1. **컴포넌트 테스트**: 컴포넌트와 같은 디렉토리에 `ComponentName.test.tsx`
2. **훅 테스트**: 훅과 같은 디렉토리에 `useHookName.test.ts`
3. **유틸리티 테스트**: 유틸리티와 같은 디렉토리에 `utilityName.test.ts`
4. **통합 테스트**: `src/__tests__/integration/`
5. **E2E 테스트**: `e2e/` (프로젝트 루트)

### 📝 파일 네이밍 컨벤션

- **테스트 파일**: `*.test.tsx` 또는 `*.test.ts`
- **테스트 유틸**: `*.util.ts` 또는 `test-utils.ts`
- **모킹 파일**: `*.mock.ts`

---

## 테스트 작성 규칙

### 🎯 기본 원칙

#### 1. **사용자 관점에서 테스트 작성**

```tsx
// ❌ 잘못된 예시 - 구현 세부사항 테스트
expect(component.state.isVisible).toBe(true);

// ✅ 올바른 예시 - 사용자가 보는 것 테스트
expect(screen.getByText('인재 검색 결과')).toBeInTheDocument();
```

#### 2. **AAA 패턴 (Arrange, Act, Assert)**

```tsx
describe('TalentCard', () => {
  it('스크랩 버튼을 클릭하면 스크랩 수가 증가해야 한다', async () => {
    // Arrange - 테스트 데이터 준비
    const mockTalent = createMockTalent({ scrapCount: 5 });
    const user = userEvent.setup();

    // Act - 사용자 행동 실행
    render(<TalentCard talent={mockTalent} />);
    await user.click(screen.getByRole('button', { name: '스크랩' }));

    // Assert - 결과 검증
    expect(screen.getByText('6')).toBeInTheDocument();
  });
});
```

#### 3. **설명적인 테스트 이름**

```tsx
// ❌ 잘못된 예시
it('should work', () => {});

// ✅ 올바른 예시
it('비자 필터를 선택하면 해당 비자를 가진 인재만 표시되어야 한다', () => {});
it('한국어 능력이 설정되지 않은 경우 "정보 없음"을 표시해야 한다', () => {});
```

### 🛠 권장 함수 및 패턴

#### 1. **React Testing Library 우선 사용**

```tsx
// ✅ 권장: 역할과 접근 가능한 이름으로 찾기
screen.getByRole('button', { name: '인재 검색' });
screen.getByLabelText('한국어 능력 선택');

// ✅ 권장: 사용자가 보는 텍스트로 찾기
screen.getByText('검색 결과 15명');

// ⚠️ 주의: 데이터 속성은 최후 수단
screen.getByTestId('talent-card-1');
```

#### 2. **비동기 작업 처리**

```tsx
// ✅ 권장: waitFor 사용
await waitFor(() => {
  expect(screen.getByText('검색 완료')).toBeInTheDocument();
});

// ✅ 권장: findBy 사용 (자동으로 대기)
const searchResult = await screen.findByText('검색 결과');
expect(searchResult).toBeInTheDocument();
```

#### 3. **사용자 이벤트 시뮬레이션**

```tsx
import userEvent from '@testing-library/user-event';

const user = userEvent.setup();

// 클릭
await user.click(button);

// 텍스트 입력
await user.type(input, '검색어');

// 선택 박스
await user.selectOptions(select, '한국어 능력');

// 키보드 이벤트
await user.keyboard('{Enter}');
```

### 📋 테스트 예시 템플릿

#### 컴포넌트 테스트 기본 템플릿

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { TalentCard } from './TalentCard';
import { createMockTalent } from '@/__tests__/mocks/talent';

describe('TalentCard', () => {
  const defaultProps = {
    talent: createMockTalent(),
    onScrap: vi.fn(),
    onContact: vi.fn(),
  };

  beforeEach(() => {
    vi.clearAllMocks();
  });

  describe('렌더링', () => {
    it('인재 기본 정보가 표시되어야 한다', () => {
      render(<TalentCard {...defaultProps} />);

      expect(screen.getByText(defaultProps.talent.name)).toBeInTheDocument();
      expect(
        screen.getByText(defaultProps.talent.nationality),
      ).toBeInTheDocument();
    });

    it('자기소개가 길면 말줄임표를 표시해야 한다', () => {
      const longIntroTalent = createMockTalent({
        selfIntroTitle: 'Very long introduction that should be truncated...',
      });

      render(<TalentCard talent={longIntroTalent} />);

      const intro = screen.getByText(/Very long introduction/);
      expect(intro).toHaveClass('line-clamp-1');
    });
  });

  describe('상호작용', () => {
    it('스크랩 버튼을 클릭하면 onScrap이 호출되어야 한다', async () => {
      const user = userEvent.setup();
      render(<TalentCard {...defaultProps} />);

      await user.click(screen.getByRole('button', { name: '스크랩' }));

      expect(defaultProps.onScrap).toHaveBeenCalledWith(defaultProps.talent.id);
    });
  });

  describe('조건부 렌더링', () => {
    it('비자 정보가 없으면 "정보 없음"을 표시해야 한다', () => {
      const noVisaTalent = createMockTalent({ visa: null });
      render(<TalentCard talent={noVisaTalent} />);

      expect(screen.getByText('정보 없음')).toBeInTheDocument();
    });
  });
});
```

---

## 테스트 유형별 가이드라인

### 🧩 컴포넌트 테스트

- **목적**: UI 컴포넌트의 렌더링과 사용자 상호작용 검증
- **포함 사항**: props 전달, 이벤트 핸들링, 조건부 렌더링
- **제외 사항**: 복잡한 비즈니스 로직, 외부 API 호출

### 🎣 커스텀 훅 테스트

```tsx
import { renderHook, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { useTalentSearch } from './useTalentSearch';

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
  );
};

describe('useTalentSearch', () => {
  it('검색 조건이 변경되면 새로운 검색을 실행해야 한다', async () => {
    const { result, rerender } = renderHook(
      ({ filters }) => useTalentSearch(filters),
      {
        wrapper: createWrapper(),
        initialProps: { filters: { visa: ['D-2'] } },
      },
    );

    // 초기 검색 완료 대기
    await waitFor(() => expect(result.current.isSuccess).toBe(true));

    // 필터 변경
    rerender({ filters: { visa: ['F-4'] } });

    // 새로운 검색 실행 확인
    expect(result.current.isFetching).toBe(true);
  });
});
```

### 🔧 유틸리티 함수 테스트

```tsx
import { formatKoreanLevel, validateVisa } from './formatters';

describe('formatKoreanLevel', () => {
  it('TOPIK 레벨을 올바른 한국어 능력 단계로 변환해야 한다', () => {
    expect(formatKoreanLevel('topik', 1)).toBe('간단한 해석 가능');
    expect(formatKoreanLevel('topik', 6)).toBe('원어민 수준');
  });

  it('지원하지 않는 시험 타입은 에러를 던져야 한다', () => {
    expect(() => formatKoreanLevel('unknown', 1)).toThrow();
  });
});
```

---

## 공통 테스트 유틸리티

프로젝트에서 재사용 가능한 테스트 유틸리티를 만들어 두면 테스트 작성이 훨씬 쉬워집니다.

### 📁 `src/__tests__/utils/test-utils.tsx`

```tsx
import React from 'react';
import { render, RenderOptions } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { BrowserRouter } from 'react-router-dom';

// 모든 Provider를 포함한 테스트 래퍼
const AllTheProviders = ({ children }: { children: React.ReactNode }) => {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false },
    },
  });

  return (
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>{children}</BrowserRouter>
    </QueryClientProvider>
  );
};

// 커스텀 render 함수
const customRender = (
  ui: React.ReactElement,
  options?: Omit<RenderOptions, 'wrapper'>,
) => render(ui, { wrapper: AllTheProviders, ...options });

// 모든 RTL exports를 re-export하고 customRender를 render로 override
export * from '@testing-library/react';
export { customRender as render };
```

### 📁 `src/__tests__/mocks/talent.ts`

```ts
import type { Talent } from '@/types/talent';

export const createMockTalent = (overrides: Partial<Talent> = {}): Talent => ({
  id: 1,
  name: '한은서',
  selfIntroTitle: 'Passionate about learning & growing in a new environment!',
  selfIntroContent: '안녕하세요...',
  nationality: '스웨덴',
  major: '경영학',
  visa: 'D-2',
  scrapCount: 15,
  profileImage: '/profile.jpg',
  koreanLevel: {
    type: 'topik',
    level: 4,
  },
  desiredIndustries: ['IT', '제조업'],
  ...overrides,
});

export const createMockTalentList = (count: number = 5): Talent[] =>
  Array.from({ length: count }, (_, index) =>
    createMockTalent({ id: index + 1, name: `인재${index + 1}` }),
  );
```

### 📁 `src/__tests__/utils/api-mocks.ts`

```ts
import { vi } from 'vitest';

// API 함수들에 대한 모킹 헬퍼
export const mockApiSuccess = <T>(data: T) => {
  return vi.fn().mockResolvedValue({ data });
};

export const mockApiError = (message: string = 'API Error') => {
  return vi.fn().mockRejectedValue(new Error(message));
};

// 특정 API 함수 모킹
export const mockTalentSearchApi = (talents: any[]) =>
  mockApiSuccess({
    talents,
    totalCount: talents.length,
    hasNextPage: false,
  });
```

---

## Mock 가이드라인

### 🎭 모킹 전략

#### 1. **외부 라이브러리 모킹**

```tsx
// React Router 모킹
vi.mock('react-router-dom', async () => {
  const actual = await vi.importActual('react-router-dom');
  return {
    ...actual,
    useNavigate: () => vi.fn(),
    useParams: () => ({ id: '1' }),
  };
});

// API 모킹
vi.mock('@/api/talent', () => ({
  searchTalents: vi.fn(),
  getTalentDetail: vi.fn(),
}));
```

#### 2. **컴포넌트 모킹**

```tsx
// 복잡한 자식 컴포넌트 모킹
vi.mock('@/components/TalentFilter', () => ({
  TalentFilter: ({ onFilterChange }: any) => (
    <div data-testid="talent-filter">
      <button onClick={() => onFilterChange({ visa: ['D-2'] })}>
        필터 적용
      </button>
    </div>
  ),
}));
```

#### 3. **전역 객체 모킹**

```tsx
// localStorage 모킹
const mockLocalStorage = {
  getItem: vi.fn(),
  setItem: vi.fn(),
  removeItem: vi.fn(),
  clear: vi.fn(),
};
Object.defineProperty(window, 'localStorage', {
  value: mockLocalStorage,
});

// window.location 모킹
delete (window as any).location;
window.location = { href: 'http://localhost:3000' } as any;
```

---

## 커버리지 기준

### 📊 목표 커버리지

- **전체 프로젝트**: 80% 이상
- **신규 기능**: 90% 이상
- **중요한 비즈니스 로직**: 95% 이상
- **유틸리티 함수**: 95% 이상

### 📈 커버리지 확인

```bash
# 커버리지 리포트 생성
pnpm test:coverage

# 브라우저에서 상세 리포트 확인
open coverage/index.html
```

### 🎯 커버리지 설정 (vite.config.ts)

```typescript
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'clover', 'json'],
      thresholds: {
        global: {
          branches: 80,
          functions: 80,
          lines: 80,
          statements: 80,
        },
      },
      exclude: [
        'src/**/*.test.{ts,tsx}',
        'src/**/*.stories.{ts,tsx}',
        'src/types/**',
        'src/__tests__/**',
      ],
    },
  },
});
```

---

## PR 및 협업 규칙

### 🔍 PR 체크리스트

#### 코드 작성자

- [ ] 새로운 기능에 대한 테스트 작성 완료
- [ ] 기존 테스트가 모두 통과하는지 확인
- [ ] 커버리지 기준을 만족하는지 확인
- [ ] 테스트 코드에 적절한 주석과 설명 추가

#### 리뷰어

- [ ] 테스트가 실제 사용자 시나리오를 반영하는지 확인
- [ ] Edge case가 적절히 테스트되었는지 확인
- [ ] 모킹이 적절하게 사용되었는지 확인
- [ ] 테스트 이름이 명확하고 이해하기 쉬운지 확인

### 🚫 머지 차단 조건

- 테스트 실패
- 커버리지 기준 미달
- 린트 에러 존재

### 💬 리뷰 템플릿

```markdown
## 테스트 리뷰 포인트

### ✅ 잘된 점

- 사용자 시나리오를 잘 반영한 테스트
- 명확한 테스트 이름과 구조

### 💡 개선 제안

- [ ] Edge case 추가 필요: null/undefined 값 처리
- [ ] 테스트 이름을 더 구체적으로 작성해주세요
- [ ] 모킹 범위를 줄여서 더 실제에 가까운 테스트로 개선

### ❓ 질문

- 이 로직에서 발생할 수 있는 다른 예외 상황은 없을까요?
```

---

## 디버깅 및 문제해결

### 🐛 자주 발생하는 문제와 해결책

#### 1. **act() 경고**

```tsx
// ❌ 문제: act() 경고 발생
fireEvent.click(button);

// ✅ 해결: userEvent 사용
const user = userEvent.setup();
await user.click(button);
```

#### 2. **비동기 작업 타이밍 이슈**

```tsx
// ❌ 문제: 너무 빠른 assertions
render(<AsyncComponent />);
expect(screen.getByText('로딩 완료')).toBeInTheDocument();

// ✅ 해결: 적절한 대기
render(<AsyncComponent />);
await screen.findByText('로딩 완료');
```

#### 3. **메모리 누수**

```tsx
// ✅ 각 테스트 후 정리
afterEach(() => {
  vi.clearAllMocks();
  cleanup();
});
```

### 🔧 디버깅 도구

#### 1. **screen.debug() 활용**

```tsx
it('디버깅 예시', () => {
  render(<Component />);

  // 현재 DOM 상태 출력
  screen.debug();

  // 특정 요소만 출력
  screen.debug(screen.getByRole('button'));
});
```

#### 2. **logRoles 활용**

```tsx
import { logRoles } from '@testing-library/react';

it('역할 확인', () => {
  const { container } = render(<Component />);
  logRoles(container);
});
```

#### 3. **Vitest UI 사용**

```bash
# 브라우저에서 테스트 실행 및 디버깅
pnpm test:ui
```

---

## 성능 및 접근성 테스트

### ⚡ 성능 테스트

```tsx
import { render } from '@testing-library/react';
import { TalentList } from './TalentList';

describe('TalentList 성능', () => {
  it('많은 수의 인재 목록을 빠르게 렌더링해야 한다', () => {
    const start = performance.now();

    const largeTalentList = createMockTalentList(1000);
    render(<TalentList talents={largeTalentList} />);

    const end = performance.now();
    expect(end - start).toBeLessThan(100); // 100ms 이내
  });
});
```

### ♿ 접근성 테스트

```tsx
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

describe('TalentCard 접근성', () => {
  it('접근성 위반이 없어야 한다', async () => {
    const { container } = render(<TalentCard talent={mockTalent} />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });
});
```

---

## CI/CD 연동

### 🚀 GitHub Actions 설정 예시 (task/363-테스트-도입 브랜치에 업로드 되었습니다)

#### `.github/workflows/test.yml`

```yaml
name: Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install pnpm
        run: npm install -g pnpm

      - name: Install dependencies
        run: pnpm install

      - name: Run tests
        run: pnpm test:coverage

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage/clover.xml
```

### 📊 커버리지 배지 추가

```markdown
<!-- README.md에 추가 -->

[![Tests](https://github.com/Team-inglo/Giggle-Web/actions/workflows/test.yml/badge.svg)](https://github.com/Team-inglo/Giggle-Web/actions/workflows/test.yml)
[![Coverage Status](https://codecov.io/gh/Team-inglo/Giggle-Web/branch/main/graph/badge.svg)](https://codecov.io/gh/Team-inglo/Giggle-Web)
```

### 🎯 Codecov 연동 설정 (완료)

#### 1. Codecov 계정 설정 (완료)

1. [Codecov](https://codecov.io) 방문
2. GitHub 계정으로 로그인
3. `Team-inglo/Giggle-Web` 리포지토리 추가

#### 2. GitHub Repository Secrets 설정 (완료)

```bash
# GitHub Repository → Settings → Secrets and variables → Actions
CODECOV_TOKEN=your_codecov_token_here
```

#### 3. 뱃지 활성화 (메인 브랜치 merge 후)

```markdown
[![Tests](https://github.com/Team-inglo/Giggle-Web/actions/workflows/test.yml/badge.svg)](https://github.com/Team-inglo/Giggle-Web/actions/workflows/test.yml)
[![Coverage Status](https://codecov.io/gh/Team-inglo/Giggle-Web/branch/main/graph/badge.svg)](https://codecov.io/gh/Team-inglo/Giggle-Web)
```

#### 4. 커버리지 업로드 확인

- GitHub Actions에서 커버리지 업로드 성공 확인
- Codecov 대시보드에서 리포트 확인

---

## 참고 자료

### 📚 공식 문서

- [Vitest 공식 문서](https://vitest.dev/)
- [React Testing Library 가이드](https://testing-library.com/docs/react-testing-library/intro/)
- [Testing Library 베스트 프랙티스](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library)

### 🎓 학습 자료

- [Kent C. Dodds - Testing JavaScript](https://testingjavascript.com/)
- [React Testing Library 한국어 가이드](https://testing-library.com/docs/react-testing-library/cheatsheet/)
- [Vitest와 React Testing Library 실습](https://github.com/vitest-dev/vitest/tree/main/examples/react-testing-lib)

### 🔧 도구 및 확장

- [Testing Library ESLint Plugin](https://github.com/testing-library/eslint-plugin-testing-library)
- [Testing Library Jest-DOM](https://github.com/testing-library/jest-dom)
- [MSW (Mock Service Worker)](https://mswjs.io/) - API 모킹

### 📖 추천 읽을거리

- [테스트 주도 개발 (TDD) 가이드](https://kentcdodds.com/blog/how-to-know-what-to-test)
- [React 컴포넌트 테스트 전략](https://kentcdodds.com/blog/how-to-test-custom-react-hooks)
- [효과적인 모킹 전략](https://kentcdodds.com/blog/the-merits-of-mocking)

---

## 📝 문서 업데이트

이 문서는 살아있는 문서입니다. 프로젝트의 성장과 함께 지속적으로 업데이트해주세요.

**마지막 업데이트**: 2025년 5월
**다음 리뷰 예정일**: -

---

💡 **팁**: 이 가이드라인에 대한 질문이나 개선 사항이 있다면 언제든 팀에 공유해주세요!
