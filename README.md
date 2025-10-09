# 📌 BNK Project02 – Open AI를 활용한 은행상품 판매사이트 구축

> 펀드 상품 판매 프로세스(가입·관리·리뷰)를 실제 금융 서비스 흐름으로 구현한 플랫폼  
> OpenAI를 통한 리뷰 감성 분석·추천과 관리자 통계 자동화 기능을 포함

---

## 📖 프로젝트 개요
**BNK Project02**는 은행의 펀드 판매 시스템을 모사하여  
**입출금 계좌 개설 → 고객확인의무(CDD) → 상품 가입 → 리뷰/추천/관리**까지의 전체 판매 여정을 구현한 프로젝트입니다.  

1차 프로젝트에서 개발된 관리자 시스템을 확장해  
- **실제 판매 기능(계좌, 투자, 환매 등)**  
- **AI 기반 리뷰 분석/추천 시스템**  
- **배치 서버를 통한 자동 데이터 수집**  
을 통합했습니다.

---

## 🧠 기술 스택
| 구분 | 기술 |
|------|------|
| **Backend** | Java 21 · Spring Boot 3.5 · JPA(Hibernate) · Lombok · OpenAI API |
| **Frontend(Web/App)** | Flutter (WebView + Native), HTML5, CSS3, JavaScript |
| **Database** | MariaDB |
| **Batch** | Spring Batch, Scheduler |
| **빌드 도구** | Gradle |
| **IDE/도구** | IntelliJ IDEA · Android Studio · GitHub · Notion |

---

## 🧩 담당 역할 (이지용)
### 🎯 사용자 화면 (User)
| 기능 | 설명 |
|------|------|
| **펀드 홈 (UI-02)** | Flutter WebView 기반 펀드 메인 화면 설계.<br>추천/인기 펀드, 검색 UI 구성. |
| **펀드 상세 (USER-03)** | 집합투자규약, 투자설명서, 간이투자설명서 등 **공시문서 다운로드 기능** 구현. |
| **펀드 MBTI (UI-05)** | 성향 기반 퀴즈형 설문, 결과 시각화 및 맞춤 펀드 추천. |
| **펀드 이용 가이드 (UI-06)** | Web 기반 가이드 페이지로 가입/해지 절차 안내. |
| **FAQ (UI-08)** | 관리자 페이지와 연동된 WebView FAQ 목록 구현. |
| **마이페이지 (UI-09)** | Flutter 네이티브 사용자 정보 표시, JWT 인증 기반 토큰 연동. |
| **펀드 목록 (UI-10)** | 가입 가능한 펀드 리스트 및 상세 진입 구성. |
| **보유 현황 (USER-09)** | 사용자의 보유 펀드 리스트, 수익률, 평가금액 표시.<br>해지 상품은 별도 섹션 분리. |
| **입출금 내역 (USER-10)** | 입금/환매 내역 조회, 기간 검색, **엑셀 다운로드 기능** 구현. |

---

### 🧾 관리자 시스템 지원
- **FAQ 관리 연동 (조회/등록/수정/삭제)**  
- **AI 리뷰 분석 결과 반영을 위한 관리자 통계 데이터 포맷 설계 협업**  
- **사용자 행동 기반 추천 데이터와 대시보드 연동 테스트**  

---

### ⚙️ 시스템 구조
- **JWT 인증 연동**  
  - Flutter ↔ Spring Boot 간 WebView 토큰 자동 주입  
  - 로그인/자동 로그인 통합 처리  

- **Batch 서버 협업**  
  - 펀드 기준가 스크래핑 및 자동 데이터 갱신 테스트  

---

## 📊 핵심 기여 포인트
1. **펀드 관련 주요 사용자 기능(상세·보유·입출금)을 전담**  
2. **Flutter와 Spring Boot 연동 구조 설계** – JWT 인증 및 Native 통합  
3. **Native 기반 공시문서 다운로드, FAQ/가이드 등 콘텐츠형 페이지 개발**  
4. **Excel Export 기능 및 금융 데이터 표 시각화 UI 구현**  
5. **관리자 통계·리뷰 감정분석 연동을 위한 데이터 구조 협업 설계**

---

## 📽️ 시연 영상
🎥 [YouTube Demo](https://www.youtube.com/watch?v=qDJmfQTorm8)

---

## 📎 참고 자료
- **Notion**: 프로젝트 정의서 및 ERD / 요구사항 명세  [https://www.notion.so/Project02-Open-AI-27e41c8f0e8a8070bbcbc75d69617fa9?source=copy_link]
- **GitHub Repository**: [BNK Project02](https://youtu.be/eSpsAXou_bc?si=d0lpXEXvSpJr3TAl)

---

> 💬 “실제 은행의 펀드 판매 절차를 반영하여, 사용자와 관리자가 모두 체감할 수 있는 금융 서비스 흐름을 구현했습니다.”
