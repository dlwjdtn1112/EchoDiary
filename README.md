# EchoDiary 📝  
**기록은 데이터가 되고, 데이터는 통찰이 된다.**

EchoDiary는 사용자의 계획(Intent)과 감정·행동 기록(Diary)을 분석하여  
AI가 개인화된 피드백을 제공하는 RAG 기반 다이어리 웹 서비스입니다.

---

## 🔎 프로젝트 소개

EchoDiary는 단순 일기 작성 서비스가 아닙니다.

사용자의 과거 기록을 벡터화하여 의미 유사도를 기반으로 검색하고,  
그 결과를 바탕으로 AI가 맥락을 이해한 응답을 생성하는 구조를 설계했습니다.

- 기록 저장
- 임베딩 벡터 생성
- 벡터 기반 검색
- 맥락 반영 응답 생성

AI를 단순 호출하는 구조가 아닌,  
**RAG(Retrieval-Augmented Generation) 아키텍처를 직접 설계 및 구현**했습니다.

---

## 🛠 기술 스택

### Backend
- Java 17
- Spring Boot
- Spring Security
- MyBatis

### Frontend
- HTML / CSS / JavaScript

### Database
- MySQL (기본 데이터 저장)
- PostgreSQL + pgvector (벡터 검색)

### AI
- Spring AI
- OpenAI API
- RAG 기반 벡터 검색

### Auth
- JWT (Access / Refresh Token)

### Infra
- AWS EC2 (Ubuntu)
- Docker (PostgreSQL 컨테이너 운영)
- Embedded Tomcat

### Tool
- IntelliJ IDEA
- Git / GitHub

---

## ⚙ 주요 기능

- 회원가입 / 로그인 (JWT 기반 인증)
- 하루 계획(Intent) 작성
- 감정·행동 기록(Diary) 작성
- 기록 임베딩 벡터 저장 (OpenAI Embedding)
- 의미 유사도 기반 기록 검색 (pgvector)
- AI 요약 및 맥락 반영 피드백 생성
- 마이페이지 기록 조회

---
---
## 📊 Retrieval 성능 검증

Resona 1.0은 단순 Top-K 기반 벡터 검색이 아닌,
Threshold 기반 필터링 전략을 적용하여 Retrieval 품질을 정량적으로 검증하고 최적화했습니다.

### 🔬 실험 방식

4개 테스트 셋 구성

Threshold(0.25 ~ 0.45) 구간별 Precision / Recall / F1-score 측정

평균값 기반 최적 임계값 도출




| Threshold | F1-score  | Recall | Precision |
| --------- | --------- | ------ | --------- |
| 0.25      | 0.687     | 1.000  | 0.538     |
| 0.30      | **0.792** | 0.875  | 0.750     |
| 0.35      | 0.575     | 0.500  | 0.750     |
| 0.40      | 0.417     | 0.292  | 0.750     |
| 0.45      | 0.000     | 0.000  | 0.000     |

### 🧠 분석 결과

0.25 구간은 Recall은 높지만 Precision 저하로 과검출 발생

0.35 이상부터 Recall이 급격히 감소

0.45 구간은 의미 검색 실패 구간 확인

### 📌 F1-score 기준 최적 Threshold는 0.30
---
# 🎯 적용 전략

Top-K 검색 수행

1 - (embedding <=> vector) 기반 cosine similarity 계산

Similarity ≥ 0.30 인 기록만 LLM context로 전달

이를 통해 불필요한 context 전달을 줄이고,
맥락 정확도 및 응답 신뢰도를 개선했습니다.




---




## 🧠 Resona 1.0 (Echo AI Engine)

EchoDiary에는 자체 설계한 AI 엔진 **Resona 1.0**이 적용되어 있습니다.

Resona 1.0은 단순 LLM 호출이 아닌,  
벡터 검색을 활용한 RAG 구조 기반 개인화 AI 시스템입니다.

### 🔍 동작 흐름

1. 사용자의 질문 또는 기록 입력
2. OpenAI Embedding 모델로 벡터 생성
3. PostgreSQL(pgvector)에서 코사인 유사도 기반 검색
4. Top-K 기록 추출 및 Threshold 필터링
5. LLM에 context 전달 후 맞춤 응답 생성

### 🎯 설계 포인트

- `1 - (embedding <=> vector)` 기반 cosine similarity 계산
- Top-K + Threshold 전략 적용
- 긴 문서의 의미 희석 문제 분석
- 유사도 로그 출력 및 튜닝
- 벡터 검색과 응답 생성 로직 분리

---



## 🚀 Resona 1.5 (Chunk 기반 Retrieval 개선)

Resona 1.5는 기존 Resona 1.0의 단순 RAG 구조에서 발생하는
긴 문서 검색 정확도 문제를 해결하기 위해 Chunk 기반 Retrieval 구조를 도입한 개선 버전입니다.

기존 방식에서는 일기 전체를 하나의 벡터로 저장했기 때문에
문장이 길어질수록 의미가 희석되어 검색 정확도가 낮아지는 문제가 발생했습니다.

이를 해결하기 위해 일기를 의미 단위로 분할한 Chunk 기반 벡터 저장 구조를 설계했습니다.

### 🔍 개선 구조

일기 작성 후 텍스트를 의미 단위로 Chunk 분할

각 Chunk를 개별 Embedding 벡터로 생성

PostgreSQL(pgvector)에 Chunk 단위로 저장

질문 Embedding 생성 후 Chunk 기반 유사도 검색

유사도가 높은 Chunk만 LLM Context로 전달

### 🎯 개선 효과

긴 일기에서도 의미 단위 검색 가능

Retrieval 정확도 향상

불필요한 Context 감소

LLM 토큰 사용량 감소

RAG 응답 품질 향상




## 🚀 Resona 2.0 (2026년 12월 20일 출시예정)

Resona 2.0은 기존 RAG 구조를 확장한 차세대 AI 엔진입니다.

단순 의미 검색을 넘어  
사용자의 감정 흐름과 패턴을 분석하는 방향으로 고도화 예정입니다.

### 생활 패턴 분석형 AI 엔진

Resona 2.0은 단순 질의응답형 RAG 시스템을 넘어,
chunk를 적용하여 일기를 길게 쓴 경우에도 정확한 답변 및
사용자의 일기 데이터를 집계·구조화·분석하여
생활 패턴과 감정 흐름을 해석하는 분석형 AI 엔진입니다.

Resona 1.0이 “과거 기록을 찾아 답하는 AI”였다면,
Resona 2.0은 “기억을 분석해 인사이트를 제공하는 AI”를 목표로 합니다.
