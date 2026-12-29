# S04 쓰레기 줍기 정상 관절 관계 그래프 (탐색)

- 작성: 팀원 2, 2026-12-29 · Issue #8
- 방법: 팀원 4의 실패 쪽 A04와 같은 방법입니다. `g1-failure-analysis`의 `success-graphs` 명령을 쓰고, 안내는 `docs/A04_GRAPH_METHODOLOGY.md` 12절입니다.
- 상태: **탐색 결과입니다.** 그래프 공통 프로필에 합의하기 전이라, 합의한 뒤 다시 계산해야 합니다.

## 1. 무엇을 했나

`mncai/G1_Dex3_Trash_LocoManipulation`(@`353a0bf`)의 정상 에피소드에서 파지 창을 잘라 관절 그래프를 만들었습니다.
- 신호: 몸 29관절의 추종 편차 `action.wbc − observation.state`
- 관절 쌍마다 Pearson r을 계산합니다(1차 추세 제거).
- 집단 그래프: 창별 Fisher z를 같은 가중으로 평균한 뒤 r로 되돌립니다.

신호, 창, 계산, 지표 정의는 모두 실패 쪽 config에서 그대로 가져왔습니다. 이 저장소에서 새로 정한 값은 없습니다.

## 2. 결과

| 실행 | 집단·창 | 창 (포함/전체) | 창 길이(프레임) | 평균 \|r\| | 평균 군집 | 전역 효율 | 탐지 모듈성 | 모듈 수 | 모듈–부위 일치(ARI) |
|---|---|---|---|---|---|---|---|---|---|
| **주** | 64 · B | 64/64 | 168–200 (200은 55개) | 0.1822 | 0.1740 | 0.2313 | 0.1064 | 3 | 0.0945 |
| 민감도 | 64 · A | 64/64 | 224–514 | 0.1845 | 0.1874 | 0.2341 | 0.1004 | 3 | 0.1309 |
| 민감도 | 63 · B | 63/63 | 168–200 (200은 54개) | 0.1830 | 0.1758 | 0.2324 | 0.1058 | 3 | 0.0945 |

- 세 실행 모두 `results.status` PASS입니다. 점검 3개는 창이 실패 쪽 창 계산과 같은지, 창마다 406쌍인지, 노드가 29개인지입니다.
- 팀원 4가 돌린 값(12절 e)과 소수 넷째 자리까지 같습니다.
- 집단과 창
  - 정상 64는 참조 72개에서 자연 실패 후보 8개(6, 7, 24, 36, 53, 56, 73, 76)를 뺀 집단입니다.
  - 63은 여기서 32번을 더 뺀 집단입니다.
  - 창 B는 손이 닫히는 순간 기준 −1 ~ +3초입니다.
  - 창 A는 pick 단계 시작부터 최대 12초입니다.

| 실행 | run ID | `run.json` SHA-256 |
|---|---|---|
| 64 · B | `20261229T053625Z-success-graphs-n64-B-109c2071` | `82e8f8f9ba8a95e8758b083b83c150a47b0d2174c0d636120774652305f05c5d` |
| 64 · A | `20261229T053641Z-success-graphs-n64-A-d7b8d98a` | `d8b68b0c8aa82397efe7a9a0a4a60dc127118c00d70e13be0f9846e006b5b685` |
| 63 · B | `20261229T053647Z-success-graphs-n63-B-13025998` | `146576cec8661286006df3fe95d1e68b018e4200b6db90a635bfeb9d1b1cfcdc` |

## 3. 이 폴더의 파일

이 저장소는 공개이므로 **요약 수치만** 둡니다. 팀 규칙에 따라, 창 목록·창별 특성·집단 그래프 같은 파생 데이터는 저장소 밖에 두고 경로와 SHA-256으로만 가리킵니다(PR #9 리뷰, 2026-12-29).

| 파일 | 내용 |
|---|---|
| `<run ID>/summary.json` | 창 수, 노드·쌍 수, 집단 그래프 평균 \|r\|, 지표 요약 |
| `<run ID>/group_graph_features.csv` | 집단 그래프의 전체 지표 |
| `<run ID>/run.paths_masked.json` | 명령이 만든 `run.json`의 **경로를 가린 사본**입니다. 로컬 절대 경로를 `~/`, `<g1-success-analysis>`, `<g1-failure-analysis>`로 바꿨고, 해시와 나머지 값은 원본과 같습니다. 원본 `run.json`의 SHA-256은 2절 표에 있습니다 |
| `S04-20261229-success-graphs.run.json` | 이 저장소의 실행 기록(`team-run` 계약)입니다. 입력 해시, 코드 커밋, 설정, 기대값 대조 결과가 들어 있습니다 |

**저장소 밖에 둔 것** (로컬 `outputs/S04/A04/<run ID>/`, 파일별 SHA-256은 각 `run.json`의 `generated_files`에 있음)
- 원본 `run.json`
- `windows.csv`: 창 목록과 pick 경계
- `window_edges.csv`: 창마다 406쌍의 r과 Fisher z
- `window_features.csv`: 창별 그래프 특성
- `group_r_*.csv`, `group_communities.csv`: 집단 그래프 행렬과 탐지 모듈
- `gephi/`, `gexf/`: 공통 계약 형식과 Gephi 그림용 파일
- 세 run 폴더는 통째로 팀원 4에게 따로 전달합니다. 묶음은 `s04_success_graphs_runs_2026-12-29.zip`, SHA-256 `50f1b76b…`입니다.

## 4. 해석할 때 주의할 점

- **관계 해석은 "관측된 공변"까지만 합니다.** 추종 편차의 상관이고, 원인이 아닙니다. 다리 목표가 조작자 자세를 따르는 제어 모드에서는 제어기 입력의 공변이 섞일 수 있습니다.
- A04 문서 11-3절 기준을 실패 쪽에서 통과하지 못한 지표는 **기술적 요약으로만** 씁니다. 탐지 모듈성, 모듈 수, 모듈–부위 일치, 기준 그래프 거리가 여기에 해당합니다.
- 정상 64 대부분은 표본 검수와 다시 잡기 전수 검수로 인정한 것입니다. 에피소드마다 영상을 본 것은 아닙니다.
- 32번은 창 B 안에서 쥔 물체가 불확실해 63 민감도로 따로 봤습니다. 주 결과와 거의 같습니다.
- 창 B의 길이는 168–200프레임으로 다릅니다. 창 길이를 공변량으로 봅니다.

## 5. 재현

- 입력은 저장소 밖 `~/.local/share/humanoid-motion-lab/success-inputs/`에 있습니다.
  - `episodes.jsonl`(`681ffce0…`), `standardized_joint_series.parquet`(`351859eb…`), `frame_channels.parquet`(`9ce2a625…`), 데이터셋 `LICENSE`
  - 중간 파일 두 개는 팀원 4의 A02·T1-0 산출물로, 2026-12-29에 공유 드라이브로 받았습니다(`SHA256SUMS` OK).
- 코드: `g1-failure-analysis` 브랜치 `analysis/a04-failure-relations-exploratory` @ `b326e28`
  - 수정하지 않았고, 깨끗한 작업 트리에서 실행했습니다.
- 엔진: `~/g1-graph-core` @ `c9d55a8`
- 설정: `configs/s04/*.json`. 실행 전에 커밋 `d7d1682`로 고정했습니다.

```bash
cd ../g1-failure-analysis
for c in success_graphs success_graphs_window_a success_graphs_n63; do
  uv run --locked python -m g1_failure success-graphs \
    --config ../g1-success-analysis/configs/s04/$c.json \
    --data-dir ~/.local/share/humanoid-motion-lab/success-inputs \
    --output-root ../g1-success-analysis/outputs/S04
done
```

## 6. 인계

- 팀원 4에게 세 run ID와 `run.json` SHA-256을 전달합니다(위 표).
- 팀원 4는 이 결과로 A05 상호작용 분석(11-2절 M1·M2)을 합니다.
  - 정상 쪽 값은 run 폴더의 `window_edges.csv`와 `window_features.csv`에서 나옵니다.
  - 시점 맞춤에는 `windows.csv`의 pick 경계 열을 씁니다.
  - 팀원 4의 고정 config(`configs/a04_interaction_exploratory.json`, 04de905)는 64·B 폴더만 실행에 씁니다. 64·A와 63·B 폴더는 해시 대조만 합니다.
