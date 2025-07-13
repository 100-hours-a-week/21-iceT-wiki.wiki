# 프로젝트 코드 스타일 가이드

## 개요

이 프로젝트는 TypeScript와 React를 기반으로 하며, 일관된 코드 품질과 스타일을 유지하기 위해 ESLint와 Prettier를 사용합니다. 개발 환경은 브라우저와 Node.js를 모두 지원하며, 최신 ES2021 문법을 사용합니다.

## 기본 설정

### 개발 환경
- **언어**: TypeScript, JavaScript
- **프레임워크**: React  
- **린터**: ESLint
- **포맷터**: Prettier
- **지원 환경**: Browser, Node.js, ES2021

### 확장 설정
프로젝트는 ESLint 기본 권장 규칙, React 권장 규칙, TypeScript 권장 규칙, 그리고 Prettier 통합 설정을 확장합니다.

## 주요 코딩 규칙

### (1) 함수 작성 스타일
프로젝트에서는 함수 선언문보다는 **함수 표현식**을 사용하는 것을 원칙으로 합니다. 콜백 함수를 작성할 때는 화살표 함수를 선호하며, 화살표 함수의 전후에는 반드시 공백을 넣어야 합니다.

```javascript
// 권장
const handleClick = () => {
  // 코드
};

// 비권장  
function handleClick() {
  // 코드
}
```

### (2) 코드 포맷팅 원칙
- **동등성 검사**는 반드시 엄격한 비교 연산자(`===`, `!==`)를 사용해야 하며, 쉼표는 항상 줄의 마지막에 위치해야 합니다. 
- 연속된 빈 줄은 최대 1줄까지만 허용되며, 파일 끝에는 빈 줄을 남기지 않습니다.

객체를 작성할 때는 중괄호 안쪽에 공백을 넣어 가독성을 높입니다. **return 문 앞에는 항상 빈 줄**을 넣어 함수의 반환 부분을 명확히 구분합니다.

### (3) React 개발 규칙
- 최신 React 버전을 사용하므로 **React를 명시적으로 import할 필요가 없습니다**. 

- HTML 태그나 React 컴포넌트에서 자식 요소가 없는 경우에는 반드시 자체 닫힘 태그를 사용해야 합니다.

```jsx
// 권장
<input type="text" />
<MyComponent />

// 비권장
<input type="text"></input>
<MyComponent></MyComponent>
```

### (4) TypeScript 타입 정의 규칙
- **인터페이스 이름은 반드시 'I' 접두사**를 붙이고 StrictPascalCase 형식을 따라야 합니다. 모든 타입 관련 이름들도 StrictPascalCase를 사용합니다.

```typescript
// 권장
interface IUser {
  name: string;
  age: number;
}

type UserStatus = 'active' | 'inactive';
```

## Prettier 포맷팅 설정

### 주요 포맷팅 규칙
- **줄 길이**: 최대 100자
- **들여쓰기**: 2칸 공백
- **따옴표**: 일반 문자열은 작은따옴표, JSX에서는 큰따옴표
- **세미콜론**: 필수
- **후행 쉼표**: ES5 스타일 (`{ a: 1, b: 2, }`)
- **화살표 함수**: 매개변수가 하나일 때 괄호 생략

이러한 설정을 통해 코드의 일관성을 유지하고, 개발자 간의 스타일 차이를 최소화합니다.

## 개발 환경 설정

### (1) 프로젝트 설치
필수 패키지들은 이미 package.json에 정의되어 있으므로, 프로젝트를 클론한 후 다음 명령어만 실행하면 됩니다:

```bash
npm install
```

### (2) VSCode 확장 프로그램 (❗필수)
개발 환경을 위해 다음 VSCode 확장 프로그램들을 설치해야 합니다:

1. **ESLint** (`ms-vscode.vscode-eslint`)
   - 코드 작성 중 실시간으로 린팅 오류를 표시
   - 자동 수정 기능 제공

2. **Prettier - Code formatter** (`esbenp.prettier-vscode`)
   - 저장 시 자동 코드 포맷팅
   - 일관된 코드 스타일 적용

파일 저장 시 Prettier 포맷이 자동으로 적용되는지 확인해주시고, 그렇지 않다면 설정해주세요 ☺️ 

### (3) 사용 가능한 npm 스크립트
프로젝트에서 제공하는 주요 스크립트들입니다:

- `npm run dev` - 개발 서버 실행 (Vite)
- `npm run build` - 프로덕션 빌드
- `npm run lint` - ESLint 검사 실행
- `npm run preview` - 빌드된 파일 미리보기
- `npm run test` - Vitest 테스트 실행
- `npm run analyze` - 번들 크기 분석 (웹 시각화)

## 협업 가이드라인

### 커밋 전 체크리스트
1. `npm run lint` 실행하여 린팅 오류 확인
2. `npm run format:check` 실행하여 포맷팅 확인
3. TypeScript 타입 오류 해결 (any type 지양해주세요!)

### 주의사항
- **ESLint와 Prettier의 충돌을 방지**하기 위해 `eslint-config-prettier`를 사용합니다. 새로운 규칙을 추가할 때는 사전 논의를 거쳐야 합니다.
- 모든 코드는 정해진 규칙을 통과해야 합니다.
