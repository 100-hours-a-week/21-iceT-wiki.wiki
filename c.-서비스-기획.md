# 서비스 기획 문서

## 목차
1. [개요](#개요)
2. [인사이트-참고](#인사이트-참고)
3. [자료조사](#자료조사)
4. [문제-정의](#문제-정의)
5. [아이디어-구체화](#아이디어-구체화)
6. [경쟁사-분석](#경쟁사-분석)
7. [추가-노트-및-다음-단계](#추가-노트-및-다음-단계)

---

## 개요
- **서비스 목표**: 코딩 테스트 해설집 제공
- **타깃 사용자**: 카테부 수강생 및 관리자 
- **서비스 컨셉**: 해설집 제공, 문제 추천, 수강생 통계, 코테 면접 질문

## 인사이트-참고
서비스 기획의 방향성과 정의, 경쟁사의 UI/UX 분석 및 타사 사이트 사례 참고를 통해 얻은 인사이트를 정리합니다.

- **서비스 정의**  
  문제 풀이, 해설 확인, 커뮤니티 활동, 면접 대비까지 한곳에서 이뤄지며, 코딩테스트 준비에 필요한 모든 과정을 손쉽게 해결하고 지속적으로 성장할 수 있도록 돕는 서비스

- **경쟁사 UI/UX 분석**  
  (** 향후 작성 **)

- **타사 사이트 참고**  
  백준 - https://www.acmicpc.net/ <br />
  프로그래머스 - https://programmers.co.kr/ <br />
  리트코드 - https://leetcode.com/ <br />

---

## 자료조사
다양한 자료를 신뢰도, 조사종류, 제목, 작성자, 작성날짜, 내용, 생각, 링크의 항목으로 정리한 표입니다.

<table>
  <thead>
    <tr>
      <th style="text-align: center;">신뢰도</th>
      <th style="text-align: center;">조사종류</th>
      <th style="text-align: center;">제목</th>
      <th style="text-align: center;">작성자</th>
      <th style="text-align: center;">작성일자</th>
      <th style="text-align: center;">내용</th>
      <th style="text-align: center;">생각</th>
      <th style="text-align: center;">링크</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" >상</td>
      <td align="center">코테 해설 제공 서비스</td>
      <td align="center">프로그래머스 코테 해설</td>
      <td align="center">깃허브 사설 레포지토리</td>
      <td align="center">2년전</td>
      <td align="left">- 프로그래머스 코테 해설 깃허브 레포지토리 (위키처럼 작동함)</td>
      <td align="left">
                       - 내가 성공한 코드를 공유하는 커뮤니티로 작동
                       <br>
                       - 자바스크립트와 파이썬만 있음
      </td>
      <td align="center""><a href="https://github.co m/codeisneverodd/programmers-coding-test">GitHub</a>
          <br>
          <br>
          <a href="https://codeisneverodd-home.vercel.app/solution-pass">solution</a>
      </td>
    </tr>
    <tr>
      <td align="center">상</td>
      <td align="center">코테 해설 제공 서비스</td>
      <td align="center">카카오 인턴십 코테 해설</td>
      <td align="center">카카오테크 블로그</td>
      <td align="center">2023.12.27</td>
      <td align="left">- 카카오테크 인턴 코테 해설</td>
      <td align="left">- 출제자가 제안하는 정답 코드</td>
      <td align="center"><a href="https://tech.kakao.com/posts/610">카카오 테크 블로그</a></td>
    </tr>
    <tr>
      <td align="center">중</td>
      <td align="center">코테 푸는 AI</td>
      <td align="center">코테 잘하는 AI</td>
      <td align="center">알파코드</td>
      <td align="center">3년 전</td>
      <td align="left">- 알파코드 소개</td>
      <td align="left">- 재미로 보면 좋을 듯 (3년 전 영상)</td>
      <td align="center"><a href="https://www.youtube.com/watch?v=cEUIhLOgWZI">YouTube</a></td>
    </tr>
    <tr>
      <td align="center">중</td>
      <td align="center">인터뷰조사</td>
      <td align="center">"스타트업 그냥 가면 망한다"… 개발자가 살아남을 '진짜 무기는?'</td>
      <td align="center">한경GEEKS</td>
      <td align="center">2022.06.13</td>
      <td align="left">- 스타트업 개발자에게 특히 필요한 지식은 ‘알고리즘’과 ‘자료구조’<br>- 결국 코드를 효율화하는 방법은 자료구조나 알고리즘처럼 컴퓨터공학 지식이다</td>
      <td align="left">- 스타트업 개발자는 홀로 개발을 이끌 확률이 높으니 알고리즘과 같은 지식이 중요하다<br>- </td>
      <td align="center"><a href="https://www.hankyung.com/article/202205105625i">한경 기사</a></td>
    </tr>
    <tr>
      <td align="center">중</td>
      <td align="center">전문 인식 조사</td>
      <td align="center">알고리즘 공부의 중요성과 효과적인 학습 전략</td>
      <td align="center">F-Lab (개발 교육 스타트업)</td>
      <td align="center">24-04-13</td>
      <td align="left">- 알고리즘은 프로그래밍의 기본<br>- 기본 알고리즘과 자료구조부터 차근차근 학습해야<br>- 다양한 문제를 직접 풀어보면서 알고리즘을 적용하는 연습<br>- 알고리즘 학습은 코딩 인터뷰 준비에도 큰 도움<br>- 알고리즘 학습을 통해 개발자는 논리적 사고와 문제 해결 능력을 향상</td>
      <td align="left">- 알고리즘이 프로그래밍의 기본이 되니까 이를 탄탄히 기반을 다져놔야 한다<br>- 코딩 인터뷰 준비에도 도움이 된다고 하는데 어떤 식으로 인터뷰 질문이 나오는지를 잘 모르겠다</td>
      <td align="center"><a href="https://f-lab.kr/insight/importance-of-algorithm-study">F-Lab 블로그</a></td>
    </tr>
    <tr>
      <td align="center">중</td>
      <td align="center">서비스 조사</td>
      <td align="center">백준 문제 풀이 모음</td>
      <td align="center">네오마인드</td>
      <td align="center">-</td>
      <td align="left">- 작성자가 푼 백준 문제들에 대해서 코드 제공</td>
      <td align="left">- 작성자가 그때그때 사용한 언어로 작성된 코드로 연재되어있다<br>- 풀이, 설명, 팁, 트릭 등을 기술해놓았다<br>- 사용자가 푼 문제들에 대해서만 해설이 존재하는 것 같다</td>
      <td align="center"><a href="https://neomindstd.github.io/문제풀이/boj1408/">네오마인드</a></td>
    </tr>
    <tr>
      <td align="center">중</td>
      <td align="center">사례 조사</td>
      <td align="center">개발자인데 코딩 0점... 대법 "저성과자 해고 정당"</td>
      <td align="center">한경 Law&Biz</td>
      <td align="center">2024-08-05</td>
      <td align="left">- 회사 측은 1년 넘게 PIP와 대기 발령을 통해 코딩 능력을 갖출 기회를 줬지만 자바(JAVA), DB 테스트에서 각각 3회, 2회 0점을 받고도 개선계획보고서를 제출하지 않는 등 개선 여지가 없다고 주장했다</td>
      <td align="left">- 개발자가 코딩 실력을 제대로 갖추지 않으면 안되는 사례</td>
      <td align="center"><a href="https://www.hankyung.com/article/2024080531721">한경 기사</a></td>
    </tr>
  </tbody>
</table>

---

## 문제-정의
서비스 기획을 위한 문제 정의와 분석을 육하원칙(누가, 무엇을, 언제, 어디서, 왜, 어떻게)에 기반해 두괄식으로 정리합니다.

### 1. 만들고 싶은 서비스는 무엇인가?
 AI를 활용해 백준 문제에 대한 해설, 피드백, 면접 대비, 맞춤 추천 등을 통합 제공하여 학습자의 코딩 테스트 준비와 성장을 지원하는 서비스

### 2. 사람들에게 왜 필요한가?
  - 코딩 테스트 후 즉각적인 문제 해결 전략 제공을 통해 학습자들의 알고리즘 자기진단 및 복습 지원
개인 맞춤형 학습 추천으로 취약점 보완 및 실력 향상 촉진
  - 코딩테스트 면접 대비를 위한 예상 질문 및 답변 연습으로 실전 준비 강화
  - 위와 같은 기능들이 통합되어 있어 학습자가 별도의 여러 도구를 사용할 필요 없이 한 곳에서 학습 관리 가능
  - 수강생들의 성취도를 통계로 나타내어, 출제 기준 혹은 수강생 케어에 반영

### 3. 어떤 사람들에게 필요한가?
  - 카카오 테크 부트캠프 수강생 및 개발 양성 교육기관의 학습자
  - 코딩 테스트 준비 중인 취업 준비자와 개발자
  - 알고리즘 문제 풀이 및 면접 대비를 강화하고자 하는 학생
  - 체계적인 피드백과 개인 맞춤형 학습 자료를 필요로 하는 모든 코딩 테스트 준비자
  - 카테부 관리자 혹은 코테 담당자

### 4. 다른 서비스에서는 제공할 수 있는 서비스인가?
  - AI를 활용한 코드 분석 및 피드백 기능은 일부 온라인 코딩 플랫폼(예: LeetCode, Codeforces, Codewars)에서 제한적으로 제공하고 있으나, 대부분은 단순한 정답/오답 판별에 그치고 있으며, 코드에 대한 구조적 분석과 개선 피드백은 부족한 편이다.
  - 면접 대비 기능은 별도의 플랫폼(예: Pramp, Interviewing.io 등)에서 제공되지만, 코딩 테스트 문제 풀이와 직접적으로 연동되는 질문 제공이나 피드백은 잘 이루어지지 않는다. 텍스트 기반 예시는 많지만, 음성 기반 면접 연습 기능까지 통합된 경우는 드물다.
  - 개인 맞춤 문제 추천은 일부 서비스(예: 백준 마이페이지, 알고스팟 추천 알고리즘 등)에서도 가능하나, 실시간 문제 풀이와 피드백을 기반으로 한 AI 진단 및 추천은 아직 초기 단계이다. 특히 교육 기관과 연계되어 통계 분석 및 위험군 분류까지 수행하는 구조는 찾아보기 어렵다.

#### 4-1. (다른 서비스에서 제공할 수 있다면) 왜 우리가 만든 서비스를 사용해야 하나?
  - 모든 기능(문제 해설, 피드백, 면접 대비, 학습 추천)을 하나의 서비스에서 제공하여 사용자가 여러 사이트를  전환할 필요가 없음
  - AI 기반 분석을 통해 사용자의 현재 수준과 취약점을 정확하게 진단하고 맞춤형 학습 자료를 제공함
  - 교육 기관에 최적화된 서비스로, 즉각적인 피드백을 통해 문제출제와 학생 관리까지 이어지는 특화 기능 제공
  - 사용자는 매일 코딩테스트를 풀고, 문제 풀이에 대한 피드백을 확인하고, 추천 문제로 복습 할 수 있며 코딩테스트 습관을 기를 수 있음

### 5. 서비스의 목표가 어떻게 되나?
  - 학생들에게는 알고리즘 공부에 대한 흥미 및 접근성을 올리고, 관리자에게는 원활한 관리 및 즉각적인 피드백을 지원하는 것


---

## 아이디어-구체화
창출된 다양한 아이디어를 목록으로 정리하고, 칸반보드 형식으로 단계별 진행 상황을 표시합니다.

<table>
  <thead>
    <tr>
      <th style="text-align: center;">아이디어 초기</th>
      <th style="text-align: center;">생각정리단계</th>
      <th style="text-align: center;">생각정리완료</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">백준 문제에 대한 해설을 AI가 제공</td>
      <td align="center">백준 문제 번호를 입력하면 해당 문제의 대한 해설집(시간복잡도, 문제 해결 방법, 적용 알고리즘 설명, 코드 최적화, 추천문제 등)을 제공</td>
      <td align="center">오전 9시 30분 부터 오전 10시까지의 코딩 테스트가 끝나면 문제의 대한 해설집을 디스코드 알람으로 서비스 링크를 제공</td>
    </tr>
    <tr>
      <td align="center">사용자가 작성한 코드를 기반으로 면접에 나올 법한 질문들을  ai가 제공 및 답변 피드백</td>
      <td align="center">AI 챗봇을 통한 모의 면접: 코드 입력 시 예상 면접 질문 및 답변 피드백 제공</td>
      <td align="center">사용자가 코드를 입력하면 코드에 대한 피드백과 코드에 기반한 면접에서 나올법한 질문(알고리즘, 시간복잡도 등)을 ai가 만들어주고 왜 그렇게 생각했는지 답하며 답변을 주고 받을 수 있는 챗봇을 제공</td>
    </tr>
    <tr>
      <td align="center">사용자들에게 매일 코딩 테스트에 대한 설문 실시</td>
      <td align="center">각 문제 별로 사용자의 문제 해결 여부 및 문제 수준이 적당했는지 난이도 평가</td>
      <td align="center">사용자는 오늘의 코테 문제 난이도, 풀었는지 못 풀었는지 등에 대한 설문에 참여<br>→ 관리자 통계 페이지나 사용자가 매일 코테를 풀었는지 확인하는 기록을 남기기 위해 설문으로 사용자의 데이터 수집</td>
    </tr>
    <tr>
      <td align="center">사용자 맞춤 피드백 제공</td>
      <td align="center">사용자 데이터를 기반으로  개인의 수준, 부족한 알고리즘, 학습 성취도에 맞춘 ai가 맞춤형 문제 추천</td>
      <td align="center">사용자 데이터를 분석하여 카부캠에서 개인의 수준이 어디에 위치하는지, 취약한 알고리즘을 알려주고, 매일 코테를 진행하며 학습 성취도 향상을 위해 AI가 개인화 서비스를 제공</td>
    </tr>
    <tr>
      <td align="center">관리자 모드</td>
      <td align="center">관리자 페이지에서 수강생들의 당일 문제에 대한 평가 및 통계를 제공</td>
      <td align="center">수강생들이 참여한 설문조사를 바탕으로 당일 문제에 대한 수강생들의 평가 및 현황을 시각화하여 제공함으로써 학생들의 성취도를 확인</td>
    </tr>
    <tr>
      <td align="center">게시판 기능</td>
      <td align="center"> 사용자는 게시판을 통해 각자 푼 코드를 올려 다른 사용자와 의견을 나누거나 소통</td>
      <td align="center">게시판에 각자의 코드를 올리고, 숏 코딩을 자랑하는 공간으로 사용하며 사용자끼리 소통함으로써 서로에게 배움의 기회를 제공하고 긍정적인 상호 피드백
      </td>
    </tr>
  </tbody>
</table>

---

## 경쟁사-분석
경쟁사 관련 정보를 체계적으로 정리한 표입니다.

<table>
  <thead>
    <th>서비스명</th>
    <th>회사명</th>
    <th>출시일</th>
    <th>슬로건</th>
    <th>링크</th>
    <th>월간 트래픽</th>
    <th>누적 투자 금액</th>
    <th>장점</th>
    <th>단점</th>
    <th>비고</th>
    <th>넥스트유니콘</th>
    <th>더브이씨</th>
    <th>혁신의 숲</th>
    <th>작성일</th>
  </thead>
  <tbody>
    <tr>
      <td align="center">백준</td>
      <td align="center">스타트링크</td>
      <td align="center">2010년</td>
      <td align="center">"대한민국 대표 알고리즘 사이트"</td>
      <td align="center">https://www.acmicpc.net</td>
      <td align="center">30만</td>
      <td align="center">공개정보없음</td>
      <td align="center">한국 개발자 친화적, 대회/문제 다양</td>
      <td align="center">해설/추천/피드백 자동화 부족</td>
      <td align="center">코딩 테스트 중심</td>
      <td align="center">-</td>
      <td align="center">-</td>
      <td align="center">-</td>
      <td align="center">2025-04-09</td>
    </tr>
    <tr>
      <td align="center">프로그래머스</td>
      <td align="center">(주)그랩</td>
      <td align="center">2016년</td>
      <td align="center">“실전 코딩 테스트의 동반자”</td>
      <td align="center">https://www.programmers.co.kr</td>
      <td align="center">30만~50만</td>
      <td align="center">공개정보없음</td>
      <td align="center">다양한 알고리즘 문제와 기업형 코딩 테스트 대비 문제 제공<br>
                         사용자 친화적인 인터페이스 및 교육 콘텐츠 제공<br>
                         기업 채용 연계 서비스 및 커뮤니티 활성화
      </td>
      <td align="center">일부 문제의 난이도 편차가 있음<br>
                         채점 속도 및 피드백의 실시간성에서 개선 여지 존재
      </td>
      <td align="center">코딩 테스트 및 알고리즘 공부에 특화된 플랫폼<br>
                         교육 콘텐츠와 취업 연계 기능 강화
      </td>
      <td align="center">-</td>
      <td align="center">-</td>
      <td align="center">-</td>
      <td align="center">2025-04-09</td>
    </tr>
  </tbody>
</table>

---

## 추가-노트-및-다음-단계
- **기타 참고 사항**: 회의록, 참고 문서, 메모 등  
- **다음 작업 계획**: 추후 진행할 업무 목록 및 일정