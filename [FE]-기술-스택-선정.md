
# 0. 들어가기 전 - Koco 서비스 요약

- AI 해설집/모의 면접 챗봇 서비스/커뮤니티 서비스를 제공하는 알고리즘 교육 플랫폼
- 카카오테크 부트캠프 교육생을 대상으로 하고 있기 때문에 실 사용자가 매 기수 별로(6개월 단위) 150명 이내일 것으로 예측
- 코딩테스트 시간에 트래픽이 몰릴 것으로 예상

# 1. 메인 (라이브러리, 프레임워크)

## 1-1. React (v19)

### React 선택 이유

- 재사용이 수월한 컴포넌트 기반 구조
- 가상 돔을 사용한 빠른 렌더링, 직접 DOM 조작을 피하여 렌더링 성능 향상
- 활발한 커뮤니티 및 사용

### 다른 프레임워크/라이브러리와의 비교 (Vue, Angular)

| 항목 | **React** | **Vue.js** | **Angular** |
| --- | --- | --- | --- |
| **철학** | 라이브러리 | 프레임워크 지향적 라이브러리 | 완전한 프레임워크 |
| **언어** | JSX (JavaScript + XML) | HTML + JS | TypeScript 기반 |
| **컴포넌트 구조** | 함수형 + Hooks (혹은 클래스) | 템플릿 중심 | 데코레이터 + 클래스 |
| **러닝 커브** | 익숙 | 사용 경험은 없으나 낮을 것으로 판단 (직관적 템플릿) | 사용 경험은 없으나 프레임워크이기 때문에 높을 것으로 판단 |
| **생태계** | 매우 크고 활발함 | 작은 편 | 기업 중심, 안정적이지만 다소 무거움 |
| **유연성** | 높음 (원하는 구조로 자유롭게 설계 가능) | 높음 | 낮음 (Angular 방식 따라야 함) |
| **성능** | 빠름 (Virtual DOM) | 빠름 (Virtual DOM) | 상대적으로 무거움 (양방향 바인딩 등) |

먼저 Angular의 경우 React, Vue에 비해 상대적으로 러닝커브가 높아 2주 만에 MVP를 개발해야 하는 상황에서 적절하지 않다고 판단했다.

Vue의 경우에는 가상 돔과 같이 React와 유사한 기능을 제공하지만 생태계와 안정성 측면에서 따져 보았을 때 React가 더 우수하다고 판단하였다.

### Next.js와의 비교

먼저 Next.js는 React 기반의 프레임워크로, 기존의 React에서 강력한 사전 렌더링 전략, 이미지 최적화 기능 내장 등을 지원한다. 따라서 프로젝트를 기획하며 Next.js에 대해 공부하고 있었고 v13부터 공개된 서버 컴포넌트에 경이를 느껴 해당 프레임워크로 개발하고자 하였다. 그러나 결론적으로 프로젝트 성격 상 Next.js는 오버엔지니어링이라고 생각되었다. 따라서, **Next.js의 장점들을 React에서도 최대한 구현해보는 방향으로 설계**하고자 한다.

**[Next.js의 특징]**

1. 화면이 사용자에게 보여지기까지의 시간(FCP) 단축 → 사용자 경험 향상
2. (서버 컴포넌트 RSC) TTI 단축 → 사용자 경험 향상
3. SEO 유리
4. 이미지 최적화 기능 내장 (next/image)

**[React에서의 설계 전략]**

- **FCP 단축**
    - 스켈레톤 UI 적용
    - 주요 폰트, 이미지에 `preload` 설정으로 초기 렌더링 가속
- **TTI (상호작용 시작 시간) 단축**
    - `React.lazy()` 및 `Suspense`를 활용해 코드 스플리팅하여 **초기 번들 크기를 최소화**하고, 사용자 입력 대응 속도(TTI)를 개선
    - 필요한 경우 JS 번들을 preload
- **이미지 최적화**
    - vite 플러그인 `vite-imagetools`를 활용해 **이미지 리사이징**, **WebP 변환** 등 사전 처리
    - `React.lazy()` 기반 **지연 로딩** 적용 가능 (초기 로딩 시 보여지는 이미지만 먼저 로딩하므로 FCP 개선)

→ 위의 전략들을 기반으로 초기 로딩 속도를 단축할 예정이며 **React 19 버전**을 사용한다.

(SEO의 경우, Koco 서비스는 150명 내외의 카테부 유저들을 대상으로 하는 폐쇄적인 서비스이기에 중요하지 않다고 판단)

## 1-2. Vite (v6.3.1)

CRA가 아닌 Vite를 사용하는 이유는 아래와 같다.

1. Vite는 CRA와 달리 `Rollup 기반 최적화`로 빌드 속도가 매우 빠르다.
2. CRA는 웹팩 기반으로 코드를 하나의 파일로 묶어 번들링 후 실행하여 매우 느린 반면, Vite는 ESM으로 개발 서버에서 바로 모듈을 불러와 실행, 따라서 개발 속도가 빠르다.
3. 다양한 플러그인으로 React 어플리케이션 최적화 유용하다.
    - vite-plugin-chunk-split : 번들 분리로 초기 로딩 속도 향상
    - vite-imagetools : 이미지 최적화

## 1-3. TypeScript (v5.3.3, LTS)

타입스크립트는 자바스크립트의 슈퍼셋 언어로, 정적 타이핑을 제공해 오류를 체크하기 편리하고, 유지보수에 좋다.

또한 부가적이지만 IDE 자동완성이 가능해 편리하다.

React 19 버전과 ESLint (typescript-eslint)와 호환되는지 여부를 중점적으로 확인한 결과, 가장 안정적이고 react 19 기능들의 타입을 제공하는 v5.3.3으로 선택한다.

## 1-4. Npm (v9.5.0)

npm은 node.js의 공식 패키지 매니저로, 패키지를 설치/업데이트 하며 버전과 의존성을 관리한다.

npm, pnpm, yarn 등의 패키지 매니저가 있지만 npm을 선택한 이유는 아래와 같다.

- 설치, 별도 설정 불필요
- 타 의존성과의 호환성 가장 좋음
- 러닝커브 낮음

## 1-5. Axios (v1.8.4)

Axios는 자바스크립트용 비동기 통신 라이브러리다.

기존의 fetch 대신 Axios 라이브러리를 사용하는 이유는 아래와 같다.

- 직렬화/역직렬화 자동 처리
- 인터셉터 기능 → 토큰 기반 인증 시 유용
- 직관적인 API 호출 메소드

## 1-6. storybook (v8)

Storybook은 UI의 독립적인 개발과 테스트, 문서화를 용이하게 하는 라이브러리다.  사용하는 이유는 아래와 같다.

- 개별 UI 컴포넌트를 독립적으로 개발 후 다양한 상태를 테스트 가능 → 개발 생산성 향상
- 피그마 상에서는 와이어프레임이 그려져 있는 상태로, 구체적인 색깔, 이벤트 등에 따른 스타일 변경 등은 아직 논의가 필요하다. 따라서 storybook을 통해 테스트하여 피드백을 빠르게 반영한다.
- 웹 접근성 준수 여부 모니터링
- 문서화 용이

이에 따라 설치되어야 할 의존성은 아래와 같다.

| 의존성 | 사용 이유 |
| --- | --- |
| @storybook/react-vite | react, vite 환경에서 storybook을 사용하기 위함 |
| @storybook/addon-essentials | 문서화 위함 |
| @storybook/addon-a11y | 접근성 준수 여부 확인 |
| @storybook/addon-interactions | play() 통해 테스트, 디버그 용 |

## 1-7. tanstack/react-query (v5)

react-query의 사용 이유는 아래와 같다.

- `useInfiniteQuery` 사용해 스크롤시 자동 패칭 용이 (무한스크롤)
- 새로고침하지 않고 최신 데이터 반영을 위한 refetch 용이 (`invalidateQueries()`, `refetchOnWindowFocus` , `refetchInterval`등)
- 쿼리 키 기반으로 쿼리 클라이언트 내 전역 접근 가능
- 캐싱을 통한 서버 트래픽 감소 (`staleTime` , `cacheTime`)

## 1-8. Zustand

클라이언트 사이드 데이터들을 전역적으로 관리하기 위해 해당 라이브러리를 사용한다.

Zustand는 다른 라이브러리와 달리 아래와 같은 차별점이 있다.

- **정확한 구독 기반으로 렌더링 (최적화)**
    - 지정한 값이 바뀌었을때만 구독자들이 렌더링 → 불필요한 렌더링을 피한다.
    
    | 항목 | 기본 구독 범위 | 최적화 난이도 | 설명 |
    | --- | --- | --- | --- |
    | **Redux Toolkit** | 넓음 (state 단위) | 높음 | `useSelector` 로 최적화를 위한 분리 필요 |
    | **Recoil** | atom 단위로 가능 | 중간 | selector 조합 필요 |
    | **Zustand** | 선택한 값 | 쉬움 | `useStore((s) => s.count)`처럼 추적 |
- 비동기 로직 쉽게 처리 (redux의 경우 복잡한 구조 필요)
- 낮은 러닝 커브
    - 자바스크립트 객체 형식으로 직관적

## 1-9. eslint (v8.57.1)


# 2. 스타일링 도구

| 도구 | 방식 | 런타임 비용 | 생산성 | 커스터마이징 | 실무 활용 |
| --- | --- | --- | --- | --- | --- |
| CSS | 전통 | 없음 | 낮음 | 자유도 높음 | 낮음 |
| SCSS | 전처리 | 없음 | 중간 | 매우 유연 | 중 |
| styled-components | CSS-in-JS | **있음** | 높음 | 좋음 | 높음 |
| Emotion | CSS-in-JS | 있음 | 높음 | 좋음 | 높음 |
| Tailwind | 유틸리티 | 없음 | **매우 높음** | 커스터마이징 어려움 | 높음 |
| Vanilla Extract | 컴파일 | 없음 | 중간 | 안전하고 빠름 | 증가 중 |

**서비스 내 고려할 사항**

- 디자인 시스템 구축, Storybook을 사용한 문서화 및 UI 테스트 필요성
- 모바일 기반 서비스
- 재사용을 위한 컴포넌트화 필요 (반복되는 UI 많음)
- 2주 간의 MVP 개발

**결론 ⇒  `Tailwind css`**

- 토큰 기반 디자인 시스템 구축 편리
- 모바일, 반응형 대응 간편
- 런타임 비용 없음 (css-in-js의 경우 존재)
- 원자 클래스 기반으로, 스타일 충돌이 없음
- 컴포넌트 내에서 빠르게 스타일 작성 가능

# 3. 상태 관리

### 3-1. 기본적으로 **서버로부터 받는 데이터**는 `react-query`를 통해 관리

- react-query의 useQuery를 공통 훅으로 감싸서 리턴하는 패턴을 사용하면 어디서나 불러올 수 있어, 전역적으로 접근할 수 있다.
    
    ```jsx
    import { useQuery } from '@tanstack/react-query';
    import { fetchUser } from '../api/user';
    
    export const useUser = () => {
      return useQuery({
        queryKey: ['user'],
        queryFn: fetchUser,
        staleTime: 1000 * 60 * 5, // 5분 캐시
      });
    };
    
    ```
    
    ```jsx
    // ex) Header.tsx
    import { useUser } from '../hooks/useUser';
    
    export const Header = () => {
      const { data: user } = useUser(); // useQuery로 감싸 리턴한 커스텀훅
      return <div>안녕하세요, {user?.name}님</div>;
    };
    
    // ex) MyPage.tsx
    import { useUser } from '../hooks/useUser';
    
    export const MyPage = () => {
      const { data: user } = useUser();
      return <p>이메일: {user?.email}</p>;
    };
    
    ```
    
- react-query 내 다양한 옵션을 사용할 수 있다. (캐싱, 패치 주기 관리 등)

### 3-2. **클라이언트 상의 데이터**를 전역적으로 접근해야 할 경우, 상황에 따라 context API/전역 상태 라이브러리를 사용

- **데이터가 단방향 흐름(부모→자식)으로 단순하다면** **context API**를 사용한다.
    - context API는 데이터가 변경될 경우 Provider에 묶인 컴포넌트들을 원하지 않아도 모두 리렌더링하기 때문에 성능 상 비효율적이므로, 최적화에 유의한다.
    - 라이트/다크 모드 전환 등에 사용된다.
- **데이터 업데이트 로직이 있으며, 그 구조가 복잡하다면** **전역 상태 라이브러리**를 사용한다.
    - 전역 상태 라이브러리는 구독한 컴포넌트만 데이터에 접근하므로 성능 상 이점이 있다.
    - 기본적인 클라이언트 사이드 데이터 공유 등에 사용한다.

### 3-3. 전역 상태 라이브러리는 `Zustand` 를 사용

# 4. 코드 컨벤션

## 4-1. Eslint 설정

**1. VS Code ESLint extension 설치**

[https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

**2. eslint 관련 패키지 설치**

```
npm install -D eslint eslint-plugin-react @typescript-eslint/eslint-plugin @typescript-eslint/parser

```

**3. `eslintrc.json`**

```jsx
{
	"root": true,
	"env": {
		"browser": true,
		"es2021": true,
		"node": true
	},
	"extends": [
		"eslint:recommended",
		"plugin:react/recommended",
		"plugin:@typescript-eslint/recommended"
	],
	"overrides": [],
	"parser": "@typescript-eslint/parser",
	"parserOptions": {
		"ecmaVersion": "latest",
		"sourceType": "module"
	},
	"plugins": [
		"react",
		"@typescript-eslint"
	],
	"rules": {
		"eqeqeq": [
			"error",
			"always"
		],
		"indent": [
			"error",
			2
		],
		"quotes": [
			"error",
			"single"
		],
		"semi": [
			"error",
			"always"
		],
		"func-style": [
			"error",
			"expression"
		],
		"prefer-arrow-callback": [
			"error"
		],
		"arrow-spacing": [
			"error",
			{
				"before": true,
				"after": true
			}
		],
		"comma-style": [
			"error",
			"last"
		],
		"comma-dangle": [
			"error",
			"never"
		],
		"jsx-quotes": [
			"error",
			"prefer-double"
		],
		"max-len": [
			"error",
			{
				"code": 150,
				"ignoreComments": true,
				"ignoreTrailingComments": true,
				"ignoreUrls": true,
				"ignoreRegExpLiterals": true
			}
		],
		"no-multiple-empty-lines": [
			"error",
			{
				"max": 1,
				"maxEOF": 0
			}
		],
		"no-multi-spaces": [
			"error"
		],
		"@typescript-eslint/space-infix-ops": [
			"error"
		],
		"@typescript-eslint/object-curly-spacing": [
			"error",
			"always"
		],
		"key-spacing": [
			"error"
		],
		"react/react-in-jsx-scope": "off",
		"react/self-closing-comp": [
			"error",
			{
				"component": true,
				"html": true
			}
		],
		"@typescript-eslint/naming-convention": [
			"error",
			{
				"selector": "interface",
				"format": [
					"StrictPascalCase"
				],
				"prefix": [
					"I"
				]
			},
			{
				"selector": "typeLike",
				"format": [
					"StrictPascalCase"
				]
			}
		],
		"@typescript-eslint/no-empty-interface": "off",
		"@typescript-eslint/ban-types": "off",
		"keyword-spacing": "error",
		"space-before-blocks": "error",
		"newline-before-return": "error"
	}
}

```

- 기본 설정
    - **ESLint 환경**: 브라우저, Node.js, ES2021 지원
    - **파서**: `@typescript-eslint/parser`
    - **플러그인**: `react`, `@typescript-eslint`
    - **extends**: 기본 추천 규칙 + React + TypeScript
- 코드 스타일 규칙 요약
    
    
    | 항목 | 설정 |
    | --- | --- |
    | **=== 사용 필수** | `eqeqeq: 'always'` |
    | **들여쓰기** | 2칸 |
    | **문자열** | `'single'` 따옴표 |
    | **세미콜론** | 항상 붙임 |
    | **함수 스타일** | 함수 표현식만 허용 (`func-style: 'expression'`) |
    | **화살표 함수 콜백 권장** | `prefer-arrow-callback` |
    | **화살표 함수 앞뒤 공백 필수** | `arrow-spacing` |
    | **콤마 스타일** | 줄 끝에 위치 (`comma-style: 'last'`) |
    | **마지막 콤마 없음** | `comma-dangle: 'never'` |
    | **JSX 속성 따옴표** | 더블 쿼트 (`jsx-quotes: 'prefer-double'`) |
    | **최대 줄 길이** | 150자 (`max-len`) |
    | **빈 줄 최대 1줄** | `no-multiple-empty-lines` |
    | **중복 공백 금지** | `no-multi-spaces` |
- typescript 규칙 요약
    
    
    | 항목 | 설정 |
    | --- | --- |
    | **연산자 사이 공백 필수** | `@typescript-eslint/space-infix-ops` |
    | **중괄호 안 공백 필수** | `@typescript-eslint/object-curly-spacing: 'always'` |
    | **인터페이스 네이밍** | `I` 접두사 + `StrictPascalCase` |
    | **type-like 네이밍** | `StrictPascalCase` |
    | **빈 인터페이스 허용** | `@typescript-eslint/no-empty-interface: 'off'` |
    | **금지 타입 허용** | `@typescript-eslint/ban-types: 'off'` |
- react
    
    
    | 항목 | 설정 |
    | --- | --- |
    | **JSX에서 React import 생략 허용** | `react/react-in-jsx-scope: 'off'` |
    | **self-closing 컴포넌트 강제** | `<img />`, `<Button />` 등 |
    | **JSX에서도 들여쓰기, 블록, return 줄바꿈 등 스타일 통일** | `keyword-spacing`, `space-before-blocks`, `newline-before-return` |