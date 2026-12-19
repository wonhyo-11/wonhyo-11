# 윤홍민  ·  Hongmin Yoon

전자전기공학을 공부하며 로봇과 접근성 보조기기를 만듭니다. 시뮬레이션과 실제 설계 사이의 차이, 화면 구성이 달라질 때 생기는 인식 오류에 관심이 있습니다.

[로봇 동작](https://github.com/wonhyo-11/sesame-motion-learning)　·　[키오스크 인식](https://github.com/wonhyo-11/seeosk-ui-detection)　·　[센서 분석](https://github.com/wonhyo-11/lng-cooling-sensor-analysis)　·　[음성 처리](https://github.com/wonhyo-11/subtitle-studio)　·　[방문요양](https://github.com/wonhyo-11/kkudeok-openrouter)

## 두 가지 실험

| [Sesame · 4족 보행 로봇](https://github.com/wonhyo-11/sesame-motion-learning) | [SeeOSK · 키오스크 접근성](https://github.com/wonhyo-11/seeosk-ui-detection) |
|---|---|
| [![네 가지 로봇 동작 시뮬레이션](https://raw.githubusercontent.com/wonhyo-11/sesame-motion-learning/main/motions.gif)](https://github.com/wonhyo-11/sesame-motion-learning) | [![메뉴 카드와 아이콘의 탐지 오류 비교](https://raw.githubusercontent.com/wonhyo-11/seeosk-ui-detection/main/comparison.png)](https://github.com/wonhyo-11/seeosk-ui-detection) |
| **10cm가 목표인데 23cm를 걷고도 왜 실패했을까?** 마찰과 질량을 바꿔 가며 다섯 동작을 35회 평가했습니다. | **주문 가능한 메뉴를 전부 찾으면 충분할까?** 새로운 격자 화면에서 품절 메뉴까지 선택하는 문제를 발견했습니다. |
| MuJoCo · CEM · Python | YOLO26n · ONNX Runtime · OpenCV |

두 저장소에서 실험별 기록과 분석 코드를 공개합니다. Python 표준 라이브러리만으로 저장된 결과를 다시 계산할 수 있습니다.

## 데이터 분석과 검증 코드

| 프로젝트 | 확인한 문제 | 직접 살펴보기 |
|---|---|---|
| [LNG 냉각 실험](https://github.com/wonhyo-11/lng-cooling-sensor-analysis) | 같은 30분 로그의 평균 온도가 69.74°C에서 74.56°C로 바뀐 이유를 필터별로 추적했습니다. | [9개 실험의 단계별 수치](https://github.com/wonhyo-11/lng-cooling-sensor-analysis/blob/main/outputs/filter_stages.csv) |
| [Subtitle Studio](https://github.com/wonhyo-11/subtitle-studio) | 번역문이 순서를 바꿔도 원래 시간을 복원하고, 번호가 중복되면 출력을 중단합니다. | [자막 무결성 테스트](https://github.com/wonhyo-11/subtitle-studio/blob/main/tests/test_integrity.py) |
| [끄덕](https://github.com/wonhyo-11/kkudeok-openrouter) | 방문요양 메모를 기반으로 제안된 복지사업과 인용 근거를 검증합니다. | [모의 추천 테스트](https://github.com/wonhyo-11/kkudeok-openrouter/blob/main/backend/tests/test_discovery.py) |

## 제작과 협업

- **2026 전자전시회 최우수상** · Sesame — 본체 재설계, 관절 보정, 동작 실험 및 팀 펌웨어 연동
- **2026 국립재활원 보조기기 해커톤 심사위원인기상** · OneGrip — 한 손 게임 입력장치 CAD 설계, 출력과 조립
- **2026 엔지니어링 공모전** · LNG 냉각 실험 — 축소 모형의 HWiNFO 센서 로그 분석
- **2026 FARMing-thon** · 끄덕 — Android 방문요양 앱과 연동하는 백엔드 및 추천 검증
