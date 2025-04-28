# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자와 AI 챗봇의 실시간 통신을 제어하고, UX 향상을 위해 성능을 개선한다.
- **문제 정의 (Problem):**
    - 프론트 ↔ 백엔드 ↔ AI 통신 및 실시간 연결 제어
- **특이사항:**
    - 피드백 모드는 채팅방을 나가면 연결 종료
    - 모의 면접은 종료 버튼을 누르면 총평이 보이고 종료됨, 5분 안에 대답 안하면 종료됨, 채팅방 나가면 종료됨
    - 채팅 방식은 스트림 방식으로 한 글자씩 내려주는 방식 (MVP에서는 HTTP 호출로 구현될 예정)
    - 피드백 & 모의 면접 모두 채팅방 종료되면 대화 내역 저장됨

# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

- 조회한 대화 세션 이어서 진행하기


# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:** React (v19) + Vite
- **상태 관리 (State Management):** Zustand - Boilerplate가 적고 Context API 대비 성능 이점, 낮은 러닝커브
- **UI 컴포넌트:** 재사용 가능한 컴포넌트 구축
- **스타일링:** tailwind CSS
- **데이터 페칭(Data Fetching):** React Query - 캐싱, 재시도, 상태 관리 용이성

## **주요 페이지 / 컴포넌트 구조**

> **페이지 (Pages)**
> 
1. `/create-chatbot`   : 챗봇 채팅방 생성을 위한 정보 입력 페이지
    
    
    - **주요 기능**: 문제 번호, 언어, 챗봇 모드, 코드를 입력 받는다.
    - **사용 컴포넌트**:  `CategoryBox` , `LanguageItem` , `Input`
    - **데이터 로딩 시점**: 없음
    - **라우팅**: /create-chatbot → (사용자가 ‘AI 채팅 시작하기’ 클릭 시) → /chatbot/:id

2. `/chatbot/:id` 챗봇 - 코드 피드백 페이지

- **주요 기능**: 유저가 등록한 코드를 기반으로 AI가 분석한 피드백 결과를 전송한다.
- **사용 컴포넌트**:  `UserMessage` , `ChatbotMessage` , `ChatInputBox`
- **데이터 로딩 시점**:  채팅방 처음 입장 후 제출한 코드 기반으로 AI 응답 데이터 로딩, 유저가 메시지 전송 후 AI 응답 데이터 로딩
- **라우팅**: /chatbot/:id → (사용자가 ‘과거 대화 이력 보기’ 클릭) → /chatbot-session

3. `/chatbot-session`: 챗봇 - 과거 대화 이력 조회 페이지 

- **주요 기능**: 유저가 그동안 진행했던 대화 이력을 조회한다.
- **사용 컴포넌트**: `SessionItem` , `Button`
- **데이터 로딩 시점**: 페이지 진입 후 대화 이력 리스트 로딩, `SessionItem` 항목 클릭 후 채팅방 정보 로딩→이동
- **라우팅**: /chatbot-session → (유저가 대화이력 항목 클릭 시) → /chatbot/:id 이동

> **주요 컴포넌트 (Components)**
> 
1. `UserMessage` : 사용자 채팅 UI
    - **역할**: 유저가 입력한 텍스트로 채팅 UI를 구성한다.
    - **Props & Interface**
        
        ```tsx
        interface IUserMessageProps {
        	message: string;
        }
        ```
        
        `message` : string (required)
        
    - **내부 상태 & 이벤트**
        
        props로 `message` 를 받아 UI를 렌더링하는 컴포넌트로, 내부 상태 및 이벤트는 없다.
        
    - **사용 예시 (Usage)**
        
        ```tsx
        
        const ChattingRoomPage = () => {
        
          return (
            <div>
            ...
                {messages.map((message, index) => (
                  <UserMessage key={index} message={message} />
                ))}
            ...
            </div>
          );
        };
        ```
        

2. `ChatInputBox` : 채팅 메시지 입력 관리
    - **역할**: 유저가 채팅을 위한 메시지를 입력하고, 전송 버튼을 클릭하면 메시지 전송을 수행한다.
    - **내부 상태 & 이벤트**
        
        `useInput` 입력 관리를 위한 커스텀 훅 호출
        
        ```jsx
        const { value, onChange, reset } = useInput();
        ```
        
        `handleMessageSubmit` 메시지 전송을 위한 클릭 이벤트 처리
        
        ```jsx
        const handleMessageSubmit = () => {
        	
        	if (!value.trim()) return; // 내용이 비어 있을 경우 전송 x
        	
        	// api 호출 
        	reset(); // input 값 초기화
        }
        ```
        
    
    - **사용 예시 (Usage)**
        
        ```tsx
        const ChattingRoomPage = () => {
        
        	return (
        	
        	<div>
        		...
        			<InputBox />
        		...
        	</div>	
        	
        	);
        
        }
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 비어있는 값이 전송되지 않도록 검사
        - 최대 길이 1000자 제한
        
3. `SessionItem` : 
    - **역할**: 유저의 지난 대화 이력 정보를 보여준다.
    - **Props & Interface**
        
        ```tsx
        interface ISessionItemProps {
          id: string; // 대화 내역 고유 번호
          title: string; // 대화 내역 요약 제목
          created_at: string; // 생성일
          mode: string; // 챗봇 모드
        }
        ```
        
    - **내부 상태 & 이벤트**
        
        내부 상태는 없다.
        
        클릭하면 /chatbot-session 페이지로 이동하는 이벤트를 등록한다.
        
    - **사용 예시 (Usage)**
        
        ```tsx
        const SessionPage = () => {
        
        	return (
        	...
        	  {sessionList.map((session, index) => (
                  <SessionItem key={index} {...session} />
            ))}
        	...
        	);
        
        }
        ```
        

## **상태 관리 전략 (State Management Strategy)**

- **Local State (React `useState`)**
    - `isNewRoom` : 새로운 채팅방을 생성했는지 여부
        
        ```jsx
        const location = useLocation();
        const isNewRoom = location.state?.isNewRoom ?? false;
        ```
        
        /create-chatbot에서 채팅방을 생성하면 {state: {isNewRoom : true}} 데이터를 함께 전송하여, 기존의 채팅방/새로운 채팅방 구분한다.
        
    - `messages` : 채팅방 메시지 저장
        
        ```jsx
        const [messages, setMessages] = useState([]);
        ```
        
    - `deleteMode` : 삭제 모드 여부 저장
        
        ```jsx
        const [isDeleteMode, setIsDeleteMode] = useState(false);
        ```
        
    - `selectedIds` : 삭제 모드에서 사용자가 선택한 대화 이력의 id를 담은 배열
        
        ```jsx
         const [sessionIds, setSessionIds] = useState<number[]>([]);
        
        	// 삭제 모드 토글
          const toggleEditMode = () => {
            setIsDeleteMode(!isDeleteMode);
            setSelectedIds([]); // 초기화
          };
        
        	// 항목 선택 혹은 제거 
          const toggleSelect = (id: number) => {
            setSelectedIds((prev) =>
              prev.includes(id) ? prev.filter((v) => v !== id) : [...prev, id]
            );
          };
        
        	// 대화 이력 삭제
          const handleDelete = () => {
            ...
        		setSelectedIds([]); 
            setIsDeleteMode(false);
          };
        ```
        
- **Server Cache State (React Query):**
    - 대화 세션 리스트 조회
        
        ```jsx
        useQuery(['chatSession', roomId], fetchChatSession, {
          staleTime: 0,           
          cacheTime: 1000 * 60,
          refetchOnMount: true,
          refetchOnWindowFocus: false,
        });
        
        ```
        
    - 채팅방 히스토리 조회 (무한 스크롤 적용)
        
        ```jsx
        const {
          data,
          fetchNextPage,
          hasNextPage,
          isFetchingNextPage,
        } = useInfiniteQuery(
          ['chatHistory', roomId],
          ({ pageParam }) => fetchChatHistory({ pageParam, roomId }),
          {
            getNextPageParam: (lastPage) => lastPage.nextCursor,
            enabled: !!roomId && !isNewRoom,
            staleTime: 5 * 60 * 1000,
            cacheTime: 10 * 60 * 1000,
          }
        );
        
        ```
        
        채팅방을 새로 만들어서 히스토리를 조회할 필요가 없는지 확인(isNewRoom)한다.
        

## **API 연동 (API Integration)**

- **호출할 백엔드 API 목록:** (백엔드 Tech Spec 참조)
    
    `대화 세션 시작` post) `/api/v2/chat/session` 
    
    `유저의 전체 대화 이력 조회` get) `/api/v2/chat/history` 
    
    `선택한 대화세션들 삭제` delete) `/api/v2/chat/history` 
    
    `대화세션의 채팅 메시지 조회` get)
    

## **라우팅 (Routing)**

- react-router-dom 사용

## **폼 처리 및 유효성 검증 (Forms & Validation)**

- **클라이언트 측**:
    
    `챗봇 카테고리 선택` : 문제 번호 숫자 형식 필수, 언어 카테고리 선택 필수, 코드 입력 필수  
    
    `챗봇 채팅 메시지`  : 빈 문자열 입력 x, 최대 1000자 입력
    
- **서버 측**(백엔드)별도 검증 로직:
    
    `챗봇 카테고리 선택` : 서버로 전송한 문제 번호가 유효하지 않을 시 에러 코드 응답
    
