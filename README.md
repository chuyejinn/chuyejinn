# Hi, I'm Yejin Chu 👋

Backend Developer × LLM  
Java · Spring Boot · AWS · OpenAI API

서비스 흐름을 이해하고, 문제의 원인을 찾아 개선합니다.  
Spring Boot로 안정적인 API를 만들고, LLM을 서비스 기능으로 연결합니다.

🔗 **Portfolio** — https://my-dev-portfolio-one-omega.vercel.app

---

## Now

**NVIDIA AI CAMPUS · AI코어 엔지니어 AX과정** (진행 중, 2027.04 수료 예정)  
LLM · AI Agent · Computer Vision · RAG를 배우며 백엔드 경험 위에 AI 기능 구현 역량을 더하고 있습니다.

---

## Main Projects

### HOSPIN

증상 기반 진료과 추천과 병원 예약을 연결하는 의료 웹 서비스 · 백엔드 설계·개발 전담 (2025.03 – 2025.11)

- 인증·예약·진료기록 등 **REST API 19개** 설계·구현
- 환자·의사·병원 관리자 역할별 **JWT 인증·인가**
- 요청 흐름을 추적해 권한 검증의 중복 조회를 제거, **인증 처리 시간 0.7s → 0.5s (약 30% 개선)**
- AWS EC2 / RDS 배포, Swagger 기반 API 문서화

Tech Stack  
Java · Spring Boot · JPA · MySQL · JWT · Swagger · AWS EC2 · AWS RDS

---

### OLIVE YOU

7일 피부 기록과 얼굴 사진·날씨를 분석해 맞춤 스킨케어 루틴을 추천하는 AI 뷰티케어 서비스 · 4인 팀, 3일 (2026.11)

- **OpenAI Tool Calling**으로 자연어 지역 입력을 날씨·대기질 API 호출로 연결
- 함수 스키마와 호출 강제 설정으로 모델 응답 형식 고정
- 피부 지표 7개를 증상으로 변환하고 날씨·개인 패턴으로 루틴 결정 (**10개 조건 10/10 일치**)
- Gradio 기반 모바일 반응형 UI 디자인

Tech Stack  
Python · OpenAI API · Gradio · Open-Meteo API · REST API

---

### Festival MBTI Web

학교 축제 부스에서 실제 운영한 성격유형 추천 웹 서비스 (2025.05)

- 기획부터 개발, QR 배포, 현장 운영까지 혼자 진행 — **축제 기간 300명 이상 참여**
- 8문항 · 4지선다 응답으로 16가지 유형 계산
- 이후 점수 계산 로직 분리, 회귀 테스트 추가, Netlify 정적 배포로 재정리

Tech Stack  
Spring Boot · Thymeleaf · JavaScript · Netlify

---

## Tech Stack

Backend  
Java 17 · Spring Boot 3 · JPA · Gradle

Database  
MySQL · H2

API & Security  
REST API · JWT · Swagger

AI & LLM  
OpenAI API · Tool Calling · Python · Gradio

Infrastructure  
AWS EC2 · AWS RDS · Docker

Tools  
Git · GitHub · IntelliJ IDEA

---

## Contact

- Email: chuyejin0403@naver.com
- Portfolio: https://my-dev-portfolio-one-omega.vercel.app
