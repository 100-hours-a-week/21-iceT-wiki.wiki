# 3단계 - 테크 스펙 - 인증

<aside>

액세스 토큰, 리프레쉬 토큰: **HTTP only 쿠키에 저장**

</aside>

# **배경 (Background)**

- **프로젝트 목표 (Objective):** 토큰을 안전하게 관리하고 제어한다.
- **특이사항**
    - 카카오 로그인 UI로 이동은 프론트에서 담당한다.
    - 로그인 완료 후 백엔드에서 HttpOnly 쿠키로 액세스 토큰, 리프레쉬 토큰을 저장한다.
    - 액세스 토큰 만료 시, 401에러가 발생하면 리프레쉬하는 API를 호출한다.
        - axios response interceptor를 사용한다.
    - 환경 변수: `VITE_REDIRECT_URL` , `VITE_KAKAO_CLIENT_ID`
    

---

# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

- 공식 로그인
- 카카오 소셜 로그인 외 다른 OAuth

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:** React (v19) + Vite
- **상태 관리 (State Management):** Zustand - Boilerplate가 적고 Context API 대비 성능 이점, 낮은 러닝커브
- **UI 컴포넌트:** 재사용 가능한 컴포넌트 구축
- **스타일링:** tailwind CSS
- **데이터 페칭(Data Fetching):** React Query - 캐싱, 재시도, 상태 관리 용이성

## **주요 페이지 / 컴포넌트 구조**

> **페이지 (Pages):**
> 

- `/`:  로그인 페이지
    - **주요 기능**: 카카오 소셜 로그인
    - **사용 컴포넌트**:
        - `LoginCard` (로고, 슬로건, 카카오 로그인하기 버튼을 담은 카드 컴포넌트 )
    - **일반 사용자 라우팅**: `/` → (사용자가 ‘카카오 로그인하기’ 클릭 시) → [https://kauth.kakao.com/oauth/authorize?client_id=xxx&redirect_uri=https://your.com/callback&response_type=code](https://kauth.kakao.com/oauth/authorize?client_id=xxx&redirect_uri=https://your.com/callback&response_type=code) → (사용자 입력 완료) → [`/oauth/kakao/callback`](http://localhost:3000/oauth/kakao/callback)
    - **출제자 라우팅:** `/` → (사용자가 ‘카카오 로그인하기’ 클릭 시) → /[https://kauth.kakao.com/oauth/authorize?client_id=xxx&redirect_uri=https://your.com/callback&response_type=code](https://kauth.kakao.com/oauth/authorize?client_id=xxx&redirect_uri=https://your.com/callback&response_type=code) → (사용자 입력 완료) → [`/oauth/kakao/callback`](http://localhost:3000/oauth/kakao/callback)
- `/oauth/kakao/callback` : 인가 코드를 받아 백엔드에 전송하기 위한 리다이렉트 url이자 로딩 페이지
    - 주요 기능: 해당 페이지 접속 시 백엔드에 인가 코드 전송, 사용자에게는 로딩 중임이 보여짐
    - 사용 컴포넌트:
        - `Loading` (스피너, 로그인 중임을 나타내는 메시지를 담은 컴포넌트)
    - 라우팅: `/oauth/kakao/callback` → (인가 코드 백엔드 전송, 백엔드에서 로그인 성공) → 최초 로그인일 경우 `/complete-profile` 로 이동, 최초로그인이 아닌 일반 사용자는 `/home` 으로 이동, 출제자의 경우 `/home-admin` 으로 이동
- `/complete-profile` : 최초 로그인 사용자가 접속하는 페이지
    - **주요 기능**: 최초 사용자를 위한 추가 정보 입력
    - **사용 컴포넌트**:
        - `FormCard` (프로필 이미지, 닉네임, 상태 메시지를 입력 받기 위한 폼 컴포넌트)
    - **라우팅**: `/complete-profile` → (사용자가 올바른 추가 정보 입력 후 가입하기 클릭 시) → `/home`

> **주요 컴포넌트 (Components):**
> 

- `LoginCard`: 로고 및 서비스 설명, 카카오 로그인 UI로 이동하기 위한 버튼이 있는 컴포넌트
    - **개요 (Overview)**
        - **역할**: 서비스의 정체성(로고, 슬로건)을 나타내며, 버튼 클릭 시 카카오 로그인 UI로 이동시킴
    - **내부 상태 & 이벤트**
        - `onClick` 이벤트 발생 : 카카오 로그인 UI로 라우팅
    - **사용 예시 (Usage) // 스타일 미포함**
        
        ```tsx
        import Logo from 'assets/logo.png';
        import axios from 'axios';
        import { useNavigate } from 'react-router-dom';
        
        const LoginCard = () => {
        
          const navigate = useNavigate();
        
          const loginHandler = () => {
            const link = `https://kauth.kakao.com/oauth/authorize?redirect_uri=${import.meta.env.VITE_REDIRECT_URL}&client_id=${import.meta.env.VITE_KAKAO_CLIENT_ID}&response_type=code`;
            window.location.href = link;
          };
        
          return (
            <LoginDiv>
              <img src={Logo} width={150} height={150} />
              <Title>Click Clean</Title>
              <Description>
                당신을 위한 코딩 교육 플랫폼
              </Description>
              <button onClick={loginHandler}>
                <p>카카오 로그인</p>
              </button>
            </LoginDiv>
          );
        };
        
        export default LoginCard;
        ```
        
        카카오 클라이언트 ID와 Redirect uri는 .env 파일에 관리한다.
        
        vite 환경에서 해당 변수를 불러오기 위해 `VITE_REDIRECT_URL = 12345678` 를 .env 파일에 입력, .gitignore에 .env 파일을 등록한다.
        

## **상태 관리 전략 (State Management Strategy)**

- **Global State (Context)**
    - `AuthContext` : 사용자의 인증 여부를 관리하는 context
        1. `isAuthenticated` : 로그인 여부를 전역적으로 관리하기 위한 상태 변수
            
            ```jsx
             const [isAuthenticated, setIsAuthenticated] = useState<boolean>(false);
            ```
            
            ```jsx
            // ProtectedRoute.tsx
            
            export const ProtectedRoute = () => {
              const { isAuthenticated, loading } = useAuth();
            
              if (loading) {
                return <Spinner text="로그인 시도 중..." />;
              }
            
              // 로그인되지 않은 경우 로그인 페이지로 리다이렉트
              if (!isAuthenticated) {
                return <Navigate to="/" />;
              }
            
              return <Outlet />;
            };
            ```
            
            - isAuthenticated 값이 false이면 메인페이지로 이동한다.
        2. `loginUserContext` 
            
            ```jsx
            // 로그인 상태 저장
              const loginUserContext = () => {
                localStorage.setItem('koco_auth_flag', 'true');
                setIsAuthenticated(true);
              };
            ```
            
            - 로그인 여부를 로컬스토리지에 저장 (새로고침 시 유지 및 자동 로그인 위함)
            - `isAuthenticated`  true로 설정
        3. `logoutUserContext` 
            
            ```jsx
            // 로그아웃 상태 저장
              const logoutUserContext = () => {
                try {
                  localStorage.removeItem('koco_auth_flag');
                  setIsAuthenticated(false);
                } catch (error) {
                  console.error('로그아웃 실패', error);
                }
              };
            ```
            
            - 로그인 여부 로컬스토리지로부터 삭제
            - `isAuthenticated` false로 설정
        4. `loading` 
            
            ```jsx
             const [loading, setLoading] = useState(true);
            ```
            
            - 로그인 처리중일 경우 스피너 컴포넌트를 보여주기 위해 사용되는 상태
    

## **API 연동 (API Integration)**

- **호출할 백엔드 API 목록:** (백엔드 Tech Spec 참조)
    - `로그인` POST) `/api/v1/auth/callback?code={authorization_code}`
    - `로그아웃` POST) `api/v1/auth/logout`
    - `토큰 재발급` POST) `api/v1/auth-refresh`
    - `사용자 추가 정보 등록` POST) `api/v1/users/me`
- API 호출 처리
    - **axios response interceptor** : 401 에러 코드 발생 시 토큰 재발급  api 호출해 액세스 토큰 재발급, 이후 다시 요청하도록 처리한다.

## **라우팅 (Routing)**

- `react-router-dom` 라이브러리 사용

## 토큰 관리 로직

- **axios instance**
    
    ```jsx
    const axiosInstance = axios.create({
      baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:8080',
      timeout: 10000,
      withCredentials: true
    });
    ```
    
    - 배포 환경에서 `VITE_API_BASE_URL` 을 설정한 경우 해당 경로를 baseURL로 사용
    - 쿠키 전송을 위해 `withCredentials : true` 설정
    - 해당 인스턴스를 모든 api 요청에 재사용한다.
- **토큰 갱신 함수**
    
    ```jsx
    // 토큰 갱신 함수
    const refreshToken = async () => {
      try {
        const response = await axiosInstance.post('/api/backend/v1/auth/refresh');
    
        return response.status === 200;
      } catch {
        localStorage.removeItem('koco_auth_flag');
    
        return false;
      }
    ```
    
    - 토큰 갱신 실패 시 유저의 로그인 여부 삭제
- **response interceptor**
    
    ```jsx
    // 응답 인터셉터
    axiosInstance.interceptors.response.use(
      response => response,
      async error => {
        const originalRequest = error.config;
    
        // 401 (인증 실패) 처리
        if (error.response?.status === 401 && !originalRequest._retry) {
          originalRequest._retry = true;
    
          try {
            const success = await refreshToken();
    
            if (success) {
              return axiosInstance(originalRequest);
            } else {
              // 토큰 갱신 실패 시 로그인 페이지로
              window.location.href = '/';
    
              return Promise.reject(error);
            }
          } catch (refreshError) {
            window.location.href = '/';
    
            return Promise.reject(refreshError);
          }
        }
    
        // 500 에러 처리
        if (error.response?.status === 500) {
          return Promise.reject(error);
        }
    
        // 네트워크 에러 처리
        if (error.message === 'Network Error') {
          alert('네트워크 연결을 확인해주세요.');
    
          return Promise.reject(error);
        }
    
        // 기타 에러 처리
        return Promise.reject(error);
      }
    );
    ```
    
    - 401 에러 발생 시 토큰 리프레쉬가 필요한 것으로 판단, `refreshToken()` 호출
        - 갱신 실패 시 로그인 페이지 이동하고 요청 중단
    - 500 에러 발생 시 요청 중단
    - 기타 에러 처리

## **폼 처리 및 유효성 검증 (Forms & Validation)**

- 유효성 검증 로직
    - **클라이언트 측**:
        - 제출 시(`loginHandler`) 폼 전역의 모든 필드에 대한 **동시 검증**이 이뤄짐.
    - **서버 측**(백엔드)에서도 별도 검증 로직 존재:
        - 클라이언트에서 중복 확인 버튼 클릭 시 닉네임 중복 여부 백엔드에서 검증
        - **프론트엔드 처리**: 중복 확인 결과를 받아서 helpertext 표시. 중복된 닉네임일 경우 “중복된 닉네임입니다.”, 사용가능한 닉네임일 경우 “사용가능한 닉네임입니다.”
- 백엔드 API 명세에 따른 필드별 유효성 규칙(필수 여부, 형식, 길이 등) 적용.
    - 닉네임 유효성: 필수, 띄어쓰기 불가, 최소 2자, 최대 15글자 이내
    - 상태메세지 유효성: 선택, 띄어쓰기 가능, 최대 50자 이내
    - 프로필 이미지 유효성: 선택, 업로드 가능한 최대 용량은 5MB 이내로 제한, .jpg, .jpeg, .png 파일만 업로드 가능
- 오류 발생 시 해당 입력 필드 하단에 helpertext 표시

---

# **함께 논의하고 싶은 내용 (Open Questions)**

- 프로필 정보 등록 시, S3 이미지 업로드 주체에 관한 논의

---

# **용어 정의**

- Redirect uri : 카카오 소셜 로그인에서 사용자가 로그인 완료 후 다시 돌아오는 uri. 카카오 개발자 센터에서 등록할 수 있다.
- 인가 코드 : 로그인 완료 후 Redirect url로 이동하며, 인가코드가 쿼리 파라미터로 내려오며, 해당 코드를 백엔드에 전송하면 백엔드 측에서 액세스 토큰과 리프레쉬 토큰을 발급한다. 액세스 토큰을 기반으로 유저 정보를 얻어온다.