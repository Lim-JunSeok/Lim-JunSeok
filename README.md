# 안녕하세요, 임준석입니다 👋

**제조·물류 현장의 데이터로 "왜 생겼는가"를 찾고, 현장에서 쓸 수 있는 기준과 모델로 연결하는 데이터 분석가**를 목표로 합니다.

- 🎓 산업경영빅데이터공학 전공 · 청년 AI·Big Data 아카데미 수료
- 📜 ADsP (데이터분석 준전문가)
- 🔍 관심 분야: 품질 불량 원인 분석, 예지보전, 물류 최적화, 센서 데이터 분석

---

## 🛠 Tech Stack

| 분야 | 도구 |
|---|---|
| Language | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| Data & Stats | ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square) |
| Machine Learning | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square) ![XGBoost](https://img.shields.io/badge/XGBoost-EB5B25?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) |
| Optimization & Geo | ![PuLP](https://img.shields.io/badge/PuLP-MILP-2E7D32?style=flat-square) ![Folium](https://img.shields.io/badge/Folium-77B829?style=flat-square&logo=leaflet&logoColor=white) |
| Visualization & Web | ![matplotlib](https://img.shields.io/badge/matplotlib-11557C?style=flat-square) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) |

---

## 📂 Projects

### 🏭 제조 품질

| 프로젝트 | 내용 | 핵심 기법 |
|---|---|---|
| [**STS304 M형 결함 저감**](https://github.com/limjun3993-source/sts304-defect-analysis) | 23,606코일의 3개 공정 데이터로 불량률 2.66% 급증 원인을 나누고 조업 기준·예측 모델 제안 (9월 시험 AUC 0.863) | Mantel-Haenszel 층화, 변화점 탐지, LightGBM + SHAP |
| [**후판 SCALE 불량 분석**](https://github.com/limjun3993-source/plate-scale-defect-analysis) | 현장 가설 검증으로 불량 판별조건 4가지를 찾고, 시간순 검증 분류모델(재현율 98%)과 점검 방안 제시 | 가설 검정, 작업일 묶음 CV, 민감도 분석 |
| [**예지보전 대시보드**](https://github.com/limjun3993-source/predictive-maintenance) | 설비 센서 이상 탐지를 실제 고장 데이터와 무작위 대조군으로 검증하고, AI 조치 설명을 붙인 대시보드 | rolling z-score, 대조군 검증, Next.js |

### ⌚ 센서 · 행동 인식

| 프로젝트 | 내용 | 핵심 기법 |
|---|---|---|
| [**스마트워치 SOP 이탈 탐지**](https://github.com/limjun3993-source/smartwatch-sop-deviation-detection) | 손목 센서만으로 작업 순서 누락·뒤바뀜을 브라우저에서 판독 (처음 보는 사람 오경보 0/7) | 특징 추출, ExtraTrees, 사람 단위 분리 평가 |

### 🚚 물류 · 도시

| 프로젝트 | 내용 | 핵심 기법 |
|---|---|---|
| [**대전 물류거점 입지 최적화**](https://github.com/limjun3993-source/daejeon-logistics-hub-optimization) | 트램 공사 중·개통 후 두 시나리오 모두에서 약 90% 커버리지를 유지하는 강건 후보지 도출 | 공공 API 수집, Robust MCLP (minimax regret) |
| [**이상기후 배송지연 위험도 예측**](https://github.com/limjun3993-source/daejeon-delivery-delay-risk) | 기상·교통 데이터로 배송지연점수를 설계하고 도로별 위험도 예측·리스크 지도 작성 | XGBoost, RandomForest, Folium |

---

## 💡 분석할 때 지키는 원칙

- **상관과 인과를 구분합니다.** 다른 조건을 맞춘 뒤에도 남는 인자만 원인 후보로 봅니다.
- **시간 순서를 지켜 검증합니다.** 과거로 학습하고 미래로 평가하며, 평가 데이터는 마지막에 한 번만 봅니다.
- **그럴듯한 숫자를 의심합니다.** 무작위 대조군과 비교하고, 가정치는 실측으로 바꾸고, 결과는 실제 주소나 현장 조건으로 다시 확인합니다.
- **한계를 먼저 적습니다.** 데이터로 확인할 수 없는 것은 확인할 수 없다고 씁니다.
