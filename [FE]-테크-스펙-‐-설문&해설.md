
# **배경 (Background)**

- 프로젝트 목표 (Objective): 사용자가 오늘의 설문을 완료하고 문제 풀이를 확인할 수 있도록 함.
    - 핵심 결과 (Key Result) 1:  해설 페이지의 LCP(Largest Contentful Paint) 개선
    - 핵심 결과 (Key Result) 2:  문제 리스트 조회 페이지의 API fetching 최적화
- 문제 정의 (Problem):
    - 복잡한 UI/UX : 사용자로부터 받는 설문 페이지의 경우, 최대한 직관적이고 간단하게 구성하여 이탈률을 막아야한다.
    - 반복되는 API 요청으로 인한 성능 저하: 문제 리스트 조회 페이지에서는 캘린더의 날짜를 선택할 때마다 API를 요청해 해당 날짜의 문제 리스트를 렌더링하는데, 이때 빠르게 반복 요청할 경우 서버에 부하가 발생할 수 있다.
    - 일회성 컴포넌트:  모든 반복되는 UI 컴포넌트를 독립적으로 개발할 경우, 개발 생산성이 낮아질 수 있다.
- 가설 (Hypothesis): 컴포넌트 아키텍처를 개선하며, 캐싱, 프리 패칭, 스켈레톤 UI 등을 통해 사용자 경험과 성능이 크게 향상될 것이며, 개발 생산성도 높아질 것이다.


# **목표가 아닌 것 (Non-goals)**

- **문제 리스트 무한 스크롤:** 해당 날짜의 문제들은 10개 미만으로 예측되며, 따라서 무한 스크롤은 적용하지 않는다.


# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:** React (v19) + Vite
- **상태 관리 (State Management):** Zustand - Boilerplate가 적고 Context API 대비 성능 이점, 낮은 러닝커브
- **UI 컴포넌트:** 재사용 가능한 컴포넌트 구축
- **스타일링:** tailwind CSS
- **데이터 페칭(Data Fetching):** React Query - 캐싱, 재시도, 상태 관리 용이성
- **react-query 캐싱 적용 범위**
    - `/problems`:  캘린더 선택을 통해 매번 새롭게 데이터를 fetch하는 것은 비효율적이고 서버에 부하가 되므로 이미 fetch했던 데이터를 다시 조회할 때 캐시된 데이터를 사용한다.
    - `/problems/:id` : 문제 해설은 변경 가능성이 거의 없는 정적 데이터이므로 한 번 불러오면 장시간 캐시해도 무방하다. 자주 이동할 수 있는 페이지이므로 캐시 재사용을 통해 로딩 시간을 단축한다.

## **주요 페이지 / 컴포넌트 구조**

- **페이지 (Pages):**
    - `/survey`: 출제된 문제에 대한 설문 조사 페이지
        - **주요 기능**: 유저로부터 출제된 문제에 대한 해결 여부, 난이도를 받는다.
        - **사용 컴포넌트**:
            - `SurveyCard`
        - **데이터 로딩 시점**: 페이지 진입 시 `GET` **v1/api/problems/date?date=”오늘 날짜”** API 호출
        - **라우팅**: /survey → (사용자가 ‘오늘의 해설집 확인하기’ 클릭 시 `POST` **v1/api/surveys  호출해 기록**) → /problems
    - `/problems`:  날짜별 문제 리스트 조회 페이지
        - **주요 기능**: 사용자가 캘린더에서 날짜를 선택하면 해당 날짜에 맞는 문제 항목들을 보여줌
        - **사용 컴포넌트**:
            - `Calender` , `problemItem`
        - **데이터 로딩 시점**: 처음 페이지 진입 시  /survey에서 패치한 오늘의 문제 리스트 재조회(캐싱됨), 이후 캘린더로 날짜 선택 시 마찬가지로 같은 api 호출해 해당 날짜의 문제 리스트 조회
        - **라우팅**: /problems → (문제 항목 클릭 시) → /problems/:id
    - `/problems/:id`:  문제 해설 페이지
        - **주요 기능**:  클릭한 문제에 해당하는 해설을 조회할 수 있다.
        - **사용 컴포넌트**: `ProblemInfo` , `Commentary` , `Solution`
        - **데이터 로딩 시점**: 처음 페이지 진입 시   `GET` /v1/api/solutions/{problemNumber} API 호출해 해설 데이터 조회
        - **라우팅**: /problems/:id → (이전 문제 혹은 다음 문제 클릭 시) → /problems/:id

- **주요 컴포넌트 (Components):**
    - `QuestionCard`: 설문 카드 컴포넌트
        - **개요 (Overview)**
            - **역할**: 각 항목 별 설문 결과를 사용자로부터 받는다.
        - **Props & Interface**
            
            ```tsx
                  
            interface IQuestionCardProps {
              problemId: number;
              onChange: (data: { isSolved?: boolean; difficultyLevel?: string }) => void;
            }
            ```
            
        - **내부 상태 & 이벤트**
            - 해당 컴포넌트 내부에서 독립적으로 선언된 상태 및 이벤트는 존재하지 않으며, 상위 컴포넌트로부터 props를 통해 받아 렌더링된다.
        - **사용 예시 (Usage)**
            
            ```tsx
            import { useState } from "react";
            
            interface IQuestionCardProps {
              problemId: number;
              onChange: (data: { isSolved?: boolean; difficultyLevel?: string }) => void;
            }
            
            const QuestionCard: React.FC<IQuestionCardProps> = ({ problemId, updateHandler }) => {
              const [isSolved, setIsSolved] = useState<boolean | null>(null);
              const [difficulty, setDifficulty] = useState<string>("");
            
              const handleSolved = (value: boolean) => {
                setIsSolved(value);
                updateHandler({ isSolved: value });
              };
            
              const handleDifficulty = (level: string) => {
                setDifficulty(level);
                onChange({ difficultyLevel: level });
              };
            
              return (
                <div>
                  <h3>문제 {problemId} 물 길러오기</h3>
            
                  <p>문제 해결 하셨나요?</p>
                  <button onClick={() => handleSolved(false)} className={isSolved === false ? "selected" : ""}>
                    못 풀었어요
                  </button>
                  <button onClick={() => handleSolved(true)} className={isSolved === true ? "selected" : ""}>
                    풀었어요
                  </button>
            
                  <p>문제 난이도는 어땠나요?</p>
                  {["쉬웠어요", "적당했어요", "어려웠어요"].map(level => (
                    <button
                      key={level}
                      onClick={() => handleDifficulty(level)}
                      className={difficulty === level ? "selected" : ""}
                    >
                      {level}
                    </button>
                  ))}
                </div>
              );
            }
            ```
            
        - **스타일링**
            - 선택된 옵션의 경우 색깔 변경
        - **Storybook**
            - **Default** 스토리: 선택되지 않은 설문 항목 데이터
            - Selected Option 스토리: 선택된 설문 항목 데이터
    - `ProblemItem` : 문제 리스트의 각 문제 항목 컴포넌트
        - **개요 (Overview)**
            - **역할:** 문제의 티어, 번호, 제목을 보여주는 컴포넌트
        - **Props & Interface**
            
            ```tsx
            interface IProblemItemProps {
              "problemId": number;
              "title": string;
              "tier": string;
            }
            ```
            
        - **내부 상태 & 이벤트**
            - 해당 컴포넌트 내부에서는 클릭하면 문제 해설 페이지로 이동하는 onClick 이벤트가 있다.
            - 독립적으로 선언된 상태는 존재하지 않는다.
            - 상위 컴포넌트로부터 props를 통해 데이터를 받아 렌더링된다.
        - **전체 사용 예시 (Usage)**
            
            ```tsx
            // ProblemItem.tsx
            import React from "react";
            import { useNavigate } from "react-router-dom";
            
            interface IProblemItemProps {
              problemId: number;
              title: string;
              tier: string;
            }
            
            const ProblemItem: React.FC<IProblemItemProps> = ({ problemId, title, tier }) => {
              const navigate = useNavigate();
            
              const navigateSolutionHandler = () => {
                navigate(`/problems/${problemId}`);
              };
            
              return (
                <div
                  onClick={navigateSolutionHandler}>
                  <h3>{title}</h3>
                  <p>{tier}</p>
                  <p>{problemId}</p>
                </div>
              );
            };
            
            export default ProblemItem;
            ```
            
    - `ProblemDetailSection` : 문제 정보를 요약한 내용을 포함하는 컴포넌트
        - **개요 (Overview)**
            - **역할: 문제 번호, 문제 이름, 설명, 입/출력 설명, 예시 입력, 예시 출력을 보여주는 컴포넌트**
        - **Props & Interface**
            
            ```tsx
            interface IProblemDetailSectionProps {
              "problemNumber": number;
               "title": string;
               "description": string;
               "inputDescription": string;
               "outputDescription": string;
               "inputExample": string;
               "outputExample": string;
            }
            ```
            
        - **내부 상태 & 이벤트**
            - 해당 컴포넌트 내부에서 독립적으로 선언된 상태 혹은 이벤트는 없으며, 상위 컴포넌트에서 props를 통해 데이터를 전달한다.
        - **전체 사용 예시 (Usage)**
            
            ```tsx
            // ProblemItem.tsx
            import React from "react";
            import { useNavigate } from "react-router-dom";
            
            interface IProblemItemProps {
              problemId: number;
              title: string;
              tier: string;
            }
            
            const ProblemItem: React.FC<IProblemItemProps> = ({ problemId, title, tier }) => {
              const navigate = useNavigate();
            
              const navigateSolutionHandler = () => {
                navigate(`/problems/${problemId}`);
              };
            
              return (
                <div
                  onClick={navigateSolutionHandler}>
                  <h3>{title}</h3>
                  <p>{tier}</p>
                  <p>{problemId}</p>
                </div>
              );
            };
            
            export default ProblemItem;
            ```
            
    - `ProblemSolutionSection` : 솔루션 및 정답 코드를 보여주는 컴포넌트
        - **개요 (Overview)**
            - **역할: 문제 해결 전략, 언어별 솔루션 코드를 사용자에게 보여준다.**
        - **Props & Interface**
            
            ```tsx
            interface IProblemSolutionSectionProps {
              explanation: string;
              SolutionCode: {
                cpp: string;
                java: string;
                python: string;
              };
            }
            ```
            
        - **내부 상태 & 이벤트**
            - 상위 컴포넌트에서 props를 통해 데이터를 전달하며, 사용자가 선택한 언어에 따라 솔루션 코드가 보여지게 되므로, useState를 통해 선택된 카테고리 상태를 관리한다.
        - **전체 사용 예시 (Usage)**
            
            ```tsx
            // ProblemSolutionSection.tsx
            
            interface IProblemSolutionSectionProps {
              explanation: string;
              SolutionCode: {
                cpp: string;
                java: string;
                python: string;
              };
            }
            
            const ProblemSolutionSection: React.FC<IProblemSolutionSectionProps> = ({ explanation, SolutionCode}) => {
            
            	const [selectedLanguage, setSelectedLanguage] = useState("C++");
            	const selectorHandler = (e: React.ChangeEvent<HTMLSelectElement>) => {
                setSelectedLanguage(e.target.value);
            	};
             
              return (
               <div>
               /** 언어 선택 */
            	   <label for="language">언어 선택:</label>
            			<select id="language" name="language" value={selectedLanguage} onChange={handleChange}>
            			  <option value="cpp">C++</option>
            			  <option value="java">Java</option>
            			  <option value="python">Python</option>
            			</select>
            		/** 해설 */		
            			<div>
            				{selectedLanguage === "cpp" && <p>{SolutionCode.cpp}</p>}
                    {selectedLanguage === "java" && <p>SolutionCode.java</p>}
                    {selectedLanguage === "python" && <p>SolutionCode.python</p>}
            			</div>
               </div>
              );
            };
            
            export default ProblemSolutionSection;
            ```
            

## **상태 관리 전략 (State Management Strategy)**

- **Local State (React `useState`):**
    - /survey 에서 각 문제별 설문 결과를 담으며, 해당 데이터를 가지고 설문 결과를 등록하기 위한 api를 호출한다.
        
        ```jsx
         interface ProblemResponseData {
        	  problemId: number;
        	  isSolved: boolean | null;
        	  difficultyLevel: string;
        }
          
          // 전체 설문 결과를 취합해 api 호출을 위한 데이터
          const [responses, setResponses] = useState<ProblemResponseData[]>([]);
        
        ```
        
- **Server Cache State (React-query)**
    1. 문제 리스트 데이터 
        
        ```jsx
        // response data
         
        "data": {
            "date": "2025-04-22",
            "problems": [
              {
                "problemId": 1136,
                "title": "텀 쌓기", 
                "tier" :  
        		   },
              {
                "problemId": 1137,
                "title": "소수 찾기",
              }
            ]
          }
        ```
        
        /survey 페이지에서 패치한 해당 데이터는 /problems 페이지에서 재사용 된다. 
        
        또한 거의 바뀌지 않는 데이터이므로 아래와 같이 설정한다. 
        
        ```jsx
        // 문제 리스트 조회
        const { data, isLoading } = useQuery(
          ['problemList', targetDate], // YYYY-MM-DD
          fetchProblemList,
          {
        	  staleTime: 1000 * 60 * 60 * 3,   // 3시간 동안 신선
        		cacheTime: 1000 * 60 * 60 * 6,  // 6시간은 메모리에 유지
            refetchOnWindowFocus: false,    // 창 포커싱으로 refetch 방지
            refetchOnMount: false,          // 같은 페이지 오가도 재요청 방지
          }
        );
        
        ```
        
    
    1. 문제별 해설 데이터
        
        ```jsx
        // response data
        
        "data": {
          "problemNumber": 1136,
          "title": "컵 쌓기",
          "description": "주어진 수 N개 중에서 소수가 몇 개인지 찾아서 출력하는 프로그램",
          "inputDescription": "첫 줄에 수의 개수 N이 주어진다. N은 100이하이다...",
          "outputDescription": "주어진 수들 중 소수의 개수를 출력한다.",
          "inputExample": "4\n1 3 5 7",
          "outputExample": "3",
          "explanation": "소수의 정의를 바탕으로 1부터 N까지 반복하면서...",
          "SolutionCode": {
            "cpp": "#include <iostream> ...",
            "java": "public class Main { ... }",
            "python": "def is_prime(n): ..."
          }
        }
        
        ```
        
        해설 데이터 또한 자주 바뀌지 않는 데이터이므로, 아래와 같이 설정한다.
        
        ```jsx
        const { data, isLoading } = useQuery(
          ['Solutions', problemNumber], // currentDate: YYYY-MM-DD
          fetchSolutions,
          {
        	  staleTime: 1000 * 60 * 60 * 3,   // 3시간 동안 신선
        		cacheTime: 1000 * 60 * 60 * 6,  // 6시간은 메모리에 유지
            refetchOnWindowFocus: false,    // 창 포커싱으로 refetch 방지
            refetchOnMount: false,          // 같은 페이지 오가도 재요청 방지
          }
        );
        ```
        

## **API 연동 (API Integration)**

- **호출할 백엔드 API 목록:** (백엔드 Tech Spec 참조)
    - `POST` v1/api/surveys : 설문에 대한 응답 저장
    - `GET` v1/api/problems/date?date=2025-04-22 (쿼리 파라미터 date) : 문제 리스트 조회
    - `GET` v1/api/solutions/{problemNumber} : 문제 해설 조회

## **라우팅 (Routing)**

- react-router-dom 사용
- /problems 페이지에서 설문하지 않은 문제 클릭 시 /survey 페이지로 이동하도록 예외 사항 제어

## **폼 처리 및 유효성 검증 (Forms & Validation)**

- 하나의 <form> 컴포넌트에서 여러 항목 (QuestionPoll)이 렌더링된다.
- 사용자가 응답하여 설문 데이터의 변경이 있을 때마다, 전부 응답이 되었는지 확인한다.
    - 사용자가 모든 응답을 완료하지 않았을 때: “모든 질문에 답변해주세요” (회색의 비활성화된 버튼)
    - 사용자가 모든 응답을 완료했을 때: “오늘의 해설집 확인하기” (주황색의 활성화된 버튼)