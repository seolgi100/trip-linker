<div align="center">

# ✈️ TripLinker (트립링커)

**목적지를 입력하면 AI가 완성형 여행 일정을 만들어 드립니다.**

여행지·기간·예산·취향을 입력하면 AI가 일정을 생성하고,<br>
지도 위 동선 시각화와 예산·가계부 관리까지 제공하는 AI 여행 경로 추천 웹 서비스입니다.

<br>

<img src="https://img.shields.io/badge/Java%2021-007396?style=flat-square&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Boot%203.5-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white"/>
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
<img src="https://img.shields.io/badge/JPA-6DB33F?style=flat-square&logo=spring&logoColor=white"/>
<img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20AI-6DB33F?style=flat-square&logo=spring&logoColor=white"/>
<img src="https://img.shields.io/badge/Kakao%20Map-FFCD00?style=flat-square&logo=kakao&logoColor=black"/>

<br><br>

<img src="docs/images/main.png" width="100%"/>

</div>

<br>

## 📌 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.05 ~ 2026.06 |
| 인원 | 4명 |
| 구분 | 대우능력개발원 AI 에이전트 클라우드·보안코딩 개발자 양성 과정 팀 프로젝트 |
| 담당 | 백엔드 (인증·보안, 가계부, 지도 연동 등) |
| 배포 | 프로젝트 당시 AWS EC2에 배포했으며, 현재는 서버를 내려 두었습니다. |

<br>

## ✨ 주요 기능

- **AI 여행 플랜 생성**: 출발지·여행지·날짜·인원·예산·이동 수단·숙소 형태·취향을 입력하면 AI가 일자별 일정을 만듭니다.
- **AI 챗봇 조건 조정**: "예산을 200만 원으로 늘려 줘"처럼 대화로 여행 조건을 바꾸면 입력 정보가 실시간으로 반영됩니다.
- **지도 동선 시각화**: 생성된 일정을 카카오맵 위에 일자별 경로로 그리고, 장소 교체·순서 변경을 지원합니다.
- **날씨 반영**: 기상청 예보로 날씨 악화가 예상되면 실내 일정으로 바꿔 줍니다.
- **가계부**: AI가 산출한 예상 지출과 실제 지출을 카테고리별 그래프로 비교하고, PDF·Excel로 내보낼 수 있습니다.
- **커뮤니티**: 여행 경로·숙소·맛집·관광지·카페 후기를 작성하고 좋아요·스크랩·댓글·신고 기능을 제공합니다.
- **플랜 공유**: 완성한 일정을 링크나 카카오톡으로 공유하고, 비회원은 읽기 전용으로 볼 수 있습니다.
- **회원·관리자**: 일반·카카오·구글 로그인, 마이페이지(여행 기록·스크랩·가계부), 관리자용 큐레이션·신고 처리 화면을 제공합니다.

<br>

## 🖥️ 주요 화면

| 여행 플랜 입력 | AI 챗봇 |
| :---: | :---: |
| <img src="docs/images/plan-form.png" width="100%"/> | <img src="docs/images/ai-chat.png" width="100%"/> |
| **지도 동선 · 일정** | **가계부 (예상 vs 실제)** |
| <img src="docs/images/route-map.png" width="100%"/> | <img src="docs/images/budget-graph.png" width="100%"/> |
| **커뮤니티** | **마이페이지** |
| <img src="docs/images/community-routes.png" width="100%"/> | <img src="docs/images/mypage.png" width="100%"/> |

<details>
<summary>화면 더 보기 (가계부 상세 · 내보내기 · 장소 후기)</summary>
<br>

| 가계부 지출 입력 | 가계부 일자별 예상 지출 |
| :---: | :---: |
| <img src="docs/images/budget-expense.png" width="100%"/> | <img src="docs/images/budget-daily.png" width="100%"/> |
| **Excel 내보내기** | **PDF 내보내기** |
| <img src="docs/images/export-excel.png" width="100%"/> | <img src="docs/images/export-pdf.png" width="100%"/> |
| **커뮤니티 장소 후기** | **장소 상세** |
| <img src="docs/images/community-places.png" width="100%"/> | <img src="docs/images/place-detail.png" width="100%"/> |
| **후기 작성 (여행 기록 연동)** | |
| <img src="docs/images/review-write.png" width="100%"/> | |

</details>

<br>

## 🔄 서비스 흐름

```mermaid
flowchart TD
    A[회원가입 / 로그인<br/>일반 · 카카오 · 구글] --> B[기본 정보 입력<br/>여행지 · 날짜 · 인원 · 예산]
    B --> C[취향 설정]
    C --> D[AI 챗봇으로 조건 조정]
    D --> E[AI 경로 생성]
    E --> F[지도에서 동선 확인<br/>장소 교체 · 순서 변경]
    F --> G[일정 확정]
    G --> H[가계부<br/>예상 vs 실제 지출 · PDF/Excel]
    G --> I[플랜 공유<br/>링크 · 카카오톡]
    G --> J[커뮤니티 후기 작성]
```

<br>

## 🏗️ 시스템 구성

```mermaid
flowchart LR
    U[사용자 브라우저] --> S

    subgraph EC2[AWS EC2]
        S[Spring Boot<br/>Thymeleaf · Spring Security · JWT]
    end

    S --> DB[(MariaDB)]
    S --> AI[Groq · Claude · Gemini<br/>Spring AI]
    S --> KM[카카오맵 · 카카오 로컬 API]
    S --> W[기상청 API<br/>날씨 예보]
    S --> OA[카카오 · 구글<br/>소셜 로그인]
```

AI 경로 생성은 Claude가 1차로 일정을 생성하고, 호출 실패 시 Groq·Gemini가 순서대로 폴백하는 구조입니다. 지도에서 장소를 교체할 때는 Groq·Gemini가 분당 토큰 한도(429)·과부하(503)로 자주 실패했던 이력 때문에 Claude 단독으로 처리합니다.

<br>

## 🗂️ ERD (핵심 테이블)

```mermaid
erDiagram
    USER ||--o{ TRAVEL_PLAN : "작성"
    USER ||--o{ PLAN_INPUT_FORM : "입력"
    PLAN_INPUT_FORM ||--o{ TRAVEL_PLAN : "생성"
    TRAVEL_PLAN ||--o{ TRIP_MEMBER : "참여"
    USER ||--o{ TRIP_MEMBER : "참여"
    TRAVEL_PLAN ||--o{ EXPENSE : "지출"
    USER ||--o{ EXPENSE : "기록"
    USER ||--o{ POST : "작성"
    TRAVEL_PLAN ||--o{ POST : "연동"
    POST ||--o{ POST_COMMENT : "댓글"
    POST ||--o{ POST_LIKE : "좋아요"
    POST ||--o{ POST_SCRAP : "스크랩"
    POST ||--o{ PLACE_REVIEW : "장소 후기"
    PLACE ||--o{ PLACE_REVIEW : "후기"
    USER ||--o{ SCRAP : "장소 스크랩"
    POST ||--o{ REPORT : "신고"
    USER ||--o{ NOTIFICATION : "알림"
    USER ||--o{ USER_SECURITY_HISTORY : "보안 이력"
```

<br>

## 👥 팀원 및 담당

| 이름 | GitHub | 담당 |
| ---- | --- | --- |
| 정상연 (팀장) | [@ynkite](https://github.com/ynkite) | AI 경로 생성 파이프라인(Claude 1차 생성·Groq/Gemini 폴백), AI 챗봇(공동), 지오코딩·동선 최적화, 지도 딥 링크, 날씨, 관리자·커뮤니티 신고/숨김/알림, AWS 배포 |
| 김재민 | [@jaemin858](https://github.com/jaemin858) | AI 챗봇(공동)·AI 일정 생성, 장소별 AI 교체, 동선 순서 변경·DB 동기화, 여행 플랜 공유(링크·카카오톡·읽기 전용 뷰), 날씨 악화 시 실내 일정 교체 |
| 김우현 | [@woochix2](https://github.com/woochix2) | 회원 프로필·닉네임 변경·탈퇴 로직, 마이페이지 활동 조회·페이징, 커뮤니티 댓글·이미지 에디터·검색 정렬 |
| 홍은표 | [@seolgi100](https://github.com/seolgi100) | 프로젝트 초기 세팅, Spring Security·JWT 인증과 소셜 로그인, 카카오맵 SDK 연동, 가계부 전체, 장소·경로 스크랩, 모바일 반응형, 보안 취약점 수정 |

<br>

## 🙋 내가 맡은 부분

- **프로젝트 초기 세팅**: 도메인형 패키지 구조를 잡고 User 엔티티와 JPA 설정을 만들었습니다.
- **인증·보안**: Spring Security 기반 일반·소셜 로그인과 JWT 인증을 구현했습니다. Access Token은 짧게 두고 Refresh Token으로 재발급하며, Refresh Token은 SHA-256 해시로 저장해 DB가 유출되어도 저장된 값만으로는 재발급할 수 없게 했습니다.
- **보안 개선**: Refresh Token 버그와 XSS 취약점을 수정하고, 비밀번호 90일 변경 권장, 로그인 실패 보안 이력 기록, 이메일 마스킹·형식 검증을 추가했습니다.
- **가계부**: 지출 API, AI 예상 비용 연동, 일정 연동, 페이지네이션, PDF·Excel 내보내기까지 가계부 기능 전체를 맡았습니다.
- **지도·스크랩·화면**: 카카오맵 SDK를 연동하고, 장소·여행 경로 스크랩과 전체 페이지 모바일 반응형 UI를 적용했습니다.

<br>

## ⚙️ 기술 스택

| 구분 | 기술 |
| --- | --- |
| 언어 / 프레임워크 | Java 21, Spring Boot 3.5 |
| 데이터 접근 | Spring Data JPA |
| 보안 / 인증 | Spring Security, JWT(jjwt), OAuth2 Client (카카오·구글 소셜 로그인) |
| 데이터베이스 | MariaDB |
| 생성 AI | Spring AI (Groq, Claude, Gemini) |
| 지도 / 외부 API | 카카오맵·카카오 로컬 API, 기상청 API |
| 템플릿 엔진 | Thymeleaf |
| 배포 | AWS EC2 |

<br>

## 📁 프로젝트 구조

<details>
<summary>패키지 구조 보기</summary>
<br>

```
idusw.sbb.triplinker
├─ config          보안·웹 설정, 초기 데이터
├─ global          공통 응답·예외 처리, 카카오 장소 검색, 파일 저장
└─ domain
   ├─ admin        관리자 (대시보드·통계, 회원 정지, 큐레이션, 관리자 로그)
   ├─ auth         로그인·JWT·소셜 로그인·토큰 재발급
   ├─ chat         AI 챗봇
   ├─ expense      가계부
   ├─ place        장소·장소 후기
   ├─ plan         여행 플랜
   ├─ planshare    플랜 공유
   ├─ post         커뮤니티 게시글·댓글·좋아요·스크랩
   ├─ route        AI 경로 생성·장소 교체
   ├─ system       신고·알림·조회 기록
   ├─ user         회원·마이페이지
   └─ weather      날씨 예보
```

</details>
