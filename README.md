## 전지웅 | Full-stack Developer

컴퓨터공학 전공과 1년간의 국비교육으로 화면, 서버, DB, AI 연동까지 직접 만들어 본 신입 개발자입니다.
객체 검출과 LLM을 활용한 '어린이 통학버스 미하차 방지' 서비스를 팀장으로서 개발했습니다.

- Email: jiwoong0353@naver.com

<br>

### Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-2E8B57?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

<br>

### Projects

**[어린이 통학버스 미하차 방지 AI 서비스](https://github.com/hjiwoong/school-bus-safety)**
2026.10 ~ 2026.11 · 4명 · 팀장 (서버·DB, AI 모델 학습·연동, 앱·웹 통합)

운행이 끝난 뒤 차량 내부 사진으로 남은 인원을 확인하고, 의심 상황을 기사와 학부모에게 알리는 서비스

- 직접 촬영한 사진 216장으로 YOLO26s 전이학습, 테스트에서 인원 ±1명 이내 98.5%
- 검출 결과를 '미하차 의심'과 '확인 필요' 두 단계로 나눠 빈 차 오경보 3건 → **0건**
- 법령·매뉴얼 PDF를 조문 단위로 나눈 RAG, 경고 판단 Agent, 챗봇 개발
- FastAPI 서버와 SSE 실시간 경고, FCM 푸시 알림 구현
- 팀원 PR 30여 건 리뷰 및 병합

`YOLO26s` `FastAPI` `MySQL` `Gemini API` `LangChain` `Chroma` `Flutter` `FCM`

<br>

**[서울 지하철 2호선 혼잡도 예측 웹 서비스](https://github.com/hjiwoong/Subway_Congestion_Prediction)**
2026.07 ~ 2026.08 · 5명 · 관리자 웹·백엔드, 모델 실험

공공데이터 7종을 결합해 주요 10개 역의 시간대별 승객 수를 예측하는 웹 서비스

- 관리자 대시보드와 관리자 API 17개 개발 (JWT 권한 분리)
- Chart.js로 예측값과 실제값 비교, 시간대별 혼잡도 시각화
- Optuna로 튜닝한 LightGBM을 최종 모델로 채택, 2025년 데이터 평가 **RMSLE 0.166**
- Railway 배포

`FastAPI` `MySQL` `LightGBM` `Optuna` `MLflow` `JavaScript` `Chart.js`

<br>

### Education

- 메가스터디 AI캠퍼스, 빅데이터 기반 AI활용 앱&웹 개발자(풀스택) 과정 (2025.12 ~ 2026.12)
- 광운대학교 컴퓨터공학과 (2022.03 ~ 2027.02 졸업예정, 3.76 / 4.5)

### Certificates

- 네트워크관리사 2급 (2023.06)
- 매경TEST 우수 등급 (2025.12)
