# Codex 시작 프롬프트 — g1-success-analysis

아래 내용을 저장소 루트에서 Codex에 전달합니다.

```text
내 담당은 팀원 2이며 저장소는 g1-success-analysis다. README.md, AGENTS.md, docs/ROADMAP.md, docs/CODEX_PROMPTS.md,
Organization의 협업·데이터·인수인계 규칙을 읽고 입력과 담당 경계를 요약하라.
WSL2 Ubuntu 또는 Linux x86-64에서 기존 gh 인증과 uv를 확인하고 `uv sync --locked`를 실행한다.
첫 Issue 초안 제목은 “S01 — G1 실측 정상 후보 및 성공 근거 조사”다. 목표, 입력·라이선스, 범위, 출력,
재현 가능한 완료 기준, 담당자와 검토자를 적어라. 승인된 Issue에는
analysis/issue-<번호>-<설명> 또는 feat/issue-<번호>-<설명> 브랜치로 작업하라.
S01에서 공식 카탈로그와 연구 데이터 후보를 조사하고 영상/발표 증거,
원본 관절 로그 접근성, 실측·시뮬·변환 출처 및 작업별 성공 근거를 기록하라.
허용된 작은 표본의 스키마를 확인할 수 있을 때만 확인하고 source_review.md,
g1_manifest.csv, schema_probe.json을 준비하라. 팀원 3에 구간 입력 기준을 확인하고
팀원 4와 동일 행동·조건 및 공통 그래프 프로필 인계 기준을 검토하라.
`uv run --locked ruff check .`와 `uv run --locked pytest`를 실행하고 로컬·호스팅 결과를 각각 기록한다.
출력 경로, 승인 대상 commit과 run ID, 계약/설정 버전, 입출력 SHA-256,
재현 명령, 접근 제한과 미충족 조건을 남겨라. 실제 입력이 없으면 BLOCKED로
기록하고 합성 검증을 명시하라. 후속 단계는 해당 Issue 범위에서만 착수하라.
팀 공통 인수인계 양식으로 승인 결과를 전달하고 교차 검토를 요청하라.
```
