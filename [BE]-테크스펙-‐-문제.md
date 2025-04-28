# **배경 (Background)**

- **프로젝트 목표**: 사용자에게 아침에 제공되는 **Morning_Coding_Study** 의 문제 해설을 제공하여 문제 이해도를 높이고, 더 효율적인 문제 풀이 전략을 찾도록 제공한다.
    - 핵심 결과 1: 카카오테크 부트캠프 수강생들의 알고리즘 티어 기존 대비 1단계 상승
    
- **문제 정의**
    - 현재 일반적인 코딩테스트 사이트는 문제 풀이 후 문제 해설을 별도로 제공하지 않아, 사용자는 어떤 부분에서 문제가 있는지, 혹은 더 개선할 수 있는 부분을 본인의 코드에서 찾기 어려움
    
- **가설**: 아침에 제공되는 Morning_Coding_Study의 코딩테스트 문제에 대한 해설을 별도의 검색 없이 확인할 수 있어 사용자의 알고리즘에 대한 이해도가 높아지며 개선 방안을 찾아볼 수 있을 것이다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- **여러 날짜 동시 선택 기능**: 이번 프로젝트에서는 하나의 날짜만 선택하고 그에 맞는 문제 리스트만 볼 수 있도록 기능 개발을 지원합니다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**


## **데이터베이스 스키마 (ERD)**
<img width="620" alt="Screenshot 2025-04-28 at 5 39 36 PM" src="https://github.com/user-attachments/assets/30b0295a-46b1-4048-97bc-a10884da0284" />
<img width="538" alt="Screenshot 2025-04-28 at 5 39 50 PM" src="https://github.com/user-attachments/assets/f49967a0-631a-445d-80a8-d77c75953c4f" />
<img width="517" alt="Screenshot 2025-04-28 at 5 40 05 PM" src="https://github.com/user-attachments/assets/f0da9820-23ec-43cc-a750-f67f79ed6fb5" />
<img width="512" alt="Screenshot 2025-04-28 at 5 40 17 PM" src="https://github.com/user-attachments/assets/4b686fb5-37ce-4c23-97e3-2cb0b0624f61" />


- **주요 테이블:**
    - `problems`: 백준 문제 정보 (문제 번호, 문제 티어, 문제 제목 등)
    - `problem_set`: 출제집 정보 (출제집 ID, 출제 날짜)
        - `problem_set_problem`: 출제집과 해설을 매핑하는 테이블
            
            <img width="565" alt="image" src="https://github.com/user-attachments/assets/f45cb398-869e-413e-b7fd-0f3d06b44dc5" />
            
        - `problem_set_solution`: 출제집과 해설을 매핑하는 테이블

            <img width="538" alt="Screenshot 2025-04-28 at 5 41 09 PM" src="https://github.com/user-attachments/assets/59cdf609-fb51-4079-9b95-d9cbeb8efdbb" />
         
            
    - `solution`: 해설 정보 (문제 해설, C++ 코드, Java 코드, 파이썬 코드 등)
    - `category`: 알고리즘 분류 정보 (알고리즘 ID, 알고리즘 명 등)


        - `problem_category`: 문제-알고리즘 분류를 매핑하는 테이블

            <img width="483" alt="Screenshot 2025-04-28 at 5 41 51 PM" src="https://github.com/user-attachments/assets/7f42f08d-e94f-4453-a400-79f84f85a05d" />

## **API 명세 (API Specifications)**

- **목차:**
    - [[문제 리스트 조회 API](https://www.notion.so/problems-1e29506a1627804088c6e9d9982700e7?pvs=21)](https://www.notion.so/problems-1e29506a1627804088c6e9d9982700e7?pvs=21)
    - [[해설 조회 API](https://www.notion.so/problems-1e29506a1627804088c6e9d9982700e7?pvs=21)](https://www.notion.so/problems-1e29506a1627804088c6e9d9982700e7?pvs=21)
    

---

### **문제 리스트 조회 API**

- **API 명세:**
    - `GET /api/v1/problems?date={yyyy-mm-dd}`
    - 쿼리 파라미터
        - 필수: `date` (날짜 필터, yyyy-mm-dd 형식)
    
- **권한:**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
        
        인증 방법**:** HTTP `Cookie`에 `access_token={JWT_ACCESS_TOKEN}` 포함
        
- **구현 상세:**
    - 쿠키에서 access_token 추출 → 토큰 유효성 검증 및 사용자 인증.
    - 요청받은 `date`에 해당하는 날짜에 출제된 ProblemSet(문제집) 조회.
    - ProblemSet이 존재하지 않으면 404 응답.
    - ProblemSet에 속한 문제 리스트(`problemId`, `title`, `tier`) 조회.
    - 조회 결과를 `date`, `problemSetId`, `problems` 형태로 응답.

- **트랜잭션 관리:**
    - 단순 조회 API이므로 트랜잭션 관리 필요 없음.
    - 다만 조회 성능을 위해 문제 리스트는 페이징 또는 최적화 쿼리 고려 가능.

### **해설 조회 API**

- **API 명세:**
    - `GET /api/v1/problems/{problemNumber}/solution`
    - Path Variable
        - 필수: problemNumber (문제 번호, Long)

- **권한:**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
        
        인증 방법**:** HTTP `Cookie`에 `access_token={JWT_ACCESS_TOKEN}` 포함
        
    
- **구현 상세:**
    - 쿠키에서 access_token 추출 → 토큰 유효성 검증 및 사용자 인증.
    - 요청받은 problemNumber에 해당하는 문제 데이터 & 문제 해설 데이터 조회.
    - 문제 데이터 또는 문제 해설 데이터가 존재하지 않으면 404 응답
    - 문제 관련 정보(problemNumber, title, description, inputDescription, outputDescription, inputExample, outputExample)과 문제 해설 정보( explanation, solutionCode[cpp, java, python])을 조회하고
    - 위 내용을 함께 아래 형식으로 반환한다.
        
        ```json
        {
          "code": "PROBLEM_SOLUTION_SUCCESS",
          "message": "문제 해설 조회 성공",
          "data": {
            "problemNumber": 1136,
            "title": "컵 쌓기",
            "description": "주어진 수 N개 중에서 소수가 몇 개인지 찾아서 출력하는 프로그램",
            "inputDescription": "첫 줄에 수의 개수 N이 주어진다. N은 100이하이다...",
            "outputDescription": "주어진 수들 중 소수의 개수를 출력한다.",
            "inputExample": "4\n1 3 5 7",
            "outputExample": "3",
            "explanation": "소수의 정의를 바탕으로 1부터 N까지 반복하면서...",
            "solutionCode": {
              "cpp": "#include <iostream> ...",
              "java": "public class Main { ... }",
              "python": "def is_prime(n): ..."
            }
          }
        }
        ```
        

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot
    - RESTful API 서버 구현
    - JWT 기반 인증 및 권한 관리
    - OAuth2 (Kakao 등 소셜 로그인) 연동
- **Database:** MySQL
    - 사용자 정보, 문제 리스트, 문제 해설, 설문 응답 등 영구 데이터 저장
    - 인덱싱 및 트랜잭션 관리를 통한 성능 최적화
- **Cache:** Redis
    - 세션 관리 (access_token 쿠키 검증 보조)
    - 임시 데이터(리프레시 토큰, 인증 상태 등) 캐싱
    - Token Blacklist 관리 (로그아웃, 탈퇴 처리 시)
- **인증 연동:** Kakao OAuth 2.0 API
    - 소셜 로그인 (카카오 인가코드 발급 및 사용자 정보 조회)
    - 소셜 연동 해제 (회원 탈퇴 시 카카오 unlink API 호출)

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**


- 해설 데이터 업데이트 프로세스
    
    Morning_Coding_Study 문제와 해설 업데이트 주기를 어떻게 관리할지 (ex. 매일 새벽 자동 업데이트? 수동 등록?) 운영 방식 확정 필요.
    

# **용어 정의 (Glossary) (Optional)**

- **ProblemSet:**
    
    Morning_Coding_Study에서 특정 날짜에 출제된 문제들의 묶음. 하나의 ProblemSet은 여러 문제(Problem)로 구성된다.
    
- **Problem:**
    
    개별 코딩 테스트 문제를 의미. 문제 ID(`problemId`)로 식별되고, 백준 문제 번호(`problemNumber`), 제목, 티어(`tier`) 등이 포함된다.
    
- **Solution:**
    
    특정 문제에 대해 제공하는 해설. 설명 텍스트와 언어별 풀이 코드(C++, Java, Python)가 포함된다.
    
- **Survey:**
    
    사용자(수강생)가 문제를 푼 후 난이도 평가 및 풀이 여부를 기록하는 응답 데이터.
    
- **access_token:**
    
    로그인한 사용자를 인증하기 위한 JWT 토큰. HTTP 쿠키에 `access_token`으로 저장되어 API 요청 시 서버에 자동으로 전달된다.
    
- **Category:**
    
    문제를 분류하는 알고리즘 주제(예: 구현, 탐색, 그래프, DP 등). 하나의 문제는 여러 개의 카테고리에 속할 수 있다.