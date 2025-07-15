# 프로젝트 폴더 구조 명세서

## 🏗️ 전체 구조 개요

```
src/
├── __tests__/              # 테스트 파일
├── app/                    # 애플리케이션 전역 설정
├── assets/                 # 정적 리소스
├── constants/              # 상수 정의
├── features/               # 비즈니스 로직 (Feature-based)
├── pages/                  # 페이지 컴포넌트
├── shared/                 # 공통 유틸리티 및 UI
└── styles/                 # 전역 스타일
```

## 📁 폴더별 상세 명세

### 1. `__tests__/` - 테스트 파일
```
__tests__/
├── features/
│   └── problemSet/
│       └── utils/
│           └── convertTier.test.ts    # 티어 변환 유틸리티 테스트
├── setup/
│   └── setupTests.ts                  # 테스트 환경 설정
└── utils/
    └── formatDate.test.ts             # 날짜 포맷 유틸리티 테스트
```

**포함해야 할 내용:**
- 각 비즈니스 로직에 대한 단위 테스트
- 유틸리티 함수 테스트
- 컴포넌트 테스트
- 테스트 환경 설정 파일

### 2. `app/` - 애플리케이션 전역 설정
```
app/
├── main.tsx                    # 애플리케이션 엔트리 포인트
├── App.tsx                     # 루트 컴포넌트
├── providers/                  # 전역 Provider
│   ├── AuthContext.tsx         # 인증 상태 관리
│   └── QueryProvider.tsx       # React Query 설정
└── routes/                     # 라우팅 설정
    ├── Router.tsx              # 라우터 구성
    └── AuthProtectedRoute.tsx  # 인증 보호 라우트
```

**포함해야 할 내용:**
- 애플리케이션 진입점
- 전역 Provider 설정
- 라우팅 구성
- 인증 로직
- 전역 상태 관리 설정

### 3. `assets/` - 정적 리소스
```
assets/
├── *.svg                      # SVG 아이콘들
├── *.png                      # 이미지 파일들
└── defaultProfileImage.png    # 기본 프로필 이미지
```

**포함해야 할 내용:**
- 아이콘 (SVG 권장)
- 이미지 파일
- 로고 및 브랜딩 자산
- 기본 이미지들

### 4. `constants/` - 상수 정의
```
constants/
├── algorithmCategoriesMapping.ts  # 알고리즘 카테고리 매핑
├── algorithmnCategories.ts        # 알고리즘 카테고리 목록
├── apiConfig.ts                   # API 설정
└── queryKeys.ts                   # React Query 키
```

**포함해야 할 내용:**
- API 엔드포인트 상수
- 비즈니스 로직 상수
- 설정 값들
- React Query 키 정의

### 5. `features/` - 비즈니스 로직 (Feature-based 구조)
```
features/
├── alarm/                     # 알람 기능
│   ├── api/                   # API 통신
│   ├── components/            # 컴포넌트
│   ├── hooks/                 # 커스텀 훅
│   ├── types/                 # 타입 정의
│   └── utils/                 # 유틸리티
├── auth/                      # 인증 기능
├── chatbot/                   # 챗봇 기능
├── comment/                   # 댓글 기능
├── like/                      # 좋아요 기능
├── post/                      # 게시글 기능
├── problemSet/                # 문제 세트 기능
├── session/                   # 세션 관리
├── survey/                    # 설문 기능
└── user/                      # 사용자 관리
```

**각 feature 폴더는 다음 구조를 가져야 함:**
- `api/` - API 호출 함수들
- `components/` - 해당 기능 전용 컴포넌트
- `hooks/` - 커스텀 훅 (React Query 등)
- `types/` - 타입 정의
- `utils/` - 유틸리티 함수 (필요시)

### 6. `pages/` - 페이지 컴포넌트
```
pages/
├── AlarmListPage/             # 알람 목록 페이지
├── ChattingPage/              # 채팅 페이지
├── CreateChatbotPage/         # 챗봇 생성 페이지
├── CreatePostPage/            # 게시글 작성 페이지
├── EditPostPage/              # 게시글 수정 페이지
├── FirstLoginPage/            # 최초 로그인 페이지
├── KakaoCallbackPage/         # 카카오 콜백 페이지
├── LoginPage/                 # 로그인 페이지
├── MainPage/                  # 메인 페이지
├── MyPage/                    # 마이페이지
├── MyPostsPage/               # 내 게시글 페이지
├── PostDetailPage/            # 게시글 상세 페이지
├── PostsPage/                 # 게시글 목록 페이지
├── ProblemListPage/           # 문제 목록 페이지
├── ProblemSolutionPage/       # 문제 해설 페이지
├── SessionPage/               # 세션 페이지
└── SurveyPage/                # 설문 페이지
```

**각 페이지 폴더 구조:**
- `index.tsx` - 페이지 컴포넌트
- `components/` - 페이지별 전용 컴포넌트 (필요시)

### 7. `shared/` - 공통 유틸리티 및 UI
```
shared/
├── hooks/                     # 공통 커스텀 훅
│   ├── useAlgorithmDropdown.ts
│   ├── useFileInput.ts
│   ├── useInfiniteScroll.ts
│   ├── useInput.ts
│   ├── useModal.ts
│   └── useSubmitButton.ts
├── layout/                    # 레이아웃 컴포넌트
│   ├── AppLayout.tsx
│   ├── BottomNav.tsx
│   ├── Header.tsx
│   └── PageHeader.tsx
├── lib/                       # 라이브러리 설정
│   └── axios.ts
├── types/                     # 공통 타입
│   └── ApiResponse.ts
├── ui/                        # 공통 UI 컴포넌트
│   ├── AlgorithmDropdown/
│   ├── Button/
│   ├── Calendar/
│   ├── Card/
│   ├── CategoryBox/
│   ├── ConfirmModal/
│   ├── DeleteComfirmModal/
│   ├── EditIcon/
│   ├── FloatingButton/
│   ├── Helpertext/
│   ├── Input/
│   ├── SearchInput/
│   └── Spinner/
└── utils/                     # 공통 유틸리티
    ├── GoogleAnalytics.tsx
    ├── converter/
    ├── doMappingCategories.ts
    ├── formatDate.ts
    ├── getTierColor.ts
    ├── getTierRank.ts
    └── validation/
```

**포함해야 할 내용:**
- 재사용 가능한 UI 컴포넌트
- 공통 훅
- 유틸리티 함수
- 라이브러리 설정
- 전역 타입 정의

### 8. `styles/` - 전역 스타일
```
styles/
├── index.css                  # 메인 스타일 파일
├── global.css                 # 전역 스타일
└── font.css                   # 폰트 정의
```

**포함해야 할 내용:**
- 전역 CSS 설정
- 폰트 정의
- CSS 변수
- 기본 스타일 리셋

## 🎯 핵심 설계 원칙

### 1. Feature-based 구조
- 각 비즈니스 기능을 독립적인 폴더로 분리
- 기능별로 관련된 파일들을 한 곳에 모음
- 코드 응집도 향상 및 유지보수성 증대

### 2. 계층별 분리
- `api/` - 데이터 통신 계층
- `components/` - 프레젠테이션 계층
- `hooks/` - 비즈니스 로직 계층
- `types/` - 타입 정의
- `utils/` - 유틸리티 함수

### 3. 공통 요소 분리
- `shared/` 폴더에 재사용 가능한 요소들 집중
- UI 컴포넌트, 훅, 유틸리티 함수 등을 중앙 집중화

### 4. 명확한 네이밍
- 폴더명과 파일명이 의도를 명확히 표현
- 일관된 네이밍 컨벤션 적용

## 📋 파일 네이밍 규칙

### 컴포넌트 파일
- PascalCase 사용: `ComponentName.tsx`
- 폴더 내 index.tsx 사용 권장

### 훅 파일
- camelCase + use 접두사: `useCustomHook.ts`

### 유틸리티 파일
- camelCase 사용: `utilityFunction.ts`

### 타입 파일
- camelCase 사용: `typeName.ts`

### 테스트 파일
- `.test.ts` 또는 `.spec.ts` 접미사 사용

## 🔧 유지보수 가이드

### 새로운 기능 추가 시
1. `features/` 폴더에 새로운 기능 폴더 생성
2. 필요에 따라 api, components, hooks, types 하위 폴더 생성
3. 공통으로 사용될 수 있는 요소는 `shared/` 폴더로 이동

### 페이지 추가 시
1. `pages/` 폴더에 새로운 페이지 폴더 생성
2. `app/routes/Router.tsx`에 라우트 추가
3. 필요한 경우 `constants/queryKeys.ts`에 쿼리 키 추가

### 공통 컴포넌트 추가 시
1. `shared/ui/` 폴더에 컴포넌트 폴더 생성
2. 재사용성을 고려한 props 설계
3. 적절한 타입 정의 및 문서화

이 구조는 확장성과 유지보수성을 고려하여 설계되었으며, 팀 개발 환경에서 효율적인 협업을 지원합니다.