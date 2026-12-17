# G1 정상 행동 분석

G1 실측 정상 행동의 성공 판정과 관절 관계망을 검증합니다.

담당은 **팀원 2**입니다. G1 실측 정상 근거·시계열·정상 그래프를 관리합니다.

## 시작하기

Organization 초대 수락과 저장소 접근 확인 후 실행합니다.

```bash
gh auth status
gh repo clone humanoid-motion-lab/g1-success-analysis
cd g1-success-analysis
```

WSL2 Ubuntu 또는 Linux x86-64에서 Git, GitHub CLI, uv를 사용합니다. Python 3.12는 uv가 선택합니다.

```bash
uv sync --locked
uv run --locked ruff check .
uv run --locked pytest
```

[시작 프롬프트](docs/START_PROMPT.md)를 저장소 루트의 Codex에 전달합니다. 첫 Issue는 **S01 — G1 실측 정상 후보 및 성공 근거 조사**로 준비합니다.

[정상 분석 로드맵](docs/ROADMAP.md) · [단계별 Codex 프롬프트](docs/CODEX_PROMPTS.md) · [등록부](configs/registry.toml)

[팀 온보딩](https://github.com/humanoid-motion-lab/.github/blob/main/docs/ONBOARDING.md) · [협업 규칙](https://github.com/humanoid-motion-lab/.github/blob/main/CONTRIBUTING.md) · [인수인계](https://github.com/humanoid-motion-lab/.github/blob/main/docs/HANDOFF.md)
