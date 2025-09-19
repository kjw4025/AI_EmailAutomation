# AI 기반 고객 문의 자동 분류 및 처리 시스템 (Make.com + Hugging Face)

본 프로젝트는 웹 폼으로 유입되는 고객 문의를 수집 → AI로 분류 → 팀별로 자동 전달(이메일/슬랙) 하는 프로토타입입니다.  
요구사항에 맞춰 Make.com을 사용해 저코드 자동화 시나리오를 구축했으며, Hugging Face Inference API의 멀티링궐 Zero-shot 분류 모델로 문의 유형을 판정합니다.

---

## 1) 사용한 기술 스택

- Make.com: 시나리오(Workflow) Webhook, HTTP, Router, Email, Slack(또는 HTTP) 모듈
- Hugging Face Inference API: `joeddav/xlm-roberta-large-xnli` (다국어 NLI, zero-shot 분류)
- 이메일 전송
  - SendGrid SMTP (Trial / Single Sender 인증 필요)   
- Slack
  - Incoming Webhook + HTTP 모듈   

---

## 2) 시스템 아키텍처

```
  A[포스트맨] -->|POST JSON| --> B[Make Webhook]
  B --> C[HTTP: Hugging Face Inference API Zero-shot 분류]
  C --> D{Router: 라벨/점수}
  D -->|영업 문의| E[Email → 영업팀]
  D -->|기술 지원| F[Email → 기술팀]
  D -->|일반 문의(폴백)| G[Slack → 운영팀 채널] 
```

---

## 3) LLM 프롬프트(분류 라벨) 설계

### 기본 아이디어
- Zero-shot 분류(NLI) 모델은 입력 문장과 후보 라벨 문구의 함의(entailment) 정도를 계산해 `labels/scores`로 반환합니다.
- 한국어 입력에 맞춰 라벨 문구도 한국어로 설계하여 의미 매칭을 높였습니다.
- 모호성/오분류를 줄이기 위해 임계값(threshold) 과 폴백(fallback) 을 사용합니다.

### 최종 요청 바디 (Make HTTP 모듈 → Request content)
```json
{
  "inputs": "{{1.message}}",
  "parameters": {
    "candidate_labels": [
      "영업 문의 (플랜, 요금제, 가격, 견적, 데모, 도입, 계약)",
      "기술 지원 (오류, 버그, 장애, 로그인 문제, 결제 실패, 접속, 속도 저하)",
      "일반 문의 (환불, 교환, 정책, 약관, 계정 관리, 기타 안내)"
    ],    
    "multi_label": false
  },
  "options": { "wait_for_model": true }
}
```

### 라우팅 규칙
- 영업: `labels[1] contains "영업 문의"` AND `scores[1] ≥ 0.6`
- 기술: `labels[1] contains "기술 지원"` AND `scores[1] ≥ 0.6`
- 일반: Fallback 라우트(조건 없음)

---

## 4) 시나리오 구성(모듈-by-모듈)

1. Webhook – Custom webhook
   - 외부에서 JSON 수신(샘플)
     ```json
     { "name": "홍길동", "email": "test@example.com", "message": "플랜 업그레이드 견적과 데모 상담 원합니다." }
     ```
2. HTTP – Make a request (Hugging Face)
   - Method: `POST`
   - URL: `https://api-inference.huggingface.co/models/joeddav/xlm-roberta-large-xnli`
   - Headers: `Authorization: Bearer {{HF_API_TOKEN}}`, `Content-Type: application/json`, `Accept: application/json`
   - Request content: 위 프롬프트 JSON
   - Parse response: Yes 
3. Router – 3
   - 영업 문의: `labels[1] contains "영업 문의"` (+ `scores[1] ≥ 0.6`)
   - 기술 지원: `labels[1] contains "기술 지원"` (+ `scores[1] ≥ 0.6`)
   - 일반 문의: Set as fallback = Yes 
4. Email – Send an email (영업/기술)  
   - SMTP 커넥션: SendGrid    
   - Subject/Content 템플릿
     - 영업
       - Subject: `[신규 영업 문의] {{1.name}}`
       - HTML:
         ```html
         <p><b>문의자:</b> {{1.name}} &lt;{{1.email}}&gt;</p>
         <p><b>내용:</b><br>{{1.message}}</p>
         <hr>
         <p>새로운 비즈니스 기회입니다. 빠른 확인 바랍니다.</p>
         ```
     - 기술
       - Subject: `[기술 지원 요청] {{1.name}}`
       - HTML:
         ```html
         <p><b>문의자:</b> {{1.name}} &lt;{{1.email}}&gt;</p>
         <p><b>내용:</b><br>{{1.message}}</p>
         <hr>
         <p>고객의 기술적인 문제 해결이 필요합니다.</p>
         ```
5. Slack – 일반 문의 
   - Incoming Webhook + HTTP     
     - Body(JSON):
       ```json
       { "text": "*[일반 문의]* {{1.name}} <{{1.email}}>\n{{1.message}}", "mrkdwn": true }
       ```   
---

## 6) 테스트 방법

1. Make에서 Run once → Wait for new data  
2. Postman으로 Webhook에 POST(JSON):
   - 영업: “견적/데모/계약…”
   - 기술: “오류/500/로그인/결제 실패…”
   - 일반: “환불/약관/요금제 설명…”
3. Execution history에서 Router 경로 확인 → 이메일/슬랙 수신 확인  

---

## 7) 문제와 해결 과정

| 문제 | 원인 | 해결 |
| HF 응답이 `Data(file)`로만 옴 | 응답이 파일로 취급 | `Accept: application/json` 추가 또는 Parse response=No → Get file content → Parse JSON |
| Gmail SMTP 거부 | Gmail 정책/Restricted | SendGrid/Mailjet SMTP 사용 또는 Gmail 모듈 + 커스텀 OAuth |
| SendGrid 550 From mismatch | From 미기재/미검증 | Advanced settings → From = Verified Sender |
| 라우터가 모두 불일치 | 조건 과도/점수 높음 | Fallback=Yes(조건 비움), threshold 조정(0.55~0.65) |

---


## 샘플 페이로드

```json
{
  "name": "영업문의테스트",
  "email": "test@example.com",
  "message": "새로 계약 진행하고 싶은데 계약서 전달 부탁드립니다. 미팅 날짜는 9월 안으로 정하고 싶습니다."
}
```

```json
{
  "name": "기술문의테스트",
  "email": "TEST@EXAMPLE.COM",
  "message": "RESTAPI 통신 시 503 에러가 납니다. 서버 측 문제인 것 같은데 확인 부탁드립니다."
}
```

```json
{
  "name": "일반문의테스트",
  "email": "TEST@EXAMPLE.COM",
  "message": "로그인이 안되는데 확인 부탁드립니다."
}
```
---

## 라이선스 / 크레딧
- Hugging Face Inference API (모델: `joeddav/xlm-roberta-large-xnli`)  
- Make.com
- (SMTP) SendGrid

