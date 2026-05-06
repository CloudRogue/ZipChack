
<img width="1738" height="1018" alt="image" src="https://github.com/user-attachments/assets/ef70cd03-4603-4c62-9acd-916ed528da38" />


# Zip-Chak Repository

> 청년 주거 정책 매칭 서비스 **집착(Zip-Chak)**  
> 흩어진 청년 주택 공고를 한 곳에 모으고, 사용자 온보딩 데이터를 기반으로 맞춤 공고 탐색과 지원 자격 진단을 제공하는 서비스입니다.

<br>

## Repository

| 구분 | Repository | 담당자 |
|---|---|---|
| Frontend | https://github.com/CloudRogue/FE | 이민제, 이승헌, 진현진 |
| Main Backend | https://github.com/CloudRogue/BE | 안지철, 신수호, 안희건 |
| Ingest Backend | https://github.com/CloudRogue/seoul-housing-ingest-BE | 신수호 |
| Nginx | https://github.com/CloudRogue/nginx | 안희건 |
| AI | https://github.com/CloudRogue/AI | 안지철 |

<br><br>


## 개요

### Frontend

사용자 화면과 관리자 화면을 담당합니다.

- 온보딩 화면
- 공고 리스트 및 상세 화면
- 지원 자격 진단 결과 화면
- 지원 관리 화면
- 관리자 검수 화면

<br>

### Main Backend

서비스의 핵심 API와 데이터를 관리합니다.

- 사용자 인증 및 계정 관리
- 온보딩 데이터 관리
- 공고 데이터 관리
- 맞춤 공고 조회
- 관심 공고 및 지원 관리
- 관리자 공고 검수 API
- AI 서버 및 수집 서버 연동

<br>

### Ingest Backend

외부 공고 데이터를 수집하고 메인 서버로 전달합니다.

- MyHome 공공임대/공공분양 공고 수집
- SH RSS 공고 수집
- Redis 기반 신규 공고 감지
- 신규 공고만 메인 서버 ingest API로 전송

<br>

### Nginx

서비스 트래픽 진입점을 담당합니다.

- 프론트엔드/백엔드 단일 도메인 라우팅
- API 요청 프록시
- 서비스 간 라우팅 설정
- 배포 환경에서의 리버스 프록시 구성

<br>

### AI

공고 문서 분석과 자격 진단을 담당합니다.

- LH/SH 공고 PDF 수집
- OpenAI 기반 공고 내용 분석
- 온보딩 질문 답변 초안 생성
- 사용자 답변 기반 지원 자격 진단

<br><br>

## 기술 스택

| 구분 | 기술 |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS, Zustand, TanStack Query |
| Backend | Java, Spring Boot, JPA, QueryDSL |
| AI | Python, FastAPI, OpenAI API |
| Database | MySQL, PostgreSQL, Redis |
| Infra | Docker, AWS ECS, EC2, RDS, ElastiCache, ECR, Nginx |
| CI/CD | GitHub Actions |

