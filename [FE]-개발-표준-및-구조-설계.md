<html>
<body>
<!--StartFragment--><h1>폴더구조</h1>
<pre><code>src/
├── api/               # 서버 통신 모듈 (React Query 커스텀 훅들)
│    └── hooks/        # react-query 기반 API 요청 훅 (useUserQuery 등)
│    └── services/     # API 엔드포인트 함수들
│
├── components/        # 재사용 가능한 공통 컴포넌트
│    ├── ui/           # 버튼, 카드, 모달 등 순수 UI 컴포넌트
│    ├── layout/       # Header, Footer, Navbar 등 페이지 레이아웃 컴포넌트
│    └── common/       # 공통(폼, 로딩스피너 등) 컴포넌트
│
├── hooks/             # 커스텀 훅 (React Query 제외한 모든 훅)
│    ├── useToggle.ts
│    ├── useDebounce.ts
│    └── ...
│
├── pages/             # 페이지 단위 컴포넌트
│    ├── Home/
│    ├── About/
│    ├── Products/
│    └── ...
│
├── stores/            # Zustand 전역 상태 관리
│    └── userStore.ts
│    └── modalStore.ts
│
├── styles/            # 공통 스타일 (Tailwind 설정 + Global Style)
│    ├── index.css     # TailwindCSS import (@tailwind base/components/utilities)
│    ├── theme.css     # 커스텀 테마 컬러, 폰트 정의
│    └── reset.css     # (선택) 리셋 스타일
│
├── utils/             # 유틸리티 함수 모음
│    ├── formatDate.ts
│    ├── validateEmail.ts
│    └── ...
│
├── assets/            # 이미지, 폰트 등 정적 파일
│    └── images/
│    └── fonts/
│
├── routes/            # 라우팅 설정
│    └── RootRoutes.tsx  # 루트 라우터 설정
│
├── App.tsx            # 루트 컴포넌트
└── main.tsx           # 엔트리 파일

</code></pre>
<h1>반응형 디자인 지원 전략</h1>
<ul>
<li>모바일 퍼스트인 tailwindcss를 따라 개발, 추후 다양한 기기를 지원할 수 있도록 개발한다.</li>
</ul>
<h1>코드 컨벤션</h1>
<p>Eslint는 코드 품질 및 버그를 검사하고, Prettier는 코드 포맷을 일관적으로 맞추기 위해 사용합니다.</p>
<h2>1. <code>.eslintrc.json</code></h2>
<pre><code class="language-jsx">{
  &quot;root&quot;: true,
  &quot;env&quot;: { &quot;browser&quot;: true, &quot;es2021&quot;: true, &quot;node&quot;: true },

  &quot;extends&quot;: [
    &quot;eslint:recommended&quot;,
    &quot;plugin:react/recommended&quot;,
    &quot;plugin:@typescript-eslint/recommended&quot;,
    &quot;plugin:prettier/recommended&quot;
  ],

  &quot;parser&quot;: &quot;@typescript-eslint/parser&quot;,
  &quot;parserOptions&quot;: { &quot;ecmaVersion&quot;: &quot;latest&quot;, &quot;sourceType&quot;: &quot;module&quot; },

  &quot;plugins&quot;: [
    &quot;react&quot;,
    &quot;@typescript-eslint&quot;,
    &quot;prettier&quot;
  ],

  &quot;rules&quot;: {
    &quot;prettier/prettier&quot;: &quot;error&quot;,  
    &quot;eqeqeq&quot;: [&quot;error&quot;, &quot;always&quot;],
    &quot;func-style&quot;: [&quot;error&quot;, &quot;expression&quot;], 
    &quot;prefer-arrow-callback&quot;: [&quot;error&quot;],    
    &quot;arrow-spacing&quot;: [&quot;error&quot;, { &quot;before&quot;: true, &quot;after&quot;: true }],
    &quot;comma-style&quot;: [&quot;error&quot;, &quot;last&quot;],      
    &quot;no-multiple-empty-lines&quot;: [&quot;error&quot;, { &quot;max&quot;: 1, &quot;maxEOF&quot;: 0 }], 
    &quot;no-multi-spaces&quot;: [&quot;error&quot;],          
    &quot;@typescript-eslint/space-infix-ops&quot;: [&quot;error&quot;], 
    &quot;@typescript-eslint/object-curly-spacing&quot;: [&quot;error&quot;, &quot;always&quot;], 
    &quot;key-spacing&quot;: [&quot;error&quot;],               
    &quot;react/react-in-jsx-scope&quot;: &quot;off&quot;,      
    &quot;react/self-closing-comp&quot;: [&quot;error&quot;, { &quot;component&quot;: true, &quot;html&quot;: true }], 
    &quot;@typescript-eslint/naming-convention&quot;: [
      &quot;error&quot;,
      { &quot;selector&quot;: &quot;interface&quot;, &quot;format&quot;: [&quot;StrictPascalCase&quot;], &quot;prefix&quot;: [&quot;I&quot;] },
      { &quot;selector&quot;: &quot;typeLike&quot;, &quot;format&quot;: [&quot;StrictPascalCase&quot;] }
    ],
    &quot;@typescript-eslint/no-empty-interface&quot;: &quot;off&quot;, 
    &quot;@typescript-eslint/ban-types&quot;: &quot;off&quot;,           
    &quot;keyword-spacing&quot;: &quot;error&quot;,                      
    &quot;space-before-blocks&quot;: &quot;error&quot;,                 
    &quot;newline-before-return&quot;: &quot;error&quot;               
  }
}

</code></pre>

항목 | 설정 | 설명
-- | -- | --
eqeqeq | "always" | 항상 === 또는 !== 사용
func-style | "expression" | 함수 선언 대신 함수 표현식만 허용
prefer-arrow-callback | true | 콜백 함수는 화살표 함수 사용 권장
arrow-spacing | { "before": true, "after": true } | 화살표 함수 => 양쪽에 공백 추가
comma-style | "last" | 콤마는 항상 줄 끝에 작성
no-multiple-empty-lines | { "max": 1, "maxEOF": 0 } | 연속된 빈 줄 1줄 이하 허용, 파일 끝은 0줄
no-multi-spaces | true | 불필요한 여러 공백 금지
@typescript-eslint/space-infix-ops | true | 타입 연산자(`
@typescript-eslint/object-curly-spacing | "always" | 객체 중괄호 내부에 공백 추가
key-spacing | true | 키와 값 사이의 공백 일관성 유지
react/react-in-jsx-scope | "off" | React 17+ 환경: JSX에 React import 생략 허용
react/self-closing-comp | { "component": true, "html": true } | 비어 있는 태그는 셀프 클로징 (<img />) 강제
@typescript-eslint/naming-convention | interface: I + PascalCasetypeLike: PascalCase | 인터페이스는 I 접두사 + PascalCase, 타입도 PascalCase
@typescript-eslint/no-empty-interface | "off" | 빈 인터페이스 허용
@typescript-eslint/ban-types | "off" | object, {} 타입 사용 허용
keyword-spacing | true | 키워드(if, for 등) 뒤에 한 칸 띄움
space-before-blocks | true | 중괄호 블록({) 앞에 공백 추가
newline-before-return | true | return 전에 줄바꿈 추가


<h1>프로젝트 셋팅</h1>
<ul>
<li>react, vite, ts 프로젝트</li>
</ul>
<pre><code class="language-jsx">npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
</code></pre>
<ol start="2">
<li>eslint, prettier 라이브러리 및 vscode 확장 설치</li>
</ol>
<pre><code class="language-jsx">npm i -D \\
  eslint eslint-plugin-react @typescript-eslint/eslint-plugin @typescript-eslint/parser \\
  prettier eslint-plugin-prettier eslint-config-prettier
</code></pre>
<ul>
<li>eslint는 에러</li>
<li>vscode 확장
<ul>
<li><strong>ESLint</strong> - <code>dbaeumer.vscode-eslint</code></li>
<li><strong>Prettier</strong> - <code>esbenp.prettier-vscode</code>
<ul>
<li><code>editor.formatOnSave</code>: true // 저장할 때 자동으로 포맷</li>
<li><code>editor.codeActionsOnSave</code>: <code>{ &quot;source.fixAll.eslint&quot;: true }</code> // 저장할 때 eslint 자동 고침</li>
</ul>
</li>
</ul>
</li>
</ul>
<ol>
<li><code>vite.config.ts</code> , <code>tsconfig.json</code></li>
</ol>
<ul>
<li>절대 경로 설정을 위해 플러그인 설치</li>
</ul>
<pre><code class="language-bash">npm i -D vite-tsconfig-paths
</code></pre>
<pre><code class="language-jsx">//vite.config.ts

import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [react(), tsconfigPaths()],
  server: { port: 5173, open: true }
});

</code></pre>
<pre><code class="language-jsx">// tsconfig.json

{
  &quot;compilerOptions&quot;: {
    &quot;baseUrl&quot;: &quot;.&quot;,          // 현재 프로젝트 루트 기준
    &quot;paths&quot;: {
      &quot;@/*&quot;: [&quot;src/*&quot;]        // &quot;@/components/Button&quot; → &quot;src/components/Button&quot;
    }
  }
}

</code></pre>
<h1>[스타일] taildwind.css 세팅</h1>
<ol>
<li>설치</li>
</ol>
<pre><code class="language-bash">npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
</code></pre>
<ol>
<li>index.css</li>
</ol>
<p><code>src/styles/index.css</code> 파일 생성하고 아래 코드 추가:</p>
<pre><code class="language-css">@import './reset.css';

@tailwind base;
@tailwind components;
@tailwind utilities;
</code></pre>
<ul>
<li><code>base</code>: 기본 reset 스타일</li>
<li><code>components</code>: 버튼 등 컴포넌트 기본 스타일</li>
<li><code>utilities</code>: margin, padding, flex 같은 유틸리티 클래스</li>
</ul>
<p>—&gt; main.tsx에서 index.css 연결</p>
<ol>
<li>tailwind.config.js</li>
</ol>
<pre><code class="language-jsx">
/** @type {import('tailwindcss').Config} */
import { fontFamily } from 'tailwindcss/defaultTheme'

export default {
  content: ['./src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
	    fontFamily: {
        sans: ['Pretendard', ...fontFamily.sans],
      },
      fontSize: {
        'regular-12': ['12px', { lineHeight: '18px', fontWeight: '400' }],
        'regular-14': ['14px', { lineHeight: '20px', fontWeight: '400' }],
        'regular-16': ['16px', { lineHeight: '24px', fontWeight: '400' }],

        'semibold-12': ['12px', { lineHeight: '18px', fontWeight: '600' }],
        'semibold-14': ['14px', { lineHeight: '20px', fontWeight: '600' }],
        'semibold-16': ['16px', { lineHeight: '24px', fontWeight: '600' }],

        'bold-12': ['12px', { lineHeight: '18px', fontWeight: '700' }],
        'bold-14': ['14px', { lineHeight: '20px', fontWeight: '700' }],
        'bold-16': ['16px', { lineHeight: '24px', fontWeight: '700' }]
      },
      colors: {
        background: '#F8F8F8',  // 전체 배경
        surface: '#FFFFFF',     // 카드 배경

        primary: {
          DEFAULT: '#FF993A',   // 메인 주색 (오렌지)
          hover: '#FF8000'      // Primary hover (조금 더 진한 오렌지)
        },

        secondary: {
          DEFAULT: '#3AB0FF',   // 서브 강조색 (파랑) = 버튼 색
          hover: '#3298E6'      // Secondary hover (조금 더 진한 파랑)
        },

        text: {
          primary: '#111827',   // 본문 텍스트 (짙은 회색)
          secondary: '#6B7280', // 서브 텍스트
          disabled: '#9CA3AF',  // 비활성화 텍스트
          helper: '#6B7280',    // Helper 텍스트
          error: '#EF4444'      // 에러 텍스트
        },

        success: {
          DEFAULT: '#22C55E',   // 성공 색
          hover: '#16A34A'
        },
        warning: {
          DEFAULT: '#FACC15',   // 경고 색
          hover: '#EAB308'
        },
        error: {
          DEFAULT: '#EF4444',   // 에러 색
          hover: '#DC2626'
        },

        border: {
          default: '#E5E7EB',   // 기본 테두리
          focused: '#3AB0FF'    // 포커스시 테두리 (secondary 색 사용)
        }
      }
    }
  },
  plugins: []
};

</code></pre>
<ol>
<li>Pretendard 폰트를 사용하기 위해, index.html에서 CDN으로 연결한다.</li>
</ol>
<pre><code class="language-html">&lt;link rel=&quot;stylesheet&quot; href=&quot;&lt;https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/pretendard.css&gt;&quot; /&gt;

</code></pre>
<ol>
<li>reset.css</li>
</ol>
<pre><code class="language-css">/* 기본 박스 사이징 */
*, *::before, *::after {
  box-sizing: border-box;
}

/* 기본 여백 제거 */
html, body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
}

/* 기본 폰트 설정 */
body {
  font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  line-height: 1.5;
  background-color: #ffffff;
  color: #111827; /* Tailwind gray-900 */
}

/* 링크 초기화 */
a {
  color: inherit;
  text-decoration: none;
}

/* 버튼 초기화 */
button {
  background: none;
  border: none;
  padding: 0;
  font: inherit;
  color: inherit;
  cursor: pointer;
}

/* 입력창 초기화 */
input, textarea, select {
  font: inherit;
  color: inherit;
  background: none;
  border: none;
  outline: none;
}

/* 이미지 초기화 */
img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}

/* 리스트 초기화 */
ul, ol {
  list-style: none;
  margin: 0;
  padding: 0;
}

/* 기본 폰트 크기 정리 */
h1, h2, h3, h4, h5, h6, p {
  margin: 0;
  font-weight: normal;
}

/* strong, b 태그 굵기 */
strong, b {
  font-weight: bold;
}

/* 테이블 초기화 */
table {
  border-collapse: collapse;
  border-spacing: 0;
}

</code></pre>
<h1>디자인 시스템</h1>

![image (23)](https://github.com/user-attachments/assets/630ddf54-f263-4b09-a360-20f338bcbede)

<p>피그마에서 정의된 디자인 시스템을 앞서 tailwind.config.js에서 설정하여 사용할 수 있도록 설정하였다.</p>
<p>디자인 시스템의 경우, storybook을 통한 테스트를 활용해 팀원들과 공유해 수정해나갈 예정이다.</p>
<hr>
<h1>[MVP 2주차] storybook 세팅</h1>
<!-- notionvc: fd9aa096-505c-4839-b367-cc5d5d5d72c9 --><!--EndFragment-->
</body>
</html>