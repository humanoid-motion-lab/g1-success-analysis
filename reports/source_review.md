# S01 조사 보고서 — G1 실측 정상 후보 및 성공 근거

- Issue: [#1](https://github.com/humanoid-motion-lab/g1-success-analysis/issues/1) · 담당 팀원 2 · 검토자 팀원 3, 팀원 4
- 조사일: 2026-12-18 · 브랜치 `analysis/issue-1-source-review` (전신 재조사·정정: `analysis/issue-1-wholebody-candidates`)
- 계약: `motion-contracts` v0.1.0 DRAFT, commit `fd49afbbb3975577de5612ca28d481f4104acdb5` (임시 고정, 승인 전)
- 데이터 상태: 공개 문서와 메타데이터를 조사했습니다. 이후 승인된 표본(선별 3종의 에피소드 0·1, 총 6개)의 데이터와 영상을 확인했습니다(5.6절).
  전신 후보 재조사(2026-12-18)에서 A등급 2종의 에피소드 0·1(총 4개)을 추가로 확인했습니다(5.11절).
  원본은 저장소 밖 로컬 경로에만 두고 해시만 기록합니다. 합성 입력은 사용하지 않았습니다.

## 1. 결론

| 항목 | 결과 |
| --- | --- |
| `REAL_G1_SUCCESS` 분류 | **2건(절충안 기준, 5.12절).** ① `cloudwalk-research/gr00t-g1-grab-bottle-right-hand-105ep-v1` 전체 105개. 표본 5개가 자동 검사와 사람 영상 검수(팀원 2, 2026-12-18)를 모두 통과했습니다. ② `mncai/G1_Dex3_Trash_LocoManipulation` 정상 0~80번 중 실패 7개(6, 7, 24, 36, 53, 73, 76번)를 뺀 74개. 표본 10개가 자동 검사를 통과했고 사람 검수 9/10 성공입니다(36번 헛손질). 그 뒤 손 명령에 다시 잡기 신호가 있는 8개를 전수 검수해 6개를 헛손질·놓침 실패로 판정했습니다(2026-12-21). 실패 7개는 `REAL_G1_FAILURE`로 따로 적었습니다(5.11절). 둘 다 전신 29관절입니다. Issue #1의 엄격한 실측 기준(6번, 3절)은 절충안으로 대체했습니다. 선별 3종 표본 6개는 상반신이라 성공 후보로만 남깁니다(5.6절). |
| 최우선 후보 | ① Unitree 공식 `G1_Dex1_Assemble_Stool`, `G1_Dex1_Fold_Clothes`, `G1_Brainco_Make_Sandwich`: 카드에 "미완료 작업 에피소드 제외" 선별 절차가 명시된 유일한 3종입니다. ② RoboColosseum G1 시연 5종: 측정 관절 위치와 명령 신호가 구분되어 있고 에피소드별 하위 작업 타임라인이 있습니다. 라이선스는 미기재입니다. |
| 전신 관절 | **선별 3종과 표본 6개는 상반신(팔 14관절 + 손)만 기록합니다.** Unitree G1 462개 중 상반신만 기록하는 것은 33개이고, 425개는 다리·허리를 기록합니다(5.8절, 정정). 그 밖의 전신 출처는 RoboColosseum G1 시연·평가, `nepyope/unitree_box_move_blue_full`, `skyzos/Humanoid-Everyday-G1`, 그리고 재조사에서 찾은 `cloudwalk-research`·`mncai` 등입니다(5.11절). |
| 상자 운반·걷기 | 아직 실측 성공으로 확정한 출처는 없습니다. 걷기와 운반이 함께 있는 실측 후보로 `mncai/G1_Dex3_Trash_LocoManipulation`(걷기→무릎 꿇기→집기→운반→버리기, 정상 81개·실패 후 복구 37개 구분)을 찾았습니다(5.11절). 상자 운반은 RoboColosseum `g1-carry-box`(전신 29관절, 100 에피소드)가 가장 가깝고, 걷기만 하는 실측 데이터는 찾지 못했습니다(5.9절). |
| 실측 여부 | Unitree 공식 G1 데이터셋 카드 어디에도 "실제 로봇에서 기록"이라는 명시가 없습니다. 같은 원격조작 도구가 시뮬레이터에도 연결되므로 원격조작 수집만으로는 실측을 단정할 수 없습니다. 실제 환경이 명시된 출처는 RoboColosseum-25K의 G1 정책 평가 653건뿐인데, G1은 시행별 점수가 공개되지 않았습니다. 선별 3종 표본 6개의 영상은 실제 실내 환경으로 보이지만, 데이터셋 전체의 실측 근거로 일반화하지는 않습니다. |
| 관측 채널 | Unitree 데이터셋 12개는 관절 속도·토크 채널이 없습니다. RoboColosseum G1 평가 데이터에는 관절 속도와 팔 피드포워드 토크 명령이 있지만 측정 토크는 없습니다. 각도 단위는 어느 출처도 선언하지 않았습니다. |
| 표본 스키마 확인 | **완료(6 에피소드).** 팀장 승인에 따라 선별 3종의 에피소드 0·1을 로컬 임시 경로(결정 요청 B안)에서 확인했습니다. 시간축 30 Hz 상대 시간, 팔 관절값 rad 범위, state가 action을 약 3프레임 늦게 따라감. 그리퍼는 모터 위치(rad, 0 닫힘~5.4 열림), BrainCo 손은 0(폄)~1(쥠) 정규화값으로 Unitree 코드에서 확인했습니다. |
| S01 상태 | 조사·분류, 표본 확인, 성공 판정 완료(`cloudwalk` 105개, `mncai` 0~80번 중 실패 7개 제외 74개 확정). 다른 출처의 확정은 7절 재개 조건에 따릅니다. S02는 착수하지 않습니다. |

## 2. 조사 방법

1. Hugging Face API로 `unitreerobotics` 데이터셋 목록 전체(478개, 이 중 G1 462개)를 받았습니다.
   응답 스냅숏 SHA-256은 `4278f7ac66fbbdc8e9585a3997e818a2210db3ce323fedce35c6e81f66e9cebd`입니다.
2. G1 데이터셋 카드(README.md)를 각 리비전에 고정해 461개를 읽었습니다. 1개는 HTTP 404였습니다.
   카드에서 선별(Curation), 시뮬레이션, 작업 목표, 실측, 성공·실패 문구를 검색했습니다.
3. 계열별 대표, 선별 절차 명시, 시뮬레이션 데이터셋 12개는 카드와 `meta/info.json`을 리비전 고정으로 다시 읽고
   SHA-256을 기록했습니다(`schema_probe.json`).
4. Unitree GitHub 저장소(xr_teleoperate, unifolm-decoupled-wbt, unitree_lerobot, unitree_sim_isaaclab, unitree_ros)의
   README·라이선스와 G1 URDF 관절 정의를 확인했습니다.
5. 연구기관 자료는 웹 검색과 arXiv 초록, 공개 저장소로 확인했습니다(ASAP, LocoMan).
6. RoboColosseum Hugging Face 조직의 데이터셋 21개(이 중 G1 5개)를 확인했습니다. 목록 스냅숏 SHA-256은
   `d551dc82dc9e3f494c90c76e2628ece9fe24f78479bce543dd852ab82b6e0d02`입니다. G1 5종과 RoboColosseum-25K의
   카드·`meta/info.json`, 25K의 G1 평가 폴더 구조와 대표 폴더 1개의 `meta/info.json`을 리비전 고정으로 읽었습니다.
7. unitree.com/data 카탈로그는 브라우저에서 그려지는 페이지라 정적 요청으로는 항목이 0건이었습니다.
   연결된 Hugging Face 컬렉션 14개는 1번 목록에 포함된 Unitree 데이터셋만 담고 있습니다. 카탈로그의
   "Third-party Data" 항목은 확인하지 못했습니다.
8. 상자 운반·걷기 후보를 웹 검색과 Hugging Face 카드로 찾았고, 후보 21개의 카드·`meta/info.json`을 리비전 고정으로 읽었습니다.
9. Hugging Face에서 LeRobot 태그가 붙은 데이터셋을 `g1`(페이지 전체), `unitree`, `humanoid`로 검색해 1,097개를 모으고,
   979개의 `meta/info.json`을 읽어 성공 관련 필드와 다리 관절 유무를 확인했습니다(`schema_probe.json`의 `lerobot_hub_scan`).
10. 전신 재조사: 9번의 `meta/info.json`에서 `observation.state`뿐 아니라 모든 `observation.*` 키의 관절 이름을 확인해
   다리 관절 이름이 있는 345개를 골랐습니다. Unitree 185개와 그 밖의 272개의 카드를 리비전 고정으로 읽고, A등급 2종의
   에피소드 0·1을 받아 확인했습니다(`schema_probe.json`의 `wholebody_rescan`, `wholebody_sample_probe`, run `S01-20261218-wholebody-probe`).
11. 전신 2차 조사: LeRobot 태그 없이 26개 검색어로 Hugging Face를 다시 검색해 새 데이터셋 6,043개를 찾고, G1 관련 452개의
   `meta/info.json`, 카드, `evaluation_manifest.jsonl`을 확인했습니다(`schema_probe.json`의 `wholebody_search2`, 5.13절).

## 3. 분류 기준 (Issue #1 요약)

- `provenance=robot_measured`: 실제 물리 로봇 기록 명시, G1 구성 식별, 측정/명령 신호 구분, 시간축·단위,
  정책·컨트롤러 식별을 **모두** 문서로 확인했을 때만 씁니다. 하나라도 빠지면 `unknown`입니다.
- `REAL_G1_SUCCESS`: 위 실측 기준 + 정책·명령·작업 완료 기준 + 관측 근거가 있을 때만 씁니다.
- **2026-12-18 변경:** 공개 G1 데이터 중 위 기준을 모두 문서로 충족하는 출처가 없어, 팀원 2가 성공 판정 기준을 절충안(5.12절)으로 정했습니다. 절충안을 통과한 출처는 실제 로봇 근거(카드 문구 또는 영상)로 `provenance=robot_measured`를 씁니다.
- `access_status`: 로그를 입수하고 해시까지 확인하면 `VERIFIED_LOG`, 논문·영상뿐이면 `EVIDENCE_ONLY`,
  공개되어 있지만 아직 입수·검증하지 않았으면 `UNVERIFIED`입니다.

## 4. 후보 요약

`g1_manifest.csv`와 같은 순서입니다. 매니페스트의 `mncai` 실패 에피소드 7행(`EPISODE_6` 등)은 42번에 묶어 표에서는 뺐습니다. "관절 범위"는 `meta/info.json`의 state 필드 기준입니다. 리비전은 Hugging Face 데이터셋 commit입니다.

| # | 출처 (리비전) | 에피소드 | 카드상 로봇 | 관절 범위 | 분류 | 핵심 근거·미확인 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `G1_Dex1_Assemble_Stool` (`9e760de`) | 1000 | Unitree_G1_Dex1, 7-DoF 양팔 | 상반신(팔 14 + 그리퍼) | UNKNOWN / unknown / UNVERIFIED | 선별 절차 명시. 실측 명시·에피소드별 성공 라벨 없음 |
| 2 | `G1_Dex1_Fold_Clothes` (`f617b90`) | 1000 | Unitree_G1_Dex1 | 상반신(팔 14 + 그리퍼) | 동일 | 선별 절차 명시 |
| 3 | `G1_Brainco_Make_Sandwich` (`e396c49`) | 1000 | Unitree_G1_Brainco | 상반신(팔 14 + 손 12) | 동일 | 선별 절차 명시 |
| 4 | `G1_Dex3_BlockStacking_Dataset` (`57faa2c`) | 301 | Unitree_G1, 3지 손 | 상반신(팔 14 + 손 14) | UNKNOWN / unknown / UNVERIFIED | 작업 목표만 명시, 선별·성공 정보 없음 |
| 5 | `G1_Brainco_GraspOreo_Dataset` (`ad16b54`) | 201 | Unitree_G1_Brainco | 상반신(팔 14 + 손 12) | 동일 | 작업 설명 없음 |
| 6 | `G1_WBT_Inspire_Put_Sink_Towel` (`dc6c87a`) | 100 | unitree_g1_inspire, 전신 | 전신 29 | 동일 | 전신 29관절, 손목 순서가 URDF와 다름 |
| 7 | `G1_WBT_Brainco_Collect_Plates_Into_Dishwasher` (`fa3ebd4`) | 300 | unitree_g1_brainco | 전신 29 | 동일 | 동일 |
| 8 | `G1_WBT_Dex1_Put_Clothes_into_Washing_Machine` (`9f160f0`) | 154 | unitree_g1_dex1 | 전신 29 | 동일 | 동일 |
| 9 | `G1_WBT_SMPL_Inspire_Wipe_Toilet_With_Towel` (`8280fcc`) | 70 | unitree_g1_inspire | 전신 29(이름 `q_*`) | 동일 | 관절 이름 `q_0..` 순서 미선언, 인간 SMPL 기준 동작 포함 |
| 10 | `G1_Dex1_PickPlaceCylinder_Dataset_Sim` (`6228802`) | 204 | Unitree_G1_Gripper | 상반신 | UNKNOWN / **simulated** / UNVERIFIED | 카드에 unitree_sim_isaaclab 수집 명시 |
| 11 | `G1_Dex1_StackRygBlock_Dataset_Sim` (`7227bbf`) | 204 | Unitree_G1_Dex1_Sim | 상반신 | UNKNOWN / **simulated** / UNVERIFIED | 동일 |
| 12 | `G1_Dex1_PickPlaceRedBlock_Dataset_Sim` (`77684d6`) | 216 | Unitree_G1_Gripper | 상반신 | UNKNOWN / unknown / UNVERIFIED | 이름의 `_Sim`만 근거, 카드에 시뮬레이터 미기재 |
| 13 | ASAP 실기 rollout (arXiv:2502.01143) | — | Unitree G1 | — | UNKNOWN / unknown / **EVIDENCE_ONLY** | 논문은 실기 데이터 수집을 기술. 로그는 미공개 |
| 14 | `RoboColosseum/g1-plate-into-rack` (`27b32b7`) | 100 | unitree_g1, 29관절 | 전신 29 | UNKNOWN / unknown / UNVERIFIED | 측정 관절 위치·EE 명령 구분, 하위 작업 타임라인. 라이선스 미기재 |
| 15 | `RoboColosseum/g1-carry-box` (`b0e24f5`) | 100 | 동일 | 전신 29 | 동일 | 동일. 데이터 품질 검증을 통과한 147건 중 100건 선택 |
| 16 | `RoboColosseum/g1-fold-towel` (`4450b3f`) | 100 | 동일 | 전신 29 | 동일 | 동일 |
| 17 | `RoboColosseum/g1-load-clothes-washing-machine` (`7a3c76b`) | 100 | 동일 | 전신 29 | 동일 | 동일. 109건 중 100건 |
| 18 | `RoboColosseum/g1-hang-keys` (`aa4ec57`) | 100 | 동일 | 전신 29 | 동일 | 동일. 118건 중 100건 |
| 19 | `RoboColosseum-25K` `fine-tune/g1-*-evals` (`92ce78c`) | 653 (26개 폴더) | unitree_g1 | 29(이름 미선언) | UNKNOWN / unknown / UNVERIFIED | 실제 환경 정책 평가로 명시. 정책·체크포인트 식별 가능. G1은 시행별 점수 미포함. fps 30은 공칭값이라 매니페스트에는 null |
| 20 | `G1_WBT_Brainco_Walk_To_Table_Put_Cups_And_Rack_Plates_In_Dishwasher` (`6255fb9`) | 200 | unitree_g1_brainco | 전신 29 | UNKNOWN / unknown / UNVERIFIED | WBT. 카드에 실측·선별·성공 정보 없음. 손목 순서가 URDF와 다름 |
| 21 | `G1_WBT_Inspire_Walk_To_Table_Put_Cups_And_Rack_Plates_In_Dishwasher` (`56e2888`) | 374 | unitree_g1_inspire | 전신 29 | UNKNOWN / unknown / UNVERIFIED | WBT. 카드에 실측·선별·성공 정보 없음. 손목 순서가 URDF와 다름 |
| 22 | `G1_WBT_SMPL_Brainco_Clothes_To_Basket_And_Carry_Basket_To_Cabinet` (`6450995`) | 70 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 23 | `G1_WBT_SMPL_Brainco_Fetch_Box_To_Trolley` (`3d67835`) | 180 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 24 | `G1_WBT_SMPL_Brainco_Move_Clearing_Box_To_Dishwasher_Side` (`e6583b8`) | 70 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 25 | `G1_WBT_SMPL_Brainco_Move_The_Box_To_The_Shelf` (`bec41ec`) | 270 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 26 | `G1_WBT_SMPL_Brainco_Parcel_From_Ground_To_Conveyor_Belt` (`9268ed7`) | 80 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 27 | `G1_WBT_SMPL_Brainco_Pick_Up_The_Parcel_On_The_Ground_And_Place_It_On_The_Conveyor_Belt` (`8458c2e`) | — | — | 미확인 | UNKNOWN / unknown / UNVERIFIED | 카드 404, `meta/info.json` 없음, 라이선스 태그 없음 |
| 28 | `G1_WBT_SMPL_Brainco_Replace_Trash_Bag_And_Carry_To_Outdoor_Bin` (`482b126`) | 140 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 29 | `G1_WBT_SMPL_Brainco_Transfer_Hazard_Box` (`b62f3ee`) | 50 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 30 | `G1_WBT_SMPL_Brainco_Walk_Around_Bed_Smooth_Comforter_One_Side` (`f9925d6`) | 70 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 31 | `G1_WBT_SMPL_Brainco_Walk_To_Cabinet_Throw_Bottle_To_Trash_Close_Cabinet_Door` (`08eea3c`) | 60 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 32 | `G1_WBT_SMPL_Brainco_Walk_To_Table_Put_Cups_And_Rack_Plates_In_Dishwasher` (`8896fdb`) | 200 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 33 | `G1_WBT_SMPL_Brainco_Walk_To_Table_Put_Cups_And_Rack_Plates_In_Dishwasher_v0` (`b53e4a3`) | 200 | unitree_g1_brainco | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 34 | `G1_WBT_SMPL_Inspire_Walk_Sink_Pick_Cup_Put_Dishwasher_Close_Door` (`ae95dce`) | 70 | unitree_g1_inspire | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 35 | `G1_WBT_SMPL_Inspire_Walk_To_Table_Put_Cups_And_Rack_Plates_In_Dishwasher` (`e93531d`) | 400 | unitree_g1_inspire | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 36 | `G1_WBT_SMPL_Inspire_Walk_To_Table_Put_Cups_And_Rack_Plates_In_Dishwasher_v0` (`8d9600f`) | 400 | unitree_g1_inspire | 전신 29(이름 `q_*`) | UNKNOWN / unknown / UNVERIFIED | WBT_SMPL. 카드에 실측·선별·성공 정보 없음 |
| 37 | `nepyope/unitree_box_move_blue_full` (`7cbc461`) | 550 | unitree_g1 | 전신 29 | UNKNOWN / unknown / UNVERIFIED | "파란 상자를 테이블 사이로 왕복". action은 팔 14 + 조이스틱 4(이동 명령). 카드에 수집 환경·성공 정보 없음. 개인 업로드 |
| 38 | `skyzos/Humanoid-Everyday-G1` (`86b38ff`) | 4064 | g1 | 다리·허리 15 + 팔 14 + 손 14 | UNKNOWN / unknown / UNVERIFIED | Humanoid Everyday(arXiv:2510.08807, 실제 G1 원격조작)의 LeRobot 사본. 카드·라이선스 없음. 성공 필드 없음(`next.done`만) |
| 39 | `Pierezza/g1-arena-box0607c` (`cdca695`) | 247 | unitree_g1 | 전신 29 + 손 14 | **SIM_SUCCESS** / simulated / UNVERIFIED | Isaac Lab Arena 상자 집어 옮기기. 모든 데모가 성공 판정 통과(카드) |
| 40 | `nvidia/g1_locomanip_dataset` (`558da5b`) | — | — | 미확인(zip 1개) | **SIM_SUCCESS** / simulated / UNVERIFIED | Isaac Lab 합성 이동 조작. 성공 에피소드만 수록(카드) |
| 41 | `cloudwalk-research/gr00t-g1-grab-bottle-right-hand-105ep-v1` (`2feff19`) | 105 | Unitree G1 29-DoF + Inspire | 전신 29 + 손 14 | **REAL_G1_SUCCESS** / robot_measured / UNVERIFIED | **A등급.** 실제 로봇 원격조작, "각 에피소드는 성공한 집기 1회, 실패는 버림"(카드). 표본 5개 자동 검사·사람 검수 통과. 손 상태값 0 |
| 42 | `mncai/G1_Dex3_Trash_LocoManipulation` 0~80번 (`353a0bf`) | 81 | unitree_g1_dex3 | 전신 29 + 손 14 | **REAL_G1_SUCCESS** / robot_measured / UNVERIFIED (실패 7개 제외 74개) | **A등급, 성공 확정(실패 7개 제외).** 걷기·무릎 꿇기·운반, 정상(`trash_5phase`) 하위 집합. 하위 작업 경계 시각. 표본 10개 자동 검사 통과, 사람 검수 9/10(36번 헛손질로 실패). 다시 잡기 신호가 있는 8개 전수 검수에서 6, 7, 24, 53, 73, 76번 실패. 실패 7개는 매니페스트에 `EPISODE_<번호>` / `REAL_G1_FAILURE` 행으로 따로 적음 |
| 43 | `ETHRC-humanoid/red_cube_cardbox_all_cleaned_01_ood_filtered` (`cc6db78`) | 207 | 미기재 | 전신 29 + 손 14 | UNKNOWN / unknown / UNVERIFIED | B등급. 전신 원격조작, 품질 필터(실패 의심 포함 20개 제거). 라이선스 미기재 |
| 44 | `MLeggiero/g1-inspire-pipette-tip` (`a3a81f9`) | 68 | unitree_g1 | 팔 14 + 허리 3 + 손 12(다리는 토크만) | UNKNOWN / unknown / UNVERIFIED | B등급. 에피소드별 성공 플래그(모두 성공). 관측 상태에 다리 없음 |
| 45 | `birbirll/g1-inspire-piston-pick-place` (`16cec25`) | 102 | unitree_g1 | 팔 14 + 허리 3 + 손 12(다리는 토크만) | UNKNOWN / unknown / UNVERIFIED | B등급. "성공만 남김"이지만 기준은 재생 일치도. 관측 상태에 다리 없음 |
| 46 | `mncai/G1_Dex3_Trash_LocoManipulation` 81~117번 (`353a0bf`) | 37 | unitree_g1_dex3 | 전신 29 + 손 14 | UNKNOWN / unknown / UNVERIFIED | 일부러 실패한 뒤 복구한 에피소드(`recover_*`). 실패 구간은 `REAL_G1_FAILURE` 후보(팀원 4). 표본 미확인 |
| 47 | `untuitivist/g1-load-clothes-washing-machine-wla-evals` (`2ec83b5`) | 25 | unitree_g1 | 29(측정, URDF 순서) | UNKNOWN / unknown / UNVERIFIED | B등급. 걸어가서 옷을 세탁기에 넣는 정책 평가. **에피소드별 사람 검토 결과 성공 12 / 실패 13.** 표본 1개: 다리 움직임 확인. 라이선스 미기재("private preview") |
| 48 | `untuitivist/g1-plate-into-rack-wla-evals` (`5891ba5`) | 25 | unitree_g1 | 29 | UNKNOWN / unknown / UNVERIFIED | B등급. 걸어가서 접시 거치. 성공 2 / 실패 23. 라이선스 미기재 |
| 49 | `untuitivist/g1-carry-box-wla-evals` (`a1c7e8b`) | 25 | unitree_g1 | 29 | UNKNOWN / unknown / UNVERIFIED | 실패 후보. 상자 운반 25개 모두 실패(7단계 중 2단계 "쪼그려 앉기"에서 멈춤). 라이선스 미기재 |
| 50 | `untuitivist/g1-fold-towel-wla-evals` (`189cbcc`) | 25 | unitree_g1 | 29 | UNKNOWN / unknown / UNVERIFIED | 실패 후보. 25개 모두 실패. 라이선스 미기재 |
| 51 | `untuitivist/g1-hang-keys-wla-evals` (`2724443`) | 25 | unitree_g1 | 29 | UNKNOWN / unknown / UNVERIFIED | 실패 후보. 25개 모두 실패. 라이선스 미기재 |
| 52 | `nvidia/PhysicalAI-Robotics-GR00T-Teleop-G1` (`0d7bdd0`) | 1000 | Unitree G1 (상반신 제어) | 전신 43(다리 거의 고정) | UNKNOWN / unknown / UNVERIFIED | C등급. 실제 로봇 원격조작, CC BY 4.0. 표본 1개에서 다리 움직임 최대 0.028 rad로 온몸을 쓰지 않음. 성공 문구 없음 |
| 53 | `Zhuoling98/HELM_g1_data` (`553fb29`) | 268 | 미기재 | 전신 43 | UNKNOWN / unknown / UNVERIFIED | C등급. 집안일 여러 단계. 카드·라이선스·성공 근거 없음 |
| 54 | `NONHUMAN-RESEARCH/g1-panda-chair-demo-clean` (`dac41c9`) | 8 | 미기재 | 전신 43 | UNKNOWN / unknown / UNVERIFIED | C등급. 의자 위 인형 밀기 후 180° 돌기. 카드·라이선스 없음 |
| 55 | `NONHUMAN-RESEARCH/gr00t-g1-squat-teleop-v2-1` (`d1d28e3`) | 2 | 미기재 | 전신 43 | UNKNOWN / unknown / UNVERIFIED | C등급. 걷다가 쪼그려 앉기. 카드·라이선스 없음 |
| 56 | `theconstruct-ai/sort_packages_g1_29dof` (`1be1447`) | 23 | 미기재 | 전신 43 | UNKNOWN / unknown / UNVERIFIED | C등급. 소포 분류. 카드·라이선스 없음 |
| 57 | `theconstruct-ai/g1_real_walk_to_table` (`c9002ca`) | 14 | 미기재 | 전신 43 | UNKNOWN / unknown / UNVERIFIED | C등급. 테이블로 걷기. 카드·라이선스 없음 |

시뮬레이션 행이 `SIM_SUCCESS`가 아닌 `UNKNOWN`인 이유: 계약상 `SIM_SUCCESS`는 `outcome=SUCCESS`와 성공 근거가
필요한데, 에피소드별 성공 정보가 없습니다. 계약에는 "시뮬, 결과 미확인" 범주가 따로 없어
`data_category=UNKNOWN, provenance=simulated`로 표기했습니다(8절 팀원 3 확인 요청).

## 5. 출처별 상세

### 5.1 Unitree 공식 Hugging Face G1 데이터셋 (462개)

| 계열 | 개수 | 갱신 기간 | 형태 |
| --- | --- | --- | --- |
| `G1_Dex1_*` | 149 (이 중 `_Sim` 3) | 2025-08 ~ 2026-11 | 양팔 7-DoF + 그리퍼. 138개는 다리·허리도 기록, 11개는 상체만(5.8절) |
| `G1_Dex3_*` | 13 | 2025-09 | 양팔 + 3지 손 |
| `G1_Brainco_*` | 9 | 2025-09 ~ 2026-11 | 양팔 + BrainCo 손 |
| `G1_WBT_Inspire_*` / `G1_WBT_Brainco_*` / `G1_WBT_Dex1_*` | 29 / 29 / 1 | 2026-03 ~ 2026-10 | 전신 원격조작(다리·허리·팔·손, 베이스 자세) |
| `G1_WBT_SMPL_*` | 232 | 2026-11 ~ 2026-12 | 전신, 인간 SMPL 모션을 기준 입력으로 사용 |

- **실측 근거:** 카드 461개에서 "real robot", "physical robot", "real-world", "real G1"을 검색한 결과 0건입니다.
  - 정황 근거는 있습니다. 실물 구매 링크(Dex3 카드), 실제 카메라 구성, `unitree_lerobot`의
    "the dataset we have already recorded", 원격조작 도구가 실제 G1을 지원한다는 점입니다.
  - 그러나 `unitree_sim_isaaclab` README에 따르면 시뮬레이터는 실제 로봇과 같은 DDS 토픽을 쓰고
    `xr_teleoperate`로 원격조작 데이터를 수집할 수 있습니다. 따라서 실측 기준 1번을 충족하지 못합니다.
- **성공 근거:** `Curation` 절이 있는 카드는 3개뿐입니다(후보 1~3). 내용은 다음과 같습니다.
  > Every episode was checked by rules (data integrity, length, motion, repeated recordings) and by a
  > vision-language model asked concrete questions about the final frames; episodes with visible signs of an
  > unfinished task were excluded. … a random sample of the selection was reviewed by eye.

  데이터셋 단위 선별이며 에피소드별 성공 라벨·판정 기준·오판율은 공개되지 않았습니다. 나머지 카드에는
  선별이나 성공·실패 문구가 없습니다. `unitree_lerobot` README는 사용자에게 실패 에피소드 삭제를 권하지만,
  공개 데이터셋에 적용했는지는 기재되지 않았습니다.
- **정책·명령:** 원격조작(XR 기기)으로 수집되었습니다. 카드는 `action`을 "Robot's next action"이라고만 적고,
  목표 관절각인지 다른 명령인지는 밝히지 않았습니다(`schema_probe.json`의 `ACTION_PRESENT_SEMANTICS_UNDECLARED`).
  WBT 계열의 하체는 `unifolm-decoupled-wbt` README상 RL 정책이 다리·허리를, 외부 명령이 양팔을 제어합니다.
  다만 데이터셋별로 어떤 컨트롤러 버전을 썼는지는 기재되지 않았습니다.
- **메타데이터 불일치:** Dex3_BlockStacking 카드는 codebase v2.0, RedBlock_Sim 카드는 v2.1로 표시하지만
  두 데이터셋의 `meta/info.json`은 모두 v3.0입니다. `G1_WBT_SMPL_Brainco_Pick_Up_The_Parcel_On_The_Ground_And_Place_It_On_The_Conveyor_Belt`는
  카드가 404이고 라이선스 태그가 없습니다.

### 5.2 연구기관 자료

- **ASAP** (CMU LeCAR Lab·NVIDIA, RSS 2025, [arXiv:2502.01143](https://arxiv.org/abs/2502.01143),
  [LeCAR-Lab/ASAP](https://github.com/LeCAR-Lab/ASAP) `df5320c`, 코드 MIT)
  - 초록에 실제 Unitree G1 배치와 실기 데이터 수집(delta action model 학습용)이 명시되어 있습니다.
  - 저장소 README는 실기 데이터 수집 데모 코드(`sim2real/rl_policy/listener_deltaa.py`)만 제공합니다.
    실기 rollout 로그는 공개되지 않았습니다. → `EVIDENCE_ONLY`
  - 공개된 "ASAP motion datasets"는 AMASS·영상 기반 리타게팅 G1 모션입니다. → `HUMAN_MOTION_RETARGETED`.
    AMASS 약관이 적용되므로 실측 후보에서 제외하고 매니페스트에 넣지 않았습니다.
- **LocoMan** ([arXiv:2612.01678](https://arxiv.org/abs/2612.01678), 2026-12-01): 전신 원격조작 시연 14,510개,
  3D Gaussian Splatting 장면 렌더링과 sim-to-real 평가를 다룹니다. 초록만으로는 로봇 기종과 실측/시뮬
  구분, 데이터 공개 여부를 확인할 수 없어 매니페스트에 넣지 않았습니다. **추가 조사 필요.**
- 그 밖에 검색된 G1 sim-to-real 연구(Humanoid World, RESET, DexIC, Zero-Tracker 등)는 실기 성공률을 보고하지만,
  검색 결과로는 관절 로그 공개를 확인하지 못했습니다. 후속 조사 대상입니다.

### 5.3 RoboColosseum (Hugging Face `RoboColosseum`)

조직 데이터셋 21개 중 G1 데이터셋은 시연 5종이고, 이와 별도로 정책 평가 묶음 `RoboColosseum-25K`에 G1 폴더 26개가 있습니다.
논문: [arXiv:2611.02497](https://arxiv.org/abs/2611.02497) (25K 카드 인용 정보 기준, 본문 미확인).

- **G1 시연 5종** (carry box, fold towel, hang keys, load clothes washing machine, plate into rack; 각 100 에피소드)
  - 카드: 로봇 "Charlie"에서 2026-09-29~30 기록한 주석 시연. LeRobot v3.0, 30 Hz 격자.
  - `observation.state`(29)는 "measured joint positions"(이름 `kLeftHipPitch.q` 등, URDF와 같은 순서·손목 roll→pitch→yaw. 원본 이름 `kLeftWristyaw`는 소문자 y 오기).
    `action`(23)은 피벗 속도·자세, **명령 말단 자세**(m, rad 추정 단위 미선언), 그리퍼 트리거로 구성되어 관절 목표값이 아닙니다.
  - `language_persistent`에 에피소드별 주 작업·하위 작업 타임라인이 있어 S02 구간 경계 근거로 쓸 수 있습니다.
  - 선택 기록 `meta/selection.json`, 제외 기록 `meta/excluded_segments.json`, 검증 기록 `meta/validation.json`이 있다고 카드에 적혀 있습니다(미열람).
    "validated"는 데이터 품질 검사이며 작업 성공 판정이 아닙니다.
  - **라이선스:** 카드와 태그에 없습니다. 25K 카드가 "RoboColosseum 시연 데이터셋과 같은 Apache 2.0"이라고 적었을 뿐이라 미확정입니다.
  - 실제 로봇 기록이라는 명시는 카드에 없습니다.
- **RoboColosseum-25K, `fine-tune/g1-<task>-<model>-evals`** (26개 폴더, 653 시행, Apache-2.0)
  - 카드: "real-world policy evaluation trials … run in real rooms, recorded, and scored by people". 실측 기준 1번(실제 환경 명시)을 충족하는 유일한 출처입니다.
  - 그러나 G1 폴더는 **"per-trial scores are not included"**입니다. 성공·실패를 판정할 수 없습니다.
  - 대표 폴더 `g1-carry-box-galaxea-evals`의 `meta/info.json`: state 29(이름 미선언), velocity 29, action 39 = 베이스 명령 7 + `arm_q` 14 + `arm_tau` 14(피드포워드 토크 명령) + 그리퍼 4.
    이 구성은 `unifolm-decoupled-wbt`의 `rt/whole_body_sdk` 명령 형식과 같습니다.
  - `eval_trace` 메타: 타임스탬프가 불규칙하고 fps 30은 공칭 제어 주기입니다. 유효성 마스크가 false인 행의 0은 저장용 자리표시값입니다. 에피소드별 모델·체크포인트는 `meta/episodes/`에 있습니다(미열람).
  - 정책이 식별되고 실제 환경이 명시되어 있어 팀원 4(실패·sim-to-real)에게도 중요한 출처입니다.

### 5.4 Unitree 데이터 카탈로그 (unitree.com/data)

카탈로그는 "Unitree Open-Source Data"와 "Third-party Data"로 나뉘지만 브라우저에서 그려지는 페이지라 정적 요청으로는 항목을 읽지 못했습니다.
페이지가 연결하는 Hugging Face 컬렉션 14개는 5.1의 Unitree 데이터셋만 담고 있습니다. Third-party 항목은 브라우저로 직접 확인해야 합니다.

### 5.5 참조 자료 (데이터셋 아님)

| 출처 | 용도 | 라이선스 |
| --- | --- | --- |
| [unitree_ros](https://github.com/unitreerobotics/unitree_ros) `42af079` `robots/g1_description/` | G1 URDF/MJCF 35종(23/29 DoF, rev_1_0, 손 구성별). `g1_29dof_rev_1_0.urdf` SHA-256 `c0ae739c…ee5c8`, 가동 관절 29개 | BSD-3-Clause |
| [xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) `7e5026e` | 원격조작 수집 도구. G1 23/29 DoF, Dex1·Dex3·Inspire 지원 | Apache-2.0 (LICENSE 파일, GitHub 표시는 NOASSERTION) |
| [unifolm-decoupled-wbt](https://github.com/unitreerobotics/unifolm-decoupled-wbt) `f52d284` | WBT 컨트롤러 설명. 명령 단위 rad, N·m, m/s | Apache-2.0 |
| [unitree_sim_isaaclab](https://github.com/unitreerobotics/unitree_sim_isaaclab) `b093145` | 시뮬레이션 수집 환경 | GitHub 표시 NOASSERTION, 미확인 |
| [unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot) `41c2805` | 데이터 로딩·변환 | GitHub 표시 NOASSERTION, 미확인 |
| Unitree 공식 LAFAN1 리타게팅 데이터셋 | `unitreerobotics/LAFAN1_Retargeting_Dataset` HTTP 401로 접근 불가 | 확인 불가. 비공식 미러는 사용하지 않음 |

### 5.6 표본 확인 (선별 3종, 에피소드 0·1)

- **승인:** 팀장(팀원 4)이 2026-12-18 표본 저장 경로와 소량 표본(에피소드 1~2개) 확인을 승인했습니다. 경로는 결정 요청 B안인 저장소 밖 로컬 임시 경로이며, 승인 기록은 Issue #1에 남깁니다.
- **받은 범위:** 데이터셋마다 `data/chunk-000/file-000.parquet`의 에피소드 0·1 행과 머리 카메라(`cam_left_high`) 영상의 해당 구간입니다.
  데이터 파일은 row group이 1개라 전송 시 파일 전체(50~67 MB)를 메모리로 읽었고, 디스크에는 에피소드 0·1만 저장했습니다. 파일별 SHA-256은 `schema_probe.json`의 `sample_probe`에 있습니다.
- **스키마·값 확인:**
  - 영상 프레임 수와 데이터 행 수가 6개 모두 일치합니다.
  - `timestamp`는 에피소드마다 0에서 시작하고 간격이 정확히 1/30 s입니다. 장비 시계가 아닌 재정렬된 상대 시간으로 보입니다. 결측값은 없습니다.
  - 팔 관절 14개 값은 약 ±1.6 범위로 rad와 일치합니다.
  - **그리퍼·손 값(코드 확인):** 데이터셋에는 단위가 없어 [xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) `7e5026e`의 제어 코드로 확인했습니다.
    - Dex1(`robot_hand_unitree.py`): 그리퍼 모터 위치이며 단위는 rad입니다. 0이 닫힘, 5.4가 열림입니다. 명령은 매 단계 현재 위치 ±0.18 rad 안으로 잘립니다.
      표본에서 |action − state| ≤ 0.18인 프레임이 99.6~100%였고, action 범위가 0~5.4였습니다. 스툴 에피소드 0의 프레임 1701(5.35, 크게 벌어짐)과 3625(−0.02, 닫힘) 영상으로 방향도 확인했습니다.
    - BrainCo(`robot_hand_brainco.py`): 손가락 6개 값은 0(완전히 폄)~1(완전히 쥠)로 정규화된 값입니다. 원래 각도 범위는 엄지 0~1.52 rad, 엄지 보조 0~1.05 rad, 나머지 0~1.47 rad입니다.
    - 이 코드는 2026-11 커밋이며, 녹화 당시 쓴 버전은 데이터셋에 적혀 있지 않습니다.
  - `action`과 `observation.state`의 평균 절대차는 state를 2~3프레임 늦출 때 가장 작습니다. action은 관절 목표값, state는 이를 따라가는 위치로 해석됩니다(측정값이라는 선언은 없음).
- **성공 라벨(초안):** 처음에는 고르게 뽑은 8프레임과 마지막 프레임으로 최종 상태를 판정했습니다.
  이어서 에피소드 전체를 1초 간격(스툴은 2초 간격)으로 다시 보고, 신호로 정지 구간과 그리퍼 개폐 횟수를 확인했습니다.

| 데이터셋 | 에피소드 | 프레임 | 길이(s) | 근거 | 라벨 |
| --- | --- | --- | --- | --- | --- |
| `G1_Dex1_Assemble_Stool` | 0 | 3928 | 130.9 | 최종 프레임(2:10.9)에서 스툴이 네 다리로 똑바로 서 있음. 시작 시 부품 6개가 바닥에 놓여 있음. 전체 확인(2 s 간격 66장): 다리·가로대를 차례로 끼운 뒤 2:04~2:08에 뒤집어 세움. 낙하·사람 개입 안 보임. 최장 정지 0.3 s, 개폐 약 L 9 / R 11회 | 성공 후보 (검수 대기) |
| `G1_Dex1_Assemble_Stool` | 1 | 4449 | 148.3 | 최종 프레임(2:28.2)에서 스툴이 네 다리로 똑바로 서 있음. 전체 확인(2 s 간격 75장): 같은 순서로 조립 후 2:24~2:26에 뒤집어 세움. 낙하·사람 개입 안 보임. 최장 정지 1.1 s, 개폐 약 L 10 / R 11회 | 성공 후보 (검수 대기) |
| `G1_Dex1_Fold_Clothes` | 0 | 1052 | 35.0 | 시작 시 구겨진 상의, 최종 프레임(0:35.0)에서 접힌 상의가 오른쪽에 놓임. 전체 확인(1 s 간격 36장): 들어 올려 털기(0:07~0:09 머리 카메라 시야 크게 이동) → 펼침 → 두 번 접기 → 오른쪽에 놓음. 사람 개입 안 보임. 최장 정지 0.3 s, 개폐 약 L 4 / R 4회 | 성공 후보 (검수 대기) |
| `G1_Dex1_Fold_Clothes` | 1 | 1006 | 33.5 | 최종 프레임(0:33.4)에서 접힌 상의가 오른쪽에 놓임. 0:09.5 전후 머리 카메라 시야가 크게 바뀜. 전체 확인(1 s 간격 34장): 같은 순서(0:08~0:09 시야 이동), 0:12~0:19 여러 번 다시 잡아 펼침. 사람 개입 안 보임. 최장 정지 0.2 s, 개폐 약 L 4 / R 4회 | 성공 후보 (검수 대기) |
| `G1_Brainco_Make_Sandwich` | 0 | 479 | 15.9 | 토스터의 빵→접시, 양상추, 빵 순서. 최종 프레임(0:15.9)에서 빵-양상추-빵 샌드위치가 접시에 놓여 앞으로 밀려 있음. 전체 확인(1 s 간격 16장): 토스터의 빵 → 접시, 양상추, 두 번째 빵 → 접시를 앞으로 밂. 뒤의 사람은 앉아 있고 개입 안 함. 최장 정지 0.1 s, 개폐 약 L 1~2 / R 2~3회 | 성공 후보 (검수 대기) |
| `G1_Brainco_Make_Sandwich` | 1 | 541 | 18.0 | 최종 프레임(0:18.0)에서 샌드위치가 접시에 놓여 앞으로 밀려 있음. 전체 확인(1 s 간격 18장): 0:00~0:01 사람이 테이블 위로 손을 뻗음(로봇 동작 전, 장면 정리로 보임). 이후 개입 없음, 같은 순서로 완성. 최장 정지 0.2 s, 개폐 약 L 1~2 / R 3~5회 | 성공 후보 (검수 대기 · 검수 시 확인 필요) |

- **한계:** 라벨은 Claude 보조 판정이며 팀원 확인 전입니다. 1~2초보다 짧은 사건은 놓쳤을 수 있습니다. 데이터셋당 1000개 중 2개만 확인했습니다.
- **추가 관찰:** 옷 개기 0:07~0:09에 머리 카메라 시야가 크게 움직입니다. 하지만 데이터에는 팔 14관절과 그리퍼만 있어 허리·머리 움직임이 기록되지 않았습니다(S02 확인 필요).
- **개인정보:** `G1_Brainco_Make_Sandwich` 영상에 얼굴을 알아볼 수 있는 사람이 찍혀 있습니다. 프레임과 영상은 저장소·PR·Issue에 올리지 않습니다.

### 5.7 관절 매핑 초안 (PR #4, 머지하지 않고 닫음)

선별 3종의 팔 14관절 매핑 초안(계약 `g1-joint-map` 형식, 상태 `DRAFT`, run `S01-20261218-joint-map-draft`)을 PR #4로 분리했었습니다. 2026-12-29에 **머지하지 않고 닫았습니다.** 초안 파일은 PR #4 브랜치(`analysis/issue-1-joint-map-draft`, 커밋 `ad193c6`)에 남아 있습니다.

- 초안 요약: 원본 이름이 URDF 관절과 1:1로 대응하고 순서도 같습니다. 부호 +1, 배율 1, 오프셋 0입니다. 그리퍼·손과 기록되지 않은 다리·허리·머리는 매핑하지 않았습니다.
- 닫은 이유
  - 대상 3종은 상반신만 기록해 03에 넘기지 않기로 했습니다(2026-12-21).
  - 03에 실제로 넘긴 데이터는 원본 형식이 다릅니다: mncai, Unitree WBT, Dex1 새 형식, Dex3 Pouring, Humanoid Everyday.
  - 넘긴 데이터의 관절 정보는 인계 묶음마다 `metadata.json`의 `joints`에 들어 있습니다. 내용은 순서, URDF 이름, 축, 한계, 단위·영점·부호(추정)입니다.
- 남은 일: 계약 형식의 `g1-joint-map`은 아직 어느 원본 형식에도 없습니다. 원본 이름, 부호, 배율, 오프셋, 로봇 구성을 담는 문서입니다. 필요하면 팀원 3과 정한 뒤 넘긴 형식을 대상으로 새로 작성합니다(8절 4번).

### 5.8 전신 관절 데이터 확인

"WBT"는 Unitree의 전신 원격조작(Whole-Body Teleoperation) 계열입니다. 출처별로 다리·허리 관절이 기록되는지 확인했습니다.

> **정정(2026-12-18):** 처음에는 `observation.state` 하나만 보고 "Unitree Dex1·Dex3·BrainCo 171개는 상반신만"이라고 적었습니다. Dex1의 새 형식은 관절을 `observation.state.left_arm`, `observation.state.lower_body`처럼 여러 키로 나눠 기록하므로, 모든 `observation.*` 키를 다시 확인했습니다. 상반신만 기록하는 Unitree G1 데이터셋은 **33개**이고, 다리·허리를 기록하는 것은 **425개**, `meta/info.json`이 없는 것이 4개입니다(합계 462). 선별 3종이 상반신만 기록한다는 판정은 그대로입니다.

| 출처 | 관절 범위 | 비고 |
| --- | --- | --- |
| Unitree `G1_Dex1_*` 단일 `observation.state` 형식 (11개, 선별 2종·`_Sim` 3 포함), `G1_Dex3_*` (13개), `G1_Brainco_*` (9개, 선별 1종 포함) | **상반신만**: 팔 14 + 그리퍼 2 / 손 12~14 | 다리·허리·베이스 없음. 표본 6개와 관절 매핑 초안(PR #4, 닫음)도 이 범위입니다 |
| Unitree `G1_Dex1_*` 분할 형식 (129개) | **전신**: `observation.state.lower_body` = 다리 12 + 허리 3, 팔 14, 그리퍼, 몸통 자세, 이동 명령(`base_command`) | 관절 이름 있음. 손목 순서 yaw→roll→pitch. 카드에 선별(Curation)·실측·성공 문구 없음 |
| Unitree `G1_Dex1_*` `observation.body` 형식 (9개) | **전신 29** (이름 있음) + 팔·그리퍼 | 카드에 선별·성공 문구 없음 |
| Unitree `G1_WBT_*` (59개) | **전신**: 다리 12 + 허리 3 + 팔 14 + 손, 베이스 자세 | 55개는 관절 이름 있음(손목 순서 yaw→roll→pitch, URDF와 다름), 1개는 `robot_q_current` 36(이름 없음), 3개는 `meta/info.json` 없음 |
| Unitree `G1_WBT_SMPL_*` (232개) | **전신**: `robot_q_current` 36(`q_0..q_35`) + 손 | 관절 순서 미선언. 1개는 `meta/info.json` 없음 |
| RoboColosseum G1 시연 5종 | **전신 29** (측정 관절 위치, URDF 순서) | 라이선스 미기재 |
| RoboColosseum-25K G1 평가 | 29 (이름 미선언), 속도 29 | 점수 미포함 |
| `nepyope/unitree_box_move_blue_full` | **전신 29** | action은 팔 14 + 조이스틱 4 |
| `skyzos/Humanoid-Everyday-G1` | 다리·허리 15 + 팔 14 + 손 14 | 카드·라이선스 없음 |

결론: 전신 관절이 필요하면 선별 3종은 쓸 수 없습니다. Unitree 전신 데이터(425개)는 규모가 크지만 카드에 선별·실측·성공 정보가 없습니다. 전신이면서 성공 근거가 가장 강한 출처는 재조사에서 찾은 A등급 2종입니다(5.11절). 그다음이 RoboColosseum 시연입니다(측정·명령 구분, 하위 작업 타임라인, 품질 검증 기록, 라이선스 미기재).

### 5.9 상자 운반·걷기 후보 (추가 조사)

- **상자 운반**
  - RoboColosseum `g1-carry-box`(4절 15번): 로봇 "Charlie"의 주석 시연 100개, 전신 29관절. 시작부터 "end"까지 주석 구간이며 데이터 품질 검증만 있습니다.
  - RoboColosseum-25K `g1-carry-box-*-evals`: 실제 환경 정책 평가지만 G1 점수가 없습니다.
  - `nepyope/unitree_box_move_blue_full`(4절 37번): 550 에피소드, 작업 "move blue box back and forth between tables". 이동은 조이스틱 명령으로 보입니다. 수집 환경·성공 정보 없음.
  - Unitree `G1_WBT_SMPL_*` 상자·소포·운반 계열 8개(4절 22~29번): 카드에 실측·성공 정보 없음.
  - 시뮬레이션: `Pierezza/g1-arena-box0607c`(Isaac Lab Arena, 247개 모두 성공 판정 통과), `nvidia/g1_locomanip_dataset`(Isaac Lab 합성, 성공만 수록) → `SIM_SUCCESS`.
- **걷기**
  - 걷기만 하는 실측 G1 데이터는 찾지 못했습니다.
  - 걷기와 운반이 함께 있는 실측 후보: `mncai/G1_Dex3_Trash_LocoManipulation`(5.11절, A등급).
  - 걷기가 포함된 작업: Unitree `*_Walk_*` 계열(4절), Humanoid Everyday의 이동 조작 범주([arXiv:2510.08807](https://arxiv.org/abs/2510.08807), 실제 G1 원격조작, 에피소드별 성공 라벨 없음).
  - 걷기 모션 자체는 사람 모션캡처 리타게팅 자료뿐입니다(예: `Motion247/Motion247`, `openhe/g1-retargeted-motions`, `experientialtech/g1-moves`). 로봇 기록이 아니므로 매니페스트에 넣지 않았습니다.
- `l2aggle/teleop_demo_data`(TrajBooster)는 실제 원격조작 4개 작업이지만 상자·걷기가 아니어서 제외했습니다. `CreeperZ/G1`은 HTTP 401로 확인하지 못했습니다.

### 5.10 Hugging Face LeRobot 허브의 성공 데이터

- LeRobot 태그 데이터셋 1,097개 중 979개의 `meta/info.json`을 읽었고, G1 관련은 933개였습니다.
- 성공과 관련된 필드가 있는 G1 데이터셋은 12개였습니다. 다만 `next.done`은 에피소드 끝 표시일 뿐 성공을 뜻하지 않습니다.
- 성공이 명시된 G1 데이터는 모두 **시뮬레이션**이었습니다: `Pierezza/g1-arena-box*`(상자, 전신), `raresense/g1_pick_place`, `dhruv1672/crossbot-g1-tray-delivery-rgbd`(`label.episode.success`), `kiteml/g1-sonic-tables-apple*`, `hiwe0305/denso-hackrathon-g1-pick-and-place`.
- `meta/info.json` 필드만으로는 실제 로봇 G1 데이터 중 에피소드별 성공 필드가 있는 것을 찾지 못했습니다.
- 다만 카드와 `meta/episodes.jsonl`까지 읽은 재조사(5.11절)에서 실측 성공 근거를 찾았습니다: `cloudwalk-research` 병 집기(카드), `mncai` 쓰레기봉투 운반(`source_dataset`), `MLeggiero` 피펫(`episodes.jsonl`의 `success`). 따라서 LeRobot 허브에서 **실측 성공 후보도 가져올 수 있으며**, 확정은 5.12절 기준의 표본 검수 후에 합니다.

### 5.11 전신 후보 재조사 (2026-12-18)

다리 관절 이름이 있는 데이터셋 345개를 골라 카드를 읽고 등급을 나눴습니다(run `S01-20261218-wholebody-probe`).

| 등급 | 기준 | 출처 |
| --- | --- | --- |
| **A** | 실제 로봇(카드 문구·영상) + 전신 29관절 + 성공 근거 | `cloudwalk-research/gr00t-g1-grab-bottle-right-hand-105ep-v1`, `mncai/G1_Dex3_Trash_LocoManipulation` (4절 41·42번) |
| B | 성공·품질 근거는 있지만 라이선스나 다리 상태가 없음 | `ETHRC-humanoid/red_cube_cardbox…`(라이선스 미기재), `MLeggiero/g1-inspire-pipette-tip`·`birbirll/g1-inspire-piston-pick-place`(관측 상태에 다리 없음) (43~45번) |
| C | 실측 전신이지만 성공 근거 없음 | `LCAD-UFES/prometheus-g1-dex3-*` 26개(cc-by-4.0, VR 원격조작 원본), Unitree 전신 형식 Dex1 138개, `SII-ZhangYiFei/G1-WholeBody-PickPlaceToy` |
| 제외 | G1이 아니거나 시뮬레이션 | `RoboCOIN/Galbot_G1_*`(Galbot G1, Unitree 아님), `TacVerse/xtac-umi-g1-*`(손에 드는 그리퍼), `AbdullahRasul/g1_live_tracking_restored`(카드상 MuJoCo 시뮬레이션) |

**A등급 근거**
- `cloudwalk-research` 병 집기(105개, 50 Hz, Apache-2.0): 카드에 "105 episodes of real-robot demonstration", "Each episode is one successful pick … Failed runs were discarded during collection / manual review"라고 적혀 있습니다. PICO 원격조작과 SONIC 전신 컨트롤러를 썼고, 걷지 않고 선 채로 조작합니다.
- `mncai` 쓰레기봉투(118개, 50 Hz, Apache-2.0): 걷기→무릎 꿇기→집기→일어서기→돌기→운반→버리기를 하는 전신 이동 조작입니다. `meta/episodes.jsonl`의 `source_dataset`으로 정상 81개(`trash_5phase`, 0~80번)와 실패 후 복구 37개(`recover_*`, 81~117번)가 구분되고, 에피소드마다 5개 하위 작업의 경계 시각(`phase_boundaries_s`)이 있습니다. 카드에 따르면 복구 에피소드는 조작자가 일부러 집기에 실패한 뒤 복구한 실제 데이터입니다.

**표본 확인 (각 에피소드 0·1, 총 4개, `~/g1-data`)**
- `observation.state` 43차원 = 다리 12 + 허리 3 + 팔 7·손 7 ×2입니다. 29관절 이름이 `g1_29dof_rev_1_0.urdf`와 **정확히 같고**, 4개 에피소드 모두 값이 100% 관절 범위 안에 있습니다.
- 다리 12관절과 허리 3관절이 모두 움직입니다(범위 > 0.01 rad). `mncai`는 무릎이 최대 1.549 / 1.744 rad까지 굽어 무릎 꿇기와 맞습니다.
- 영상 프레임 수 = 데이터 행 수(600/612, 1616/1609)이고 시간 간격은 0.02 s(50 Hz)로 일정합니다.
- 영상은 실제 실내 환경이고 4개 모두 과제를 끝까지 완료했습니다. 얼굴은 보이지 않습니다.
- **한계:** `cloudwalk`의 손 상태값은 모든 표본에서 0으로 고정되어 손 움직임이 기록되지 않았습니다(영상에서는 손이 병을 쥠). 실측 여부는 카드 문구와 영상으로 판단했고 제공자 확인은 아닙니다.

**절충안 검수 결과 (run `S01-20261218-wholebody-review`)**

| 데이터셋 | 표본 에피소드 | 자동 검사 | 최대 기울기 / 마지막 1초 | 사람 검수 | 판정 |
| --- | --- | --- | --- | --- | --- |
| `cloudwalk-research` 병 집기 | 0, 1, 3, 51, 104 | 5/5 통과 | 2.3~3.5° / 0.5~1.6° | 5/5 성공 | **REAL_G1_SUCCESS** (105개 전체) |
| `mncai` 쓰레기봉투 (정상 0~80번) | 0, 1, 36, 75, 80 + 추가 3, 37, 38, 52, 77 | 10/10 통과 | 46.8~58.9°(무릎 꿇기, 무릎 1.41~1.68 rad) / 1.3~2.9° | 9/10 성공, **36번 실패** | **REAL_G1_SUCCESS** (실패 7개 제외 74개, 아래 다시 잡기 전수 검수 포함), 실패 7개는 `REAL_G1_FAILURE` |

- 표본은 처음(0·1번)과 끝 에피소드, 무작위 2개(`random.Random(20261218)`)입니다. `mncai`는 정상 하위 집합 0~80번 안에서 뽑았습니다.
- 자동 검사: 영상 프레임 수 = 행 수, 50 Hz 일정, NaN 없음, 29관절 100% URDF 범위 안, 다리 12·허리 3 기록, 넘어짐 없음.
- 사람 검수: 팀원 2가 영상 10개 전체를 보고 목표 달성, 떨어뜨림 없음, 사람 개입 없음을 확인했습니다(2026-12-18). Claude가 표시한 `mncai` 80번 7초 무렵의 물체도 확인했습니다.
- **재검수(2026-12-18, 팀원 2):** `mncai` 36번은 봉투를 쥐기 직전에 헛손질(빈손으로 쥠)을 한 뒤 다시 잡아 바구니에 넣습니다. 최종 상태는 달성했지만 깔끔한 성공이 아니므로 실패로 판정했습니다. 손 명령은 7.62초에 닫히고, 실제로 쥔 모습은 약 9초 이후에 보입니다. 5.12절 규칙(표본 1건 실패 시 전수 검수 또는 제외)에 따라 `mncai` 0~80번의 `REAL_G1_SUCCESS`를 철회했습니다. `source_dataset = trash_5phase`만으로는 헛손질 없는 성공을 보장하지 못한다는 뜻입니다.
- **추가 표본과 재인정(2026-12-21, 팀원 2):** 전수 검수 대신 표본 5개(3, 37, 38, 52, 77번, `random.Random(20261218)`로 앞 표본을 뺀 0~80번에서 추첨)를 더 받아 검수했습니다. 자동 검사 5/5, 사람 검수 5/5 성공입니다(실행 `S01-20261218-mncai-resample`). 표본 10개 중 9개가 성공이므로 팀원 2가 **36번만 빼고 0~80번을 `REAL_G1_SUCCESS`로 인정**했습니다. 검수하지 않은 70개에는 헛손질이 섞여 있을 수 있습니다(표본 비율로 약 10개 중 1개). 이 제약은 매니페스트 `outcome_evidence`에 적었습니다.
- **다시 잡기 전수 검수(2026-12-21~22, 팀원 2):** 0~80번 중 원격조종 손 명령에 다시 잡기 신호가 있는 8개(6, 7, 24, 32, 53, 56, 73, 76번)를 모두 영상으로 검수했습니다(실행 `S01-20261221-mncai-regrasp`). 6, 7번은 헛손질, 24, 53, 73, 76번은 잡았다 놓침이라 실패입니다. 32번은 성공입니다. 56번(12.5초 놓침 후 다시 잡아 끝냄)은 처음에 실패로 봤다가, 회복 동작이 성공 표본으로 좋다는 팀장 의견에 따라 2026-12-22 성공으로 다시 판정했습니다. 이 데이터셋의 회복 예외는 56번뿐입니다. 그래서 **성공은 0~80번 중 6, 7, 24, 36, 53, 73, 76번을 뺀 74개**입니다. 실패 6개는 팀원 4에게 넘겼습니다(`outputs/failure_to_04`).
- 표본도 아니고 신호도 없던 63개는 사람이 보지 않았습니다. 36번처럼 손 명령이 한 번만 닫히는 헛손질은 다시 잡기 신호로 잡히지 않으므로, 이 63개에 섞여 있을 수 있습니다. 이 제약은 매니페스트에 적었습니다.
- `cloudwalk` 51번은 서서 하는 작업이라 발목 등 3관절의 움직임이 0.01 rad 미만이지만 값은 기록되어 있습니다.

### 5.12 성공 판정 기준 (절충안, 팀원 2 결정)

`REAL_G1_SUCCESS`로 올리려면 아래를 모두 충족해야 합니다.

1. **성공 근거** — 다음 중 하나: 에피소드별 성공 라벨, 제공자의 선별 진술("실패는 제외"), 메타데이터상 정상·실패 구분.
2. **자동 검사(전수)**
   - 실제 로봇 근거(카드 문구 또는 영상)
   - 29관절 전신 기록, URDF 관절 범위 안
   - 데이터 무결성: 영상 프레임 수 = 행 수, 시간 간격 일정
   - 넘어짐 없음: `observation.projected_gravity`로 몸통 기울기(= arccos(−g_z/|g|))를 구해 **최대 기울기 < 75°이고 마지막 1초 평균 < 15°**이면 통과(2026-12-18 확정). 무릎 꿇기는 정상이어도 47~57°까지 기울어서 기울기 하나만으로는 판정하지 않습니다
3. **사람 표본 검수** — 데이터셋마다 무작위 표본(처음·끝 에피소드 포함)의 영상을 보고 다음을 확인합니다. ① 과정 중 헛손질·놓침이 없음(최종 목표를 이뤄도 있으면 실패). ② 사람 개입이 없음. ③ 끝 상태 달성(물체가 목표 위치에 있고 떨어뜨림 없음). 끝 상태가 영상에 보이지 않으면 핵심 동작을 끝까지 했는지로 대신 확인하고, 결과 미확인으로 표시합니다(2026-12-28 기준 확대, 아래). 표본이 모두 통과하면 데이터셋(또는 해당 하위 집합)을 인정하고, 한 건이라도 실패하면 전수 검수하거나 제외합니다. 예외(팀원 2 결정, 2026-12-21): 전수 검수 대신 표본을 5개 이상 더 받아 추가 표본이 모두 통과하면, 실패한 에피소드만 빼고 인정할 수 있습니다. 이때 검수하지 않은 에피소드에 실패가 섞일 수 있다는 제약을 `outcome_evidence`에 적습니다(`mncai` 0~80번에 적용).

- 표본 수는 데이터셋당 5개 이상입니다(처음 2개 + 끝 1개 + 시드 고정 무작위 2개). 팀 공유 후 바뀌면 다시 적용합니다.
- 구간은 에피소드 전체를 기본으로 하고, 경계 시각이 있으면(`mncai`) 하위 작업 단위로 나눌 수 있습니다.
- 복구 에피소드(`mncai` 81~117번)의 실패 구간은 `REAL_G1_FAILURE` 후보로 팀원 4에게 넘깁니다.
- 매니페스트에는 `outcome=SUCCESS`와 함께 `outcome_evidence`에 어떤 근거(1번 중 무엇, 검수 표본 수)를 썼는지 적습니다.
- **회복 예외(2026-12-22, 팀장 의견, 팀원 2 결정):** 헛손질·놓침 뒤 다시 잡아 끝낸 회복 시연을 성공으로 인정한 것은 `mncai` 56번과 WBT 베개 집기 50번 두 건뿐입니다. 예외는 팀원 2가 정할 때만 더합니다.
- **기준 확대(2026-12-28, 팀원 2 결정):** 끝 상태가 영상에 보이지 않아도(물이 나왔는지, 불이 켜졌는지 등) 핵심 동작을 끝까지 했으면 성공으로 보고, `outcome_visibility = unseen`으로 표시합니다. 결과 미확인은 실패 사유로 쓰지 않습니다. 실패는 과정 중 헛손질·놓침, 또는 끝 상태가 보이는데 목표를 이루지 못한 경우입니다. 행동군별 끝 상태와 동작 완료 조건, 근거 등급은 성공 판정 기준 분석(`success_criteria.md`, PR #6)에 정리했습니다.

### 5.13 전신 2차 조사 (2026-12-18)

5.11절 조사는 LeRobot 태그가 붙은 데이터셋만 대상으로 했습니다. 이번에는 태그 없이 26개 검색어로 다시 찾아, 새로 나온 6,043개 중 G1 관련 452개를 확인했습니다(`schema_probe.json`의 `wholebody_search2`, 4절 47~57번).

**에피소드별 성공·실패가 있는 실측 전신 데이터 (`untuitivist`, RoboColosseum 형식 정책 평가)**

| 작업 | 성공 / 실패 | 비고 |
| --- | --- | --- |
| 걸어가서 옷을 세탁기에 넣기 | **12 / 13** | 성공 12개는 모두 5단계를 끝까지 마침. 같은 작업 안에 성공과 실패가 함께 있음 |
| 걸어가서 접시를 거치대에 넣기 | 2 / 23 | |
| 상자 운반 / 수건 개기 / 열쇠 걸기 | 0 / 25씩 | 상자 운반은 모두 2단계("쪼그려 앉기")에서 멈춤 |

- 카드에 "29 measured joint positions"라고 적혀 있습니다. `evaluation_manifest.jsonl`에는 에피소드별 결과, 사람 검토(`review=valid`, 검토 시각), 단계별 진행도가 있습니다.
- 세탁기 작업 성공 에피소드 0번을 받아 확인했습니다. 29관절이 100% URDF 범위 안에 있고, 다리 12관절이 모두 움직입니다(최대 0.448 rad, 무릎 최대 0.83 rad).
- **라이선스가 없고, 카드가 스스로를 "private preview"라고 부릅니다.** 제공자 확인 전에는 메타데이터 검토로만 씁니다. 실패 에피소드는 팀원 4의 `REAL_G1_FAILURE` 후보입니다.

**그 밖의 후보**
- `nvidia/PhysicalAI-Robotics-GR00T-Teleop-G1`: 실제 로봇 원격조작 1,000개, CC BY 4.0, 상태 43차원입니다. 하지만 카드에 "upper body control"이라고 되어 있고, 표본 1개에서 다리 움직임이 최대 0.028 rad라 **온몸을 쓰지 않습니다.** 성공 문구도 없습니다.
- SONIC 원격조작 형식의 전신 데이터(HELM 집안일 268개, 인형 밀기, 쪼그려 앉기, 소포 분류, 테이블로 걷기)는 카드, 라이선스, 성공 근거가 모두 없습니다(C등급).
- 제외했습니다. `kjswaroopNU` HOMIE 계열은 원본 경로에 `magicsim`이 있어 시뮬레이션이고, `NONHUMAN-RESEARCH/G1_WBT_Dex1_Building-Children-Table-SONIC`은 관절 상태가 없습니다. NVIDIA Arena, ETHRC sim 등도 시뮬레이션이라 제외했습니다.
- RoboColosseum-25K(리비전 `92ce78c`)의 G1 평가 폴더에는 여전히 시행별 결과 파일이 없습니다.

**결론:** 이번 조사에서 "실측 + 온몸 사용 + 성공 근거 + 라이선스"를 모두 갖춘 새 출처는 없었습니다. 범위를 넓히는 방법은 두 가지입니다. 하나는 `untuitivist`의 라이선스를 확인하는 것이고, 다른 하나는 Unitree 전신 데이터(Apache-2.0)에서 사람이 검수한 에피소드를 에피소드 단위로 인정하는 규칙을 추가하는 것입니다(팀원 2 결정 필요).

## 6. 라이선스 판정

Unitree 공식 G1 데이터셋 461개(카드 404 1개 제외)는 Hugging Face 태그와 카드 머리말이 `apache-2.0`입니다.

| 항목 | 판정 | 근거·조건 |
| --- | --- | --- |
| 연구 목적 사용 | 허용 | Apache-2.0 |
| 내부 가공(파생물) | 허용 | 변경 사실 고지 |
| 팀 내 공유 | 허용 | 라이선스·고지 동봉 |
| 원본 재배포 | 허용 | 라이선스 사본·고지 유지. 단 팀 정책상 원본은 승인된 외부 저장소에만 둡니다 |
| 파생물 재배포 | 허용 | 변경 고지 |
| 상업적 이용 | 허용 | Apache-2.0 |
| 확인 필요 | — | 라이선스는 업로더 선언입니다. 영상에 사람·실내 환경이 찍혔을 가능성(초상·개인정보)은 영상을 보지 않아 확인하지 못했습니다 |

RoboColosseum은 따로 판정합니다.

| 출처 | 판정 | 근거·조건 |
| --- | --- | --- |
| RoboColosseum G1 시연 5종 | 확인 필요 | 카드·태그에 라이선스 없음. 25K 카드의 "같은 Apache 2.0" 언급만 있어 제공자 확인 전에는 내부 메타데이터 검토까지만 사용 |
| RoboColosseum-25K G1 evals | 허용(Apache-2.0) | 태그·카드 기준. 카드에 얼굴 블러 처리 언급. 영상 속 사람·실내 환경은 미확인 |

전신 재조사 후보는 카드·태그 기준으로 `cloudwalk-research`, `mncai`, `birbirll`이 Apache-2.0, `MLeggiero`가 MIT입니다. `ETHRC-humanoid`는 라이선스가 없어 제공자 확인 전에는 메타데이터 검토까지만 합니다. 2차 조사 후보 중 `nvidia/PhysicalAI-Robotics-GR00T-Teleop-G1`은 CC BY 4.0이고, `untuitivist`·HELM·NONHUMAN-RESEARCH·theconstruct-ai는 라이선스가 없습니다(`untuitivist` 카드는 "private preview").

ASAP 실기 로그는 미공개라 판정 대상이 아닙니다(코드는 MIT). ASAP 리타게팅 모션은 AMASS 약관을 따르며 S01 범위 밖입니다.

## 7. 블로커와 재개 조건

| 블로커 | 영향 | 재개 조건 |
| --- | --- | --- |
| 실측 명시 근거 없음 | `robot_measured` 확정 불가 | 표본 6개는 영상상 실제 환경으로 확인했습니다(5.6절). 데이터셋 단위 확정에는 팀 판정 기준(표본 수)과 Unitree 서면 확인 중 하나가 필요 |
| 나머지 출처의 성공 근거·검수 없음 | `cloudwalk` 외에는 `REAL_G1_SUCCESS` 확정 불가 | `cloudwalk`는 확정, `mncai` 0~80번은 추가 표본과 다시 잡기 전수 검수 후 실패 7개를 빼고 확정했습니다(5.11절). 다른 출처는 성공 근거를 찾은 뒤 5.12절 절차를 같은 방식으로 적용 |
| 공유 저장 경로 없음 | 표본이 개인 로컬 경로에만 있어 팀원 간 공유 불가 | 팀 외부 저장소(결정 요청 A안)가 정해지면 이전 |
| 시간 원점 미선언, 그리퍼·손 단위는 코드 근거만 있음 | S02 표준화 일부 불확실 | 팔은 rad, Dex1 그리퍼는 rad(0 닫힘~5.4 열림), BrainCo는 0~1로 코드와 표본에서 확인(5.6절). 녹화 당시 코드 버전과 원시 시계는 Unitree 문서 또는 제공자 확인 |
| 계약 형식 관절 매핑 없음, WBT 손목 순서 불일치 | 매핑 오류 위험 | 인계 묶음은 `metadata.json`의 `joints`로 대신하고 있음. 계약 형식 매핑이 필요한지 팀원 3이 정하면, 넘긴 원본 형식(mncai, WBT, Dex1 새 형식, Dex3, HE)을 대상으로 작성. 선별 3종 초안(PR #4)은 닫음 |
| RoboColosseum G1 시행별 점수 미포함 | 실제 환경 평가 653건의 성공·실패 판정 불가 | 제공자에게 G1 점수 공개 여부 문의(HF discussion) 후 회신 기록 |
| RoboColosseum 시연 라이선스 미기재 | 시연 5종 사용 범위 미확정 | 제공자 확인 또는 팀 승인 전까지 메타데이터 검토로 한정 |
| 선별 3종이 상반신만 기록 | 전신 관절 요구를 충족하지 못함 | 전신 A등급 2종을 찾아 표본 4개를 확인했습니다(5.11절). 남은 것은 5.12절 표본 검수 |
| 공통 계약 DRAFT | 결과가 임시 기준 | C01 승인 후 매니페스트 재검증 |

## 8. 협업 확인 요청

**팀원 3**
1. 데이터셋 단위 행을 `episode_id=segment_id=DATASET_LEVEL`로, 에피소드 범위 행을 `episode_id=EPISODES_0-80_EXCEPT_6_7_24_36_53_73_76`, `segment_id=SUBSET_LEVEL`처럼, 에피소드 하나는 `episode_id=EPISODE_36`, `segment_id=EPISODE_LEVEL`처럼 임시 표기했습니다(4절 42·46번). 구간 입력 기준에 맞는 표기를 확인해 주세요.
2. 결과 미확인 시뮬레이션을 `UNKNOWN/simulated`로 표기했습니다. 별도 범주가 필요한지 C01에서 검토해 주세요.
3. S 단계 run 기록에 `team-run`을 사용해도 되는지 확인해 주세요(`run.schema`의 `analysis_id`에 S01 없음).
4. G1 관절 매핑: 계열별 원본 이름(`kLeftWristRoll` 등 / `wrist_yaw` 등 / `q_0..`)과 URDF 관절의 대응, WBT 손목 순서 차이를 검토해 주세요. RoboColosseum 시연은 URDF 순서이며 이름 오기(`kLeftWristyaw`)가 있습니다. 선별 3종 초안(PR #4)은 인계 대상이 아니라 닫았습니다. 계약 형식 매핑이 필요한지와, 필요하면 넘긴 원본 형식부터 작성할지 알려 주세요. 전신 A등급 2종은 29관절 이름이 URDF와 같아(5.11절) 전신 매핑의 첫 대상으로 제안합니다.
5. RoboColosseum 시연의 `language_persistent` 하위 작업 타임라인을 S02 구간 경계 후보로 쓸 수 있는지 검토해 주세요.

**팀원 4**
1. 정상·실패 비교의 동일 조건 후보: 선별 3종(조립·옷 개기·샌드위치)은 작업 목표가 명시되어 있습니다.
   같은 작업의 실패 에피소드가 Unitree 데이터에 있는지(선별 전 원본 포함) 실패 조사에서 확인해 주세요.
2. 관측 신호: Unitree 공식 데이터는 위치·목표값만 있고 속도·토크가 없습니다.
   RoboColosseum-25K G1 evals에는 관절 속도(29)와 피드포워드 토크 명령(`arm_tau` 14)이 있습니다(측정 토크 아님). 공통 그래프 프로필의 신호 선택에 반영해 주세요.
3. sim-to-real 대응 쌍: `_Sim` 데이터셋의 작업(실린더·빨간 블록 집기, 블록 쌓기)에 대응하는 실기 데이터셋은
   이번 조사에서 확인하지 못했습니다.
4. RoboColosseum-25K G1 evals 653건: 실제 환경·정책·체크포인트가 식별되지만 시행별 점수가 없습니다.
   실패 조사 후보로 공유하며, 점수 문의 결과는 Issue #1에 기록하겠습니다.
5. `mncai/G1_Dex3_Trash_LocoManipulation` 81~117번은 조작자가 일부러 집기에 실패한 뒤 복구한 실측 전신 데이터입니다(5.11절). 같은 작업의 정상 81개와 짝을 이루므로 실패 구간 후보로 검토해 주세요. 정상 하위 집합의 36번도 쥐기 직전 헛손질이 있어 실패로 판정했고, 매니페스트에 `REAL_G1_FAILURE` 행으로 따로 적었습니다(5.11절).
6. `untuitivist` RoboColosseum 형식 평가(5.13절): 세탁기 작업은 같은 작업 안에 성공 12개와 실패 13개가 있고, 상자 운반·수건 개기·열쇠 걸기는 실패 75개입니다. 단계별 진행도도 있습니다. 라이선스가 없어 제공자 확인이 필요합니다.

## 9. 재현 방법

매니페스트 계약 검증(저장소 루트, `../motion-contracts`가 `fd49afb`일 때):

```bash
uv run --isolated --no-project --python 3.12 --with 'jsonschema>=4.26,<5' \
  python -I - reports/g1_manifest.csv ../motion-contracts <<'PYTHON'
import csv, json, subprocess, sys
from importlib.metadata import version
from pathlib import Path
manifest, contracts = Path(sys.argv[1]), Path(sys.argv[2])
head = subprocess.check_output(["git", "-C", contracts, "rev-parse", "HEAD"], text=True)
assert head.startswith("fd49afb"), head
sys.path.insert(0, str(contracts / "src"))
from motion_contracts.validation import validate
def parse(key, value):
    if value == "":
        return None
    if key in {"start_s", "end_s", "fps"}:
        return float(value)
    if key in {"units", "transformations"}:
        return json.loads(value)
    return value
rows = list(csv.DictReader(manifest.open(encoding="utf-8")))
for row in rows:
    validate("manifest", {key: parse(key, value) for key, value in row.items()})
keys = [(r["dataset_id"], r["episode_id"], r["segment_id"]) for r in rows]
assert len(keys) == len(set(keys)), "duplicate manifest key"
print(f"OK {len(rows)} rows (jsonschema {version('jsonschema')})")
PYTHON
```

메타데이터 재확인: `schema_probe.json`의 각 `source_id`·`revision`에 대해(25K eval 폴더는 `fine-tune/<폴더>/meta/info.json`)
`https://huggingface.co/datasets/<source_id>/resolve/<revision>/meta/info.json`(README.md도 동일)을 받아
`metadata_files`의 SHA-256과 비교합니다. 목록 스냅숏은 시점에 따라 달라지므로 이번 run 식별용입니다.

전신 표본 재확인: `schema_probe.json`의 `wholebody_sample_probe.files`에 있는 경로(`data/chunk-000/episode_00000{0,1}.parquet`, `videos/chunk-000/observation.images.ego_view/episode_00000{0,1}.mp4`)를
각 리비전에서 받아 SHA-256을 비교합니다. 값 검사는 `observation.state`의 29관절 이름을 URDF 관절 이름과 맞춘 뒤 관절 범위 비율, 관절별 최대-최소, 영상 프레임 수(`ffprobe -count_frames`)를 계산합니다.
