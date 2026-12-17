# 안녕하세요, 신선한입니다 👋

### AI를 이해하고, 데이터로 검증하는 **AI 서비스 기획자**

> 좋은 AI 서비스는 모델 성능만으로 완성되지 않는다고 생각합니다.
> **사용자 문제를 정의**하고, **AI가 들어갈 자리를 설계**하고, **실제 데이터로 AI가 믿을 만한지 검증**하는 사람이 되고 싶습니다.

🎯 **희망 직무**: AI 서비스 기획자 (AI PM)
🎓 국립한국교통대학교 소프트웨어 전공 · 기계학습, 고급인공지능(신경망·Transformer) 수강

---

## 💪 핵심 역량

| 역량 | 이렇게 해 봤습니다 |
|---|---|
| **① AI가 풀 문제 정의** | 채용 시장의 '너무 가볍거나 너무 무거운' 양극화를 **AI 면접관**으로 풀고자 기획 ([LiteView](https://github.com/tlstjsgks71-design/liteview)) · 암표·대리 입장을 **얼굴 인증**으로 막는 아이디어 제안 ([Face Pass](https://github.com/tlstjsgks71-design/face-pass-pad-evaluation)) |
| **② AI 서비스 설계** | 얼굴 인증 게이트의 API 명세 초안 작성 · 증상 가중치 매칭 엔진과 응급·동점 예외 처리 설계 ([1분 셀프 진료](https://github.com/tlstjsgks71-design/one-minute-self-diagnosis)) · 영수증 OCR 자동 입력 설계 ([스마트 차계부](https://github.com/tlstjsgks71-design/smart-car-log-design)) |
| **③ AI 성능 검증** | 위조 얼굴 판별 모델을 공개 데이터셋 3종으로 평가하고, 저화질 데이터에서 성능이 낮은 원인을 찾아 고화질 데이터로 재검증한 뒤 **보안 우선으로 임계값 0.8 → 0.9 결정** |

---

## 📂 프로젝트

| 프로젝트 | 한 줄 소개 | 형태 | 내 역할 |
|---|---|---|---|
| [**Face Pass**](https://github.com/tlstjsgks71-design/face-pass-pad-evaluation) | 얼굴 인증 기반 스마트 티켓·고속 통과 게이트 | 4인 캡스톤 | 아이디어 제안, API 명세 초안, 위조 판별(PAD) 평가와 임계값 결정 |
| [**1분 셀프 진료**](https://github.com/tlstjsgks71-design/one-minute-self-diagnosis) | 체크박스만으로 예상 질환과 민간요법을 알려 주는 모바일 앱 | 개인 | 요구 분석 → 아키텍처·백엔드 설계 → UI 설계 → Flutter 앱 구현 |
| [**LiteView**](https://github.com/tlstjsgks71-design/liteview) | AI 면접관 기반 비동기 온라인 면접 플랫폼 | 2인 창업 기획 | 서비스 기획, 피치덱, 웹 프론트 공동 구현 ([데모](https://tlstjsgks71-design.github.io/liteview/)) |
| [**스마트 차계부**](https://github.com/tlstjsgks71-design/smart-car-log-design) | 주유·정비·여행 기록 앱 분석·설계 | 개인 | 요구사항 명세, DFD, 자료사전, 기능도, ERD |

---

## 🛠️ 사용해 본 기술

**기획·설계** &nbsp; 요구분석명세서 · 시스템 아키텍처 · REST API 명세 · ERD · DFD · 피치덱

**개발** &nbsp;
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**데이터·AI** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**협업·도구** &nbsp;
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white)
AI 도구(Claude, Gemini)로 문서 초안과 평가 코드를 빠르게 만들고, 결과는 직접 검토·판단합니다.

---

## 🌱 일하는 방식

- **정상 흐름보다 예외부터**: 응급 상황, 동점, DB 장애처럼 "잘못될 수 있는 경우"를 먼저 정의합니다.
- **AI는 숫자로 믿는다**: "잘 되는 것 같다" 대신 APCER·BPCER·EER 같은 지표로 확인하고, 결과가 나쁘면 데이터부터 의심합니다.
- **AI는 틀릴 수 있다는 전제로 설계**: 의료 앱에는 면책 조항과 응급 분기를, 얼굴 인증에는 품질 검사와 재시도를 함께 넣었습니다.
- **한 일과 안 한 일을 구분**: README마다 구현한 것과 설계만 한 것, 내 역할과 팀 역할을 나눠 적었습니다.
