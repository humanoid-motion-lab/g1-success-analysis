# 정상 행동 분석 로드맵

| 단계 | 입력 및 작업 | 결과와 완료 기준 |
| --- | --- | --- |
| S01 카탈로그 | Unitree 공식 카탈로그, 연구기관·벤치마크 자료를 후보로 삼고 실제 로봇·센서·정책 출처, 원본 접근·라이선스를 확인합니다. | `g1_manifest.csv`, `source_review.md`, `schema_probe.json`. 정책·명령·작업 완료 기준과 관측 근거를 확인한 경우에만 REAL_G1_SUCCESS로 분류합니다. |
| S02 표준화 | 승인 로그의 원본 순서·시간축·단위·프레임·URDF와 신호 가용성을 확인합니다. | `success_segments.parquet`와 변환 로그. 중복·결측·구간을 검증하고 원본 시계열을 보존합니다. 팀원 3에게 인계합니다. |
| S03 기초 분석 | 동일 행동·단계별 추적 오차, 속도·토크·몸통 기울기·접촉을 관측 가능 범위에서 요약합니다. | `metrics.csv`와 플롯·보고서. 유효 에피소드 수, 결측, 조건과 불확실성을 기록합니다. |
| S04 정상 그래프·Gephi | S03 승인 뒤 공통 엔진·프로필로 구조 및 정상 통계 그래프를 별도 생성합니다. | graph.json/GEXF/nodes.csv/edges.csv 해시와 Gephi import 여부, 고정 레이아웃·범례 ID를 기록합니다. |
| A05 공동 비교 | 팀원 4의 승인 실패 그래프와 원본 시계열을 사용합니다. | [비교 저장소](https://github.com/humanoid-motion-lab/g1-graph-comparison)에 적격성 및 분석 인계. 두 담당자가 공동 검토합니다. |

성공 기준·관측이 모호하면 UNKNOWN을 적용하고 영상·발표만 있으면 EVIDENCE_ONLY로 기록합니다.
실측 정상 그래프는 팀원 4와 승인한 동일 [공통 엔진](https://github.com/humanoid-motion-lab/g1-graph-core)의 버전과
SHA, 프로필 ID·버전·해시 및 고정 레이아웃을 사용합니다. 변경 시 양쪽을 재실행합니다.
Gephi는 GEXF를 열거나 Nodes/Edges를 순차 import하고 노드·엣지 수, 방향·가중치·부호를
대조합니다. 동일 좌표와 범례를 적용하고 GUI 검증 여부를 run에 남깁니다.
