# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자가 별도의 회원 가입 과정 없이 소셜 로그인을 통해 빠르게 로그인할 수 있도록 하며, 인증 토큰을 안전하게 저장한다.
    - **핵심 결과 (Key Result) 1:**  카카오 소셜 로그인 연동
    - **핵심 결과 (Key Result) 2:**  XSS, CSRF 공격으로부터 안전하도록 인증 방법 설계
- **문제 정의 (Problem):**
    - **보안** : 액세스 토큰은 탈취당해선 안된다.
- **가설 (Hypothesis): 프론트에서 카카오 로그인 후 리다이렉트 되면서 얻은 인가 코드를 백엔드에 전송하고, 백엔드에서는 인가 코드를 통해 액세스토큰, 리프레쉬 토큰을 발급해 클라이언트의 HttpOnly, Secure, SameSite=”Lax” 속성의 쿠키에 저장한다. 리프레쉬 토큰은 해쉬화해서 DB에 저장하면 안전하게 통신할 수 있을 것이다.**



# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

- 공식 로그인 및 회원가입 대신 소셜로그인 기반으로 인증을 진행한다.



# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:** React (v19) - 렌더링 성능을 향상하고, 지연 로딩 및 preload 위함
- **상태 관리 (State Management):** Zustand - Boilerplate가 적고 Context API 대비 성능 이점, 낮은 러닝커브
- **UI : 카카오 로그인 UI 사용, 리다이렉션 될 페이지 UI 필요**
- **스타일링:** Taildwind CSS
- **로그인 성공 후 유저 데이터 저장:** 전역 상태 관리 라이브러리(Zustand) 통해 저장

## **주요 페이지 / 컴포넌트 구조**

- **페이지 (Pages):**
    - `/`:  로그인 페이지
        - **주요 기능**: 카카오 소셜 로그인
        - **사용 컴포넌트**:
            - `LoginCard` (로고, 슬로건, 카카오 로그인하기 버튼을 담은 카드 컴포넌트 )
        - **일반 사용자 라우팅**: `/` → (사용자가 ‘카카오 로그인하기’ 클릭 시) → `/[kauth.kakao.com/oauth/authorize](https://kauth.kakao.com/oauth/authorize)?client_id=YOUR_REST_API_KEY&redirect_uri=YOUR_REGISTERED_REDIRECT_URI
        &response_type=code` → (사용자 입력 완료) → [`[/oauth/kakao/callback](http://localhost:3000/oauth/kakao/callback)`](http://localhost:3000/oauth/kakao/callback)
        - **출제자 라우팅:** `/` → (사용자가 ‘카카오 로그인하기’ 클릭 시) → `/[kauth.kakao.com/oauth/authorize](https://kauth.kakao.com/oauth/authorize)?client_id=YOUR_REST_API_KEY&redirect_uri=YOUR_REGISTERED_REDIRECT_URI
        &response_type=code` → (사용자 입력 완료) → [`[/oauth/kakao/callback](http://localhost:3000/oauth/kakao/callback)`](http://localhost:3000/oauth/kakao/callback)
    - `/oauth/kakao/callback` : 인가 코드를 받아 백엔드에 전송하기 위한 리다이렉트 url이자 로딩 페이지
        - **주요 기능**: 백엔드에 인가 코드 전송, 사용자에게는 로딩 중임이 보여짐
        - **사용 컴포넌트
**:
            - `Loading` (스피너, 로그인 중임을 나타내는 메시지를 담은 컴포넌트)
        - **라우팅**: `/oauth/kakao/callback` → (인가 코드 백엔드 전송, 백엔드에서 로그인 성공) → 최초 로그인일 경우 `/complete-profile` 로 이동, 최초로그인이 아닌 일반 사용자는 `/home` 으로 이동, 출제자의 경우 `/home/admin` 으로 이동
    - `/complete-profile` : 최초 로그인 사용자가 접속하는 페이지
        - **주요 기능**: 최초 사용자를 위한 추가 정보 입력
        - **사용 컴포넌트**:
            - `FormCard` (프로필 이미지, 닉네임, 상태 메시지를 입력 받기 위한 폼 컴포넌트)
        - **라우팅**: `/complete-profile` → (사용자가 올바른 추가 정보 입력 후 가입하기 클릭 시) → `/home`
- **주요 컴포넌트 (Components):**
    - `LoginCard`: 카카오 로그인 UI로 이동하기 위한 버튼이 있는 컴포넌트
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
            
            카카오 클라이언트 ID와 Redirect url는 .env 파일에 관리한다.
            
            vite 환경에서 해당 변수를 불러오기 위해 `VITE_REDIRECT_URL = 12345678` 를 .env 파일에 입력, 반드시 .gitignore에 .env 파일을 등록한다.
            

## **상태 관리 전략 (State Management Strategy)**

- **Global State (Zustand Stores):**
    - `userStore`: 사용자 정보 저장 (프로필 이미지, 상태 메시지, 이름 등)
        
        ```tsx
        interface IUser {
        	id: number;
        	nickname: string;
        	profile_img_url: string;
        	role : string; 
        }
        
        interface IUserStore {
          user: IUser | null;
          setUser: (user: IUser) => void;
          clearUser: () => void;
        }
        
        export const useUserStore = create<IUserStore>((set) => ({
          user: null,
          setUser: (user) => set({ user }),
          clearUser: () => set({ user: null }),
        }));
        
        ```
        
        유저가 로그인에 성공하면 서버로부터 유저 정보 데이터를 받는다.
        
        유저 정보는 다양한 페이지의 컴포넌트 내에서 사용될 예정이므로  Zustand 스토어에서 관리한다.
        
    

## **API 연동 (API Integration)**

- **호출할 백엔드 API 목록:** (백엔드 Tech Spec 참조)
    - `POST /login`: 인가 코드 전송
        - /oauth/kakao/callback 페이지 진입 시 axios, useMutation 훅(react-query)을 통해 호출하며, 백엔드 서버 측에서 인증이 성공하면 /home 또는 /home/admin 또는 /complete-profile으로 리다이렉션되며, 응답으로 얻은 유저 정보들을 userStore에 저장한다.
    - `PUT /reissue` :  토큰 재발급

## **라우팅 (Routing)**

- `react-router-dom` 라이브러리 사용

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


# **용어 정의**

- Redirect url : 카카오 소셜 로그인에서 사용자가 로그인 완료 후 다시 돌아오는 url. 카카오 개발자 센터에서 등록할 수 있다.
- 인가 코드 : 로그인 완료 후 Redirect url로 이동하며, 인가코드가 쿼리 파라미터로 내려오며, 해당 코드를 백엔드에 전송하면 백엔드 측에서 액세스 토큰과 리프레쉬 토큰을 발급한다. 액세스 토큰을 기반으로 유저 정보를 얻어온다.