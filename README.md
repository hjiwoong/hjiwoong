## 전지웅

**AI 서비스 개발자 | Python · FastAPI · Flutter | ML·DL·RAG·AI Agent로 예측·안전 웹/앱 개발**

Python 기반으로 머신러닝, 딥러닝, RAG, AI Agent를 활용한 예측과 안전 분야의 웹·앱 서비스를 개발했습니다.
지하철 혼잡도 예측 서비스에서는 LightGBM 모델과 관리자 대시보드를 만들었고, 통학버스 안전 관리 서비스에서는 팀장으로서 YOLO 인원 검출과 RAG 기반 대응 안내를 구현했습니다.
서버는 FastAPI로, 앱은 Flutter로 만들었습니다. 지하철 서비스는 Railway에 배포했고 통학버스 서비스는 시연 기간 동안 ngrok으로 공개했습니다.
1,080시간 과정의 국비교육을 우수상을 받으며 수료했습니다.

- Email: jiwoong0353@naver.com

<br>

### Tech Stack

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)](https://www.chartjs.org)
[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com)

[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org)
[![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square)](https://docs.ultralytics.com)
[![LightGBM](https://img.shields.io/badge/LightGBM-2E8B57?style=flat-square)](https://lightgbm.readthedocs.io)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![W&B](https://img.shields.io/badge/W%26B-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black)](https://wandb.ai)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)](https://www.langchain.com)
[![Gemini](https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev)
[![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white)](https://platform.openai.com)

[![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)](https://git-scm.com)
[![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)](https://railway.com)

| 분야 | 기술 | 사용 경험 |
|---|---|---|
| 백엔드 | FastAPI, SQLAlchemy, MySQL | 라우터와 서비스 계층을 나눈 REST API 서버 구축, 오래 걸리는 LLM 요약은 백그라운드 작업으로 처리 |
| 인증/보안 | JWT, Google OAuth, Argon2, Fernet | 관리자와 학부모 권한 분리, 비밀번호 해시 저장, 아이 주소 암호화 |
| 실시간 알림 | SSE, FCM | 경고가 생기면 관리자 화면에 바로 띄우고 기사와 학부모 휴대폰으로 푸시 |
| 스케줄링 | APScheduler | 14일 지난 사진 자동 삭제, 출발 시각이 지나도 운행이 없으면 미출발 알림 |
| 프론트/앱 | JavaScript, Chart.js, Flutter | 관리자 통계 대시보드 구현, Flutter 앱과 서버 연동 |
| LLM | Gemini API, OpenAI API, LangChain, Chroma | 법령과 매뉴얼 PDF로 RAG 구현(근거 쪽 번호 표시), 경고 판단 Agent와 챗봇 개발 |
| 컴퓨터비전 | PyTorch, Ultralytics YOLO, OpenCV, Albumentations, W&B | 직접 찍은 사진으로 YOLO26s 전이학습, 5-fold 교차검증으로 모델 비교 |
| 딥러닝 | PyTorch, torchvision | 수업에서 CNN, LSTM, 트랜스포머, ViT를 직접 구현하고 Grad-CAM으로 결과 확인 |
| 머신러닝 | LightGBM, XGBoost, Optuna, MLflow | 7개 모델을 비교해 LightGBM 채택, 시계열 교차검증으로 데이터 누수 방지 |
| 데이터 처리 | Pandas, NumPy, scikit-learn | 공공데이터 7종을 합친 약 29만 행 전처리와 피처 47개 생성 |
| 데이터 라벨링 | Roboflow, Google Colab | 직접 찍은 사진 216장 라벨링 후 Colab GPU로 학습 |
| 외부 API | 네이버 지도 API | 주소 검색과 좌표 변환, 앱에 정류장별 탑승 지도 표시 |
| 테스트 | unittest, FastAPI TestClient | 서버 기능 44개 항목과 자동 테스트 41개 작성, 실제 휴대폰으로 통합 테스트 |
| 배포/협업 | Railway, Gunicorn, ngrok, Git | Railway 배포, 기능별 브랜치 운영과 팀원 PR 리뷰 |

<br>

### Projects

**[어린이 통학버스 미하차 방지 AI 서비스](https://github.com/hjiwoong/school-bus-safety)**
2026.10 ~ 2026.11 / 4명 / 팀장으로 서버와 AI를 맡고 앱과 웹을 최종 통합

차량 내 아동 방치 사고는 계속 일어나지만, 기존 하차 확인 장치는 버튼만 누르면 끝나서 실제로 아이가 남아 있는지 확인할 수 없고 학부모는 장치가 제대로 작동하는지도 알 수 없다는 문제에서 시작했습니다.
운행이 끝나면 차량 내부 사진으로 남은 인원을 확인하고, 의심되는 상황을 기사와 학부모에게 바로 알리는 서비스입니다.

- 직접 찍은 사진 216장으로 YOLO26s를 학습해 테스트에서 인원 오차 1명 이내 98.5% 달성
- 애매한 검출은 '확인 필요'로 따로 분류해 빈 차 오경보를 3건에서 **0건**으로 줄임
- 법령과 매뉴얼 PDF를 조문 단위로 나눠 RAG를 만들고 경고 판단 Agent와 챗봇 개발
- 서버 기능 44개 항목과 자동 테스트 41개로 검증하고 실제 휴대폰으로 통합 테스트 진행
- 아동 사진은 14일 뒤 자동 삭제하고 볼 수 있는 사람을 제한하도록 개인정보 처리 설계
- 학부모 앱 홈 화면을 자주 쓰는 기능 위주로 한눈에 보이게 전면 수정
- 팀원 PR 30여 건을 리뷰하고 병합

[시연 영상](https://youtu.be/wSh14mea02E) / 산출물: [AI 설계서](https://github.com/hjiwoong/school-bus-safety/blob/main/docs/산출물/AI_설계서.pdf) / [AI 성능 평가 보고서](https://github.com/hjiwoong/school-bus-safety/blob/main/docs/산출물/AI_성능_평가_보고서.pdf) / [테스트 결과서](https://github.com/hjiwoong/school-bus-safety/blob/main/docs/산출물/테스트_결과서.pdf) / [API 명세서](https://github.com/hjiwoong/school-bus-safety/blob/main/docs/산출물/API_명세서.pdf)

`YOLO26s` `FastAPI` `MySQL` `Gemini API` `LangChain` `Chroma` `Flutter` `FCM`

<br>

**[서울 지하철 2호선 혼잡도 예측 웹 서비스](https://github.com/hjiwoong/Subway_Congestion_Prediction)**
2026.07 ~ 2026.08 / 5명 / 관리자 웹과 백엔드, LightGBM 모델 담당

공공데이터 7종을 합쳐 2호선 주요 10개 역의 시간대별 승객 수를 예측하는 웹 서비스입니다.

- 관리자 대시보드와 관리자 API 17개를 만들고 JWT로 관리자 권한 분리
- Chart.js로 예측값과 실제값을 비교하고 시간대별 혼잡도를 시각화
- Optuna로 튜닝한 LightGBM을 최종 모델로 채택해 2025년 데이터 기준 **RMSLE 0.166**
- Railway에 배포해 실제 서비스로 운영 (현재 서버 종료)

[시연 영상](https://youtu.be/avMtpPppTdU)

`FastAPI` `MySQL` `LightGBM` `Optuna` `MLflow` `JavaScript` `Chart.js`

<br>

### Practice

수업 실습에서 먼저 만들어 보고, 그때 익힌 구조를 팀 프로젝트에 가져가 발전시켰습니다.

- **[한강공원 주차장 혼잡도 예측](https://github.com/hjiwoong/hangang_parking)** (수업 실습)
  FastAPI 서버에 머신러닝 예측을 붙이고 Railway로 배포했습니다. 이 구조를 지하철 혼잡도 예측 프로젝트에 적용했습니다.
- **[도로 위험 감지 신고 앱](https://github.com/hjiwoong/road-hazard-detection)** (개인 실습)
  YOLO 감지와 RAG 규정 안내, Agent 자동 신고서, Flutter 앱을 혼자 구현했습니다. 이 경험을 바탕으로 통학버스 프로젝트를 설계했습니다.

<br>

### Education

- 메가스터디 AI캠퍼스 빅데이터 기반 AI활용 앱&웹 개발자(풀스택) 취업캠프 수료 (2025.12 ~ 2026.12, 1,080시간)
- 광운대학교 컴퓨터공학과 (2022.03 ~ 2027.02 졸업예정, 3.74 / 4.5)

### Awards

- 우수상, 메가스터디 AI캠퍼스 (2026.12)

### Certificates

- 네트워크관리사 2급 (2023.06)
- 매경TEST 우수 등급 (2025.12)

### How I Work

- 함께 작업하는 일을 하나의 결과물을 만들어 가는 과정이라고 생각합니다. 결과물이 점점 모양을 갖춰 가는 걸 볼 때 가장 재미를 느낍니다.
- 내향적인 성격을 바꿔 보려고 최종 프로젝트에서 팀장을 맡았습니다. 기능별로 브랜치를 나누고 팀원들의 PR 30여 건을 직접 리뷰하고 합치면서 각자 만든 기능을 하나의 서비스로 맞춰 갔습니다.
- AI 기능을 붙일 때는 잘 될 때보다 틀렸을 때 어떤 일이 생기는지를 먼저 확인합니다. 통학버스에서는 사진이 어둡거나 검출이 애매하면 '정상'으로 넘기지 않고 '확인 필요'로 분류했고, AI가 실패하면 임의로 판정하지 않고 다시 촬영하도록 만들었습니다.
