## 전지웅

**AI 서비스 개발자 | Python · FastAPI · Flutter | ML·DL·RAG·AI Agent로 예측·안전 웹/앱 개발**

Python 기반으로 머신러닝, 딥러닝, RAG, AI Agent를 활용한 예측·안전 분야 웹·앱 서비스를 개발했습니다.
지하철 혼잡도 예측 서비스에서는 LightGBM 모델과 관리자 대시보드를, 통학버스 안전 관리 서비스에서는 YOLO 인원 검출과 RAG 기반 대응 안내를 팀장으로서 구현했습니다.
서버는 FastAPI, 앱은 Flutter로 만들었고, 지하철 서비스는 Railway에 배포해 봤으며 통학버스 서비스는 시연 기간 동안 ngrok으로 공개했습니다.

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
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-2E8B57?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![W&B](https://img.shields.io/badge/W%26B-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

| 분야 | 기술 | 사용 경험 |
|---|---|---|
| 백엔드 | FastAPI, SQLAlchemy, MySQL | 라우터·스키마·서비스 계층을 나눠 REST API 서버 구축, 오래 걸리는 LLM 요약은 백그라운드 작업으로 처리 |
| 인증·보안 | JWT, Google OAuth, Argon2/bcrypt, Fernet | JWT 로그인과 관리자 권한 분리, 비밀번호 해시 저장, 아이 주소·위치 정보 암호화 |
| 실시간 알림 | SSE, FCM | 경고가 생기면 SSE로 화면에 바로 반영하고, FCM으로 기사·학부모에게 푸시 알림 |
| 스케줄링 | APScheduler | 14일 지난 사진 자동 삭제, 출발 예정 시각이 지나면 미출발 알림 |
| 프론트·앱 | JavaScript, Chart.js, Flutter | 관리자 통계 대시보드 구현, Flutter 앱과 FastAPI 서버 연동 |
| LLM | Gemini API, OpenAI API, LangChain(LCEL), Chroma | 법령·매뉴얼 PDF RAG(출처와 쪽 번호 표시), 경고 판단 Agent, 대화형 챗봇, Function Calling 실습 |
| 컴퓨터비전 | PyTorch, Ultralytics YOLO, OpenCV, Albumentations, W&B | 직접 촬영한 사진으로 YOLO26s 전이학습, 5-fold 교차검증으로 모델 비교, 데이터 증강·YOLO+EasyOCR 결합 실습 |
| 딥러닝 구현 | PyTorch, torchvision | MLP·CNN·RNN/LSTM·어텐션·트랜스포머(미니 GPT)·ViT 직접 구현, Grad-CAM 시각화, GAN 실습 |
| 머신러닝 | LightGBM, XGBoost, Optuna, MLflow | 7개 모델 비교, 시계열 교차검증으로 데이터 누수 방지, MLflow로 실험 관리 |
| 데이터 처리 | Pandas, NumPy, scikit-learn | 공공데이터 7종을 결합한 약 29만 행 전처리와 피처 47개 생성 |
| 데이터 라벨링 | Roboflow, Google Colab | 직접 촬영한 사진 216장 라벨링, Colab GPU로 학습 |
| 외부 API | 네이버 지도·검색·Geocoding API | 주소 검색, 좌표 변환, 앱에 정류장별 탑승 지도 표시 |
| 테스트 | unittest, FastAPI TestClient, SQLite | 서버 기능 44개 항목과 자동 테스트 41개 작성·실행, 실기기 통합 테스트 |
| 배포·협업 | Railway, Gunicorn, ngrok, Git·GitHub | Railway 배포, 기능별 브랜치 운영과 PR 리뷰·병합 |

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
- 시연 기간 동안 ngrok으로 서버를 외부에 공개해 앱·관리자 웹과 연결

`YOLO26s` `FastAPI` `MySQL` `Gemini API` `LangChain` `Chroma` `Flutter` `FCM`

<br>

**[서울 지하철 2호선 혼잡도 예측 웹 서비스](https://github.com/hjiwoong/Subway_Congestion_Prediction)**
2026.07 ~ 2026.08 · 5명 · 관리자 웹·백엔드, 모델 실험

공공데이터 7종을 결합해 주요 10개 역의 시간대별 승객 수를 예측하는 웹 서비스

- 관리자 대시보드와 관리자 API 17개 개발 (JWT 권한 분리)
- Chart.js로 예측값과 실제값 비교, 시간대별 혼잡도 시각화
- Optuna로 튜닝한 LightGBM을 최종 모델로 채택, 2025년 데이터 평가 **RMSLE 0.166**
- Railway에 배포해 서비스로 운영해 봄

`FastAPI` `MySQL` `LightGBM` `Optuna` `MLflow` `JavaScript` `Chart.js`

<br>

### Education

- 메가스터디 AI캠퍼스, 빅데이터 기반 AI활용 앱&웹 개발자(풀스택) 과정 (2025.12 ~ 2026.12)
- 광운대학교 컴퓨터공학과 (2022.03 ~ 2027.02 졸업예정, 3.74 / 4.5)

### Certificates

- 네트워크관리사 2급 (2023.06)
- 매경TEST 우수 등급 (2025.12)

### How I Work

- 같이 작업하는 걸 하나의 결과물을 만들어 가는 과정이라고 생각합니다. 결과물이 점점 구체화되는 걸 볼 때 가장 재미를 느낍니다.
- 내향적인 편이라 이를 고치려고 최종 프로젝트에서 팀장을 맡았습니다. 브랜치를 나누고 팀원들의 작업을 합치면서 각자 만든 기능을 하나의 서비스로 맞춰 갔습니다.
- AI 기능을 붙일 때는 잘 될 때보다 틀렸을 때 어떤 일이 생기는지를 먼저 확인합니다.
