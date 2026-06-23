<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# github copilotを活用して、fenicsxベースのトポロジー最適化プログラムを作る場合、instructionsやagent skills、spec kitなど、開発環境構築でおすすめの方法はありますか？

はい。**おすすめは「薄い常設instructions + 重い処理はskills + 定型作業はprompt/spec + 実行系はMCP」で分ける構成**です。GitHub Copilot では、custom instructions は常時効くルール向き、agent skills は必要時だけ読む長めの手順向き、prompt files は単発の定型実行向き、MCP servers は外部ツール接続向きと整理されています。[^1_1][^1_2][^1_3]

## 推奨構成

FEniCSxベースのトポロジー最適化なら、リポジトリ直下に repo-wide の `.github/copilot-instructions.md` を置き、さらに `.github/instructions/*.instructions.md` で `src/`, `tests/`, `docker/`, `docs/` のようにパス別ルールを分けるのが扱いやすいです。[^1_2][^1_1]
GitHub Docs でも、広く毎回効かせたい事項は custom instructions、特定タスクだけで読む多段手順は skills を推奨しています。[^1_1]

- `.github/copilot-instructions.md`
    - プロジェクト全体の原則
    - Python style、型注釈、NumPy docstring
    - 「FEniCSx/UFL/PETSc を優先し、独自抽象化は最小限」など
- `.github/instructions/fenics.instructions.md`
    - `applyTo: "src/**/*.py"`
    - 弱形式、FunctionSpace、境界条件、solver設定の書き方
- `.github/instructions/tests.instructions.md`
    - `applyTo: "tests/**/*.py"`
    - 小メッシュ回帰試験、compliance/volume 制約チェック
- `AGENTS.md`
    - エージェント実行時のワークフロー集約
    - build/test/validate手順、禁止事項、レビュー観点
    - Copilot coding agent でも `AGENTS.md` がサポートされています。[^1_4][^1_5][^1_2]


## Skills の切り方

この種のコードでは、skills は「長文知識」より「反復ワークフロー」を閉じ込めるのが有効です。GitHub の skill は `SKILL.md` を中核に、補助Markdownやスクリプトも同梱でき、必要なら `allowed-tools` で使うツールも宣言できます。[^1_2][^1_1]
置き場所は project scope なら `.github/skills/<skill-name>/SKILL.md`、personal scope なら `~/.copilot/skills/<skill-name>/SKILL.md` です。[^1_1]

FEniCSx案件なら、少なくとも次の3 skill が実用的です。


| Skill名 | 役割 | 入れる内容 |
| :-- | :-- | :-- |
| `fenicsx-problem-setup` | PDE定義の標準化 | mesh, function space, variational form, BC, PETSc solver選定手順 [^1_1] |
| `topopt-update-loop` | 最適化反復の実装 | density filter, Heaviside projection, SIMP/RAMP, volume constraint, OC/MMA 更新手順 |
| `verification-and-regression` | 壊れにくさ確保 | cantilever/MBB beam の基準ケース、収束判定、感度有限差分 spot check |

特に skill には「いつ使うか」を description に明示するのが重要です。GitHub Copilot は prompt と skill description を見て relevant なときだけ skill を読み込む仕組みです。[^1_1]

## Spec kit の使い方

Spec kit という名前が固定機能というより、**要求・設計・検証のテンプレート群を prompt files と skill に分割して持つ**運用が相性いいです。GitHub Copilot の prompt files は `.github/prompts/*.prompt.md` に置く再利用可能なテンプレートで、入力変数付きの定型タスクに向いています。[^1_6][^1_2]
なので、spec kit は「1つの巨大文書」より、次の4点セットに分けるのがおすすめです。

- `problem-spec.prompt.md`
    - 目的関数、制約、設計変数、荷重条件、材料則を埋める雛形[^1_2]
- `implementation-plan.prompt.md`
    - モジュール分割、I/O、CLI、テスト計画を生成
- `experiment-plan.prompt.md`
    - メッシュ解像度、penalty continuation、filter radius sweep の実験票
- `review-checklist.prompt.md`
    - 「感度式と実装の対応」「volume制約が常に満たされるか」などのレビュー観点

実務上は、spec kit 本体を `docs/specs/` に Markdown で持ち、Copilot にはその spec を読む prompt file を渡す形が一番安定します。[^1_2]

## FEniCSx 向け instructions の中身

ここは一般論より、**Copilot に「迷わせない設計判断」を先に固定する**のが効きます。FEniCS系では FunctionSpace→Function→Trial/TestFunction の流れや UFL ベースの表現が土台になるため、その流儀を instructions に固定すると生成コードのブレが減ります。[^1_7]
また、FEniCSxベースの topology optimization 実装例として `fenitop` のような公開プロジェクトもあり、並列計算を含む構成の参考になります。[^1_8]

instructions に入れるとよい項目:

- 物理
    - 2D linear elasticity を標準起点にする
    - plane stress / plane strain を明示必須
- 離散化
    - mesh生成と function space 宣言を分離
    - state, density, filtered density を別 `Function` で保持
- 最適化
    - 初期版は SIMP + density filter + OC を標準
    - MMA は optional backend
- 数値安定
    - checkerboard 回避のため filter 必須
    - continuation の更新規則を定義
- 実装
    - `mesh.py`, `physics.py`, `filters.py`, `optimizer.py`, `drivers/` に分割
    - ノートブック先行ではなく CLI で再現可能にする
- 検証
    - まず cantilever の compliance 最小化
    - 小メッシュで数分以内に走る smoke test を必須

Copilot への記述例としては、「新しい最適化手法を追加するときは、まず既存ベンチマークで回帰を通してから API を拡張する」のような行動ルールが効果的です。[^1_1][^1_2]

## MCP と周辺環境

MCP servers は外部システム接続向けなので、FEniCSx開発では GitHub、ドキュメント検索、実験管理、場合によっては Playwright ではなく artifact/runner 系の接続に寄せるのが自然です。GitHub の比較表でも、MCP は外部ツールやリアルタイムデータが必要な作業向けとされています。[^1_2]
GitHub Docs では、Copilot coding agent 用の MCP 構成や `copilot` environment への secret 設定も案内されています。[^1_9]

実際には次が有効です。

- GitHub MCP
    - issue から実装、PR レビュー、失敗workflow調査
- Docs/Memo系 MCP
    - FEniCSx APIノート、PETScオプション集、社内数式メモ検索
- 実験ログ接続
    - CSV/JSON の結果を引ける軽量 API
- 禁止寄り
    - いきなり危険な shell を全面許可する skill、未審査の外部 skill 導入。GitHub も skill や pre-approved shell の安全性に注意を促しています。[^1_1]


## 私ならこう作る

最初の一式は次で十分です。[^1_2][^1_1]

```text
.github/
  copilot-instructions.md
  instructions/
    fenics.instructions.md
    tests.instructions.md
    docs.instructions.md
  prompts/
    problem-spec.prompt.md
    implementation-plan.prompt.md
    experiment-plan.prompt.md
    review-checklist.prompt.md
  skills/
    fenicsx-problem-setup/
      SKILL.md
      solver-recipes.md
    topopt-update-loop/
      SKILL.md
      oc-update.md
      sensitivity-check.py
    verification-and-regression/
      SKILL.md
      benchmark-cases.md
AGENTS.md
docs/specs/
  cantilever-v1.md
  mbb-v1.md
```

運用順は、まず `problem-spec` で仕様を固定し、その後 `implementation-plan` でモジュール設計を出し、実装時に relevant な skill を読ませ、最後に `review-checklist` で差分レビューさせる流れです。[^1_1][^1_2]
この分け方だと instructions が肥大化せず、skills も「必要なときだけ」読み込まれるので、文脈汚染を抑えやすいです。外部の skills リポジトリ側でも、全部載せは context rot を招くとされています。[^1_10]

必要なら次に、**FEniCSxトポロジー最適化向けの `.github/copilot-instructions.md` と `AGENTS.md` の実用テンプレート**をそのまま貼れる形で作れます。
<span style="display:none">[^1_11][^1_12][^1_13][^1_14][^1_15]</span>

<div align="center">⁂</div>

[^1_1]: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions

[^1_2]: https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills

[^1_3]: https://docs.github.com/en/copilot/reference/customization-cheat-sheet

[^1_4]: https://github.blog/changelog/2026-03-11-major-agentic-capabilities-improvements-in-github-copilot-for-jetbrains-ides/

[^1_5]: https://github.blog/changelog/2025-08-28-copilot-coding-agent-now-supports-agents-md-custom-instructions/

[^1_6]: https://github.com/newsroom/press-releases/agent-mode

[^1_7]: https://github.com/Naruki-Ichihara/pytop

[^1_8]: https://github.com/missionlab/fenitop

[^1_9]: https://docs.github.com/zh/copilot/how-tos/agents/copilot-coding-agent/extending-copilot-coding-agent-with-mcp

[^1_10]: https://github.com/microsoft/skills

[^1_11]: https://medium.com/@abolfazl.dmg/topology-optimization-with-fenicsx-a-step-by-step-guide-b603a237dd61

[^1_12]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

[^1_13]: https://github.com/zfergus/fenics-topopt

[^1_14]: https://zenn.dev/microsoft/articles/91e88d7914e5bc

[^1_15]: https://github.com/qshi47/fenicsx/blob/main/ChangeLog.rst


---

# お願いします

では、そのまま使い始めやすい **最小だけど実務向き** のテンプレートをまとめます。GitHub Copilot では、repo-wide instructions は `.github/copilot-instructions.md`、path-specific instructions は `.github/instructions/*.instructions.md`、prompt files は `.github/prompts/*.prompt.md`、agent向け指示は `AGENTS.md` に置く整理が基本です。[^2_1][^2_2][^2_3]

## 推奨ファイル

まずは次の5ファイルで十分です。path-specific instructions は `applyTo` を使って対象パスを絞る形が推奨されています。[^2_4][^2_5]

```text
.github/
  copilot-instructions.md
  instructions/
    fenics.instructions.md
    tests.instructions.md
  prompts/
    implementation-plan.prompt.md
AGENTS.md
```


## copilot-instructions.md

これは常時効く全体方針です。GitHub Docsでも、custom instructions は「プロジェクト理解」「build/test/validate 方法」を伝える用途として案内されています。[^2_5][^2_6]

```md
# Repository instructions for GitHub Copilot

This repository contains a FEniCSx-based topology optimization codebase.
Prioritize correctness, reproducibility, and testability over clever abstractions.

## Project goals
- Implement topology optimization workflows based on FEniCSx, UFL, PETSc, and mpi4py.
- Keep the first-class use case as compliance minimization with a volume constraint.
- Favor implementations that are easy to verify on small benchmark cases.

## Coding rules
- Use Python 3.12+ syntax with type hints for public functions.
- Prefer small, explicit modules over large utility layers.
- Keep numerical kernels readable; do not hide weak forms behind excessive abstraction.
- Use descriptive names for state variables, density variables, filtered density, and sensitivities.
- Add concise NumPy-style docstrings to public classes and functions.
- Avoid introducing dependencies unless clearly justified.

## FEniCSx conventions
- Express PDEs using UFL forms whenever possible.
- Separate mesh creation, function space definition, variational forms, solver setup, and optimization updates.
- Keep state variables, design variables, and filtered/projected variables as distinct objects.
- Be explicit about boundary conditions, material interpolation, and solver parameters.
- Do not silently switch between plane stress and plane strain; require the code to state it clearly.

## Optimization conventions
- Default baseline approach: SIMP + density filter + OC update.
- Treat MMA as optional and isolated behind a clear interface.
- Volume constraints must be explicit and testable.
- Filtering/projection steps must be implemented so they can be unit-tested independently.

## File organization
Prefer code organized roughly as:
- `src/.../mesh.py`
- `src/.../physics.py`
- `src/.../filters.py`
- `src/.../objective.py`
- `src/.../optimizer.py`
- `src/.../driver.py`

## Validation expectations
Whenever adding or changing numerical logic:
- add or update a small deterministic test if possible;
- verify the change on a small benchmark mesh;
- report assumptions, limitations, and failure modes in code comments or docs when relevant.

## What to avoid
- Hidden global state.
- Overly generic solver frameworks before the baseline problem works.
- Large refactors mixed with numerical-method changes in one patch.
- Notebook-only workflows for core functionality; maintain a runnable CLI or script entry point.
```


## fenics.instructions.md

これは `src` 配下専用にして、FEniCSx 実装ルールだけを濃くします。path-specific instructions は、マッチしたパスに対してだけ効かせるのが要点です。[^2_3][^2_4]

```md
---
applyTo: "src/**/*.py"
---

# FEniCSx source instructions

When editing files under `src/`, optimize for mathematical clarity and implementation traceability.

## Required structure
- Keep PDE definition, constitutive law, and optimization update logic separable.
- Prefer pure functions for assembling forms, filters, and update steps.
- Make inputs and outputs explicit; avoid side effects unless required by FEniCSx objects.

## Numerical implementation rules
- Write UFL expressions clearly and keep them near the governing equation they represent.
- Keep interpolation laws such as SIMP or RAMP in dedicated functions.
- Make regularization, filter radius, penalty, and projection parameters explicit arguments.
- When introducing continuation schedules, document the update rule in code comments.

## Solver rules
- PETSc options should be centralized rather than duplicated.
- Use clear names for linear and nonlinear solver setup helpers.
- Do not bury solver tolerances inside unrelated helper functions.

## Review checklist for generated code
Before proposing code, check:
- Is the physical meaning of each field clear?
- Can the filter/update step be tested independently?
- Are assumptions about dimensionality, boundary conditions, and material model explicit?
- Is there any accidental coupling between optimization state and PDE solve state?
```


## tests.instructions.md

数値コードでは、Copilot がテストを軽視しやすいので、ここは分けた方が効きます。Copilot code review でも repo-wide と path-specific instructions が使われます。[^2_4][^2_3]

```md
---
applyTo: "tests/**/*.py"
---

# Test instructions

Tests in this repository should be fast, deterministic, and numerically meaningful.

## Principles
- Prefer small meshes and short runs.
- Test one numerical property per test.
- Use tolerances that are justified, not arbitrary.

## What to test
- Basic assembly and solve smoke tests.
- Volume fraction constraint behavior.
- Filter behavior on simple synthetic density fields.
- Monotonicity or sanity checks for interpolation laws.
- Regression tests for benchmark cases when changing optimization logic.

## Preferred style
- Use pytest.
- Keep fixtures lightweight.
- Avoid tests that require long optimization runs unless explicitly marked as slow.
- When exact equality is inappropriate, use clear relative or absolute tolerances and explain why.

## Anti-patterns
- Snapshotting large arrays without explaining what property matters.
- Hidden dependence on random seeds.
- Tests that only assert that code runs without checking a meaningful quantity.
```


## AGENTS.md

`AGENTS.md` は agent 的な実行フローを書く場所として有効です。GitHub のサポート表でも、cloud agent は `AGENTS.md` を agent instructions として扱います。[^2_2][^2_3]

```md
# AGENTS.md

## Purpose
This repository develops a FEniCSx-based topology optimization program.
Agents working here must preserve reproducibility, numerical clarity, and reviewability.

## Working rules
1. Do not mix numerical-method redesign with broad codebase cleanup in one change.
2. Start from the simplest benchmark that can expose the requested behavior.
3. Prefer small, reviewable patches.
4. Explain assumptions explicitly in PR summaries and code comments when they affect the method.
5. If a requested feature is under-specified, propose a baseline formulation before implementing.

## Expected workflow
1. Read repository instructions and any path-specific instructions that apply.
2. Identify whether the task changes:
   - PDE formulation,
   - material interpolation,
   - filtering/projection,
   - optimizer update rule,
   - solver settings,
   - benchmarking/tests.
3. For PDE or optimization changes, first describe the intended formulation in plain language.
4. Implement the smallest coherent change.
5. Add or update tests.
6. Summarize validation steps and known limitations.

## Numerical safety checks
When modifying topology optimization logic, explicitly verify:
- objective definition;
- constraint definition;
- density bounds;
- filter or projection placement;
- update rule inputs and outputs;
- reproducibility on a small benchmark case.

## Patch preferences
- Prefer editing existing modules over introducing new layers.
- Prefer explicit function names over abstract base classes.
- Keep default parameters conservative and documented.

## Output expectations
A good change should include:
- concise implementation notes,
- targeted tests,
- clear statement of what benchmark or scenario was used for validation.
```


## implementation-plan.prompt.md

prompt files は再利用タスク向けです。GitHub Docs では `.github/prompts/*.prompt.md` に置き、VS Code などで `/name` として呼び出す形が案内されています。[^2_7][^2_8][^2_1]

```md
---
mode: ask
description: Create an implementation plan for a FEniCSx topology optimization feature
---

# Context

You are helping with a FEniCSx-based topology optimization repository.

# Task

Create an implementation plan for the following feature or change:

${input:feature_request:Describe the feature, bugfix, or refactor}

# Requirements

Please produce:

1. A short problem statement.
2. The governing numerical components involved, choosing from:
   - mesh/setup
   - function spaces
   - variational forms
   - constitutive interpolation
   - density filtering
   - projection
   - objective and constraints
   - optimizer update
   - PETSc solver configuration
   - regression tests
3. A proposed module-level change list.
4. A minimal implementation sequence in small reviewable steps.
5. A test plan using small deterministic benchmark cases.
6. Risks or ambiguities that should be resolved before coding.

# Constraints

- Prefer the simplest viable baseline.
- Avoid over-engineering.
- Assume the repository values reproducibility and testability.
- If the request is under-specified, explicitly state assumptions.
```


## 運用のコツ

一番大事なのは、instructions に **理想論を全部書かない** ことです。GitHub の customization でも、always-on な instructions と task-specific な prompt/skills を分ける考え方が前提です。[^2_9][^2_2]
この案件では、常時ルールは 20〜40 行程度に抑え、長い数値手順は skill か prompt に逃がすと、Copilot の出力が安定しやすいです。[^2_1][^2_2]

実務では次の順番が使いやすいです。

- 仕様を chat で決める
- `/implementation-plan` を呼ぶ[^2_1]
- その計画を少し修正してから実装させる
- PR で code review に path-specific instructions を効かせる[^2_4]

次は、**FEniCSx向け skill (`.github/skills/topopt-update-loop/SKILL.md`) のテンプレート** まで続けて作るのが一番効果的です。
<span style="display:none">[^2_10][^2_11][^2_12][^2_13][^2_14][^2_15]</span>

<div align="center">⁂</div>

[^2_1]: https://docs.github.com/zh/enterprise-cloud@latest/copilot/tutorials/customization-library/prompt-files/your-first-prompt-file

[^2_2]: https://docs.github.com/en/copilot/reference/customization-cheat-sheet

[^2_3]: https://docs.github.com/en/copilot/reference/custom-instructions-support

[^2_4]: https://github.blog/changelog/2025-09-03-copilot-code-review-path-scoped-custom-instruction-file-support/

[^2_5]: https://docs.github.com/ja/copilot/how-tos/configure-custom-instructions/add-repository-instructions

[^2_6]: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions

[^2_7]: https://docs.github.com/ja/copilot/tutorials/customization-library/prompt-files/your-first-prompt-file

[^2_8]: https://docs.github.com/en/copilot/tutorials/customization-library/prompt-files

[^2_9]: https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills

[^2_10]: https://github.com/microsoft/vscode-copilot-chat/blob/main/assets/prompts/skills/agent-customization/SKILL.md

[^2_11]: https://dev.to/anchildress1/everything-i-know-about-github-copilot-instructions-from-zero-to-onboarded-for-real-4nb0

[^2_12]: https://docs.github.com/ja/copilot/tutorials/customization-library/prompt-files

[^2_13]: https://github.com/github/copilot-cli-for-beginners/blob/main/04-agents-custom-instructions/README.md

[^2_14]: https://qiita.com/shiba8/items/2fda1a3cfa78f2d8d3b8

[^2_15]: https://tsubalog.hatenablog.com/entry/2026/02/23/224208


---

# ちなみに今後、以下の拡張を予定しています。

・剛性最大化問題だけでなく他の目的関数へも拡張
・弾性体だけでなく他のフィジックスの問題にも拡張
・GUI操作による境界条件や解析条件の指定可能に拡張

この場合、各々の.mdファイルに変更を加える必要はないでしょうか？まずは提案いただいた内容で良い？

はい、**まずは前回の最小構成で始めて大丈夫**です。今挙げられている拡張は将来かなり重要ですが、現段階で全部を instructions に織り込むより、まず「弾性体・compliance 最小化の基準実装」を安定化させ、その後に `instructions` と `skills` を段階的に分割・追加する方が Copilot の挙動は安定します。[^3_1][^3_2]

## 今すぐの判断

今の段階では、前回提案した `.github/copilot-instructions.md`、`fenics.instructions.md`、`tests.instructions.md`、`AGENTS.md`、`implementation-plan.prompt.md` で十分です。[^3_3][^3_4]
理由は、custom instructions は broad に常時効く文脈向きで、将来拡張の詳細設計まで最初から詰め込むと、常に長い前提が効いてしまい、現行の「まず基準問題を正しく作る」という目的に対してノイズになりやすいからです。[^3_2][^3_1]

## 直した方がよい点

ただし、**何も変えなくてよい**わけではありません。将来の多目的化・多物理化・GUI化を見越して、repo-wide instructions の文言だけは少し柔らかくしておくのがおすすめです。[^3_5][^3_1]
たとえば「Default baseline approach: SIMP + density filter + OC update」のような記述は残しつつ、「初期標準であり、唯一の方式ではない」と明示しておくと、後で他の目的関数や physics を追加しやすくなります。[^3_6][^3_5]

前回テンプレートのうち、次の3か所だけ軽く修正すると良いです。

- `copilot-instructions.md`
    - 「compliance minimization with a volume constraint」を**first-class baseline**と書き、将来は他目的関数へ拡張予定と追記する。
- `fenics.instructions.md`
    - 「2D linear elasticity 専用」に見えるニュアンスを避け、`physics.py` を弾性体に固定しすぎない。
- `AGENTS.md`
    - 「PDE formulation を変える変更では、共通 interface を崩さない」旨を足す。


## 将来の増設方針

GitHub Copilot の整理では、広く適用されるルールは custom instructions、特定ワークフローは agent skills、単発の定型作業は prompt files が向いています。[^3_1]
なので、今後の3拡張は **既存 md を大改造するより、段階ごとに path-specific instructions や skills を足す** 方がきれいです。[^3_7][^3_8]

### 1. 目的関数の拡張

compliance 以外の目的関数を入れる段階では、`objective.py` や `optimization/` 配下に path-specific instructions を追加するのが自然です。`*.instructions.md` は `applyTo` で対象パスを絞れるため、目的関数まわりだけ別ルールを当てられます。[^3_7][^3_3]
この段階では `objectives.instructions.md` を追加して、「各 objective は value, gradient, required state, normalization を明示」「制約との責務分離」などを書くのが有効です。[^3_7]

### 2. 他フィジックスへの拡張

これは一番、既存 instructions を見直す価値があります。elasticity 前提が強い文言を repo-wide に残しすぎると、熱伝導や流体、拡散などへ広げる際に Copilot が毎回弾性体の構文へ引っ張られやすくなるからです。[^3_2][^3_1]
ただし今すぐ全面改訂は不要で、まずは baseline のままで始め、他 physics に着手する時点で `physics.instructions.md` や `multiphysics.instructions.md` を足せば十分です。[^3_3][^3_7]

そのときの設計原則は次のように書くと良いです。

- state equation と optimization logic を分離する。
- 物理依存部分は `physics/elasticity.py`, `physics/heat.py` のように分ける。
- objective は physics 非依存な interface から呼ぶ。
- material interpolation と filter は再利用できるかを先に検討する。


## GUI 拡張

GUI は数値ソルバと性質がかなり違うので、最初から同じ instructions に混ぜない方がよいです。frontend や app 層用に path-scoped instructions を分けるのが GitHub の想定とも合っています。[^3_1][^3_7]
GUI に進む段階では、たとえば `gui.instructions.md` を追加し、対象を `gui/**`, `webapp/**`, `app/**` のように絞って、入力検証、境界条件フォーム、ジョブ実行、結果可視化のルールを書くのが良いです。[^3_7]

この拡張では、むしろ md の追加先は `instructions/` と `prompts/` です。

- `gui.instructions.md`
- `boundary-conditions.prompt.md`
- `analysis-case-review.prompt.md`


## 私のおすすめ順

私なら、**今は前回案で開始し、ただし `copilot-instructions.md` だけ将来拡張に耐える表現へ少し修正**します。[^3_5][^3_1]
その後、拡張が現実化したタイミングで次の順に増やします。[^3_8][^3_7]

1. 今すぐ
    - 前回の5ファイルで開始
    - baseline は elasticity + compliance
2. 目的関数拡張の直前
    - `objectives.instructions.md` 追加
3. 他 physics 着手時
    - `physics.instructions.md` 追加
    - repo-wide の elasticity 色を弱める
4. GUI 着手時
    - `gui.instructions.md` 追加
    - GUI専用 prompt/skill 追加

要するに、**今の段階で全部書き換える必要はありません。まずは提案内容で良く、ただし “baseline であって固定仕様ではない” という一文だけ足すのが最適**です。[^3_2][^3_1]

必要なら次に、前回の `copilot-instructions.md` を **将来拡張対応版に書き直した完成版** をそのまま貼ります。
<span style="display:none">[^3_10][^3_11][^3_12][^3_13][^3_14][^3_15][^3_16][^3_17][^3_9]</span>

<div align="center">⁂</div>

[^3_1]: https://docs.github.com/en/copilot/reference/customization-cheat-sheet

[^3_2]: https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions/your-first-custom-instructions

[^3_3]: https://docs.github.com/en/copilot/reference/custom-instructions-support

[^3_4]: https://docs.github.com/ja/copilot/how-tos/configure-custom-instructions-in-your-ide/add-repository-instructions-in-your-ide

[^3_5]: https://docs.github.com/ja/copilot/how-tos/configure-custom-instructions/add-repository-instructions

[^3_6]: https://docs.github.com/en/copilot/concepts/prompting/response-customization

[^3_7]: https://github.blog/changelog/2025-09-03-copilot-code-review-path-scoped-custom-instruction-file-support/

[^3_8]: https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills

[^3_9]: https://github.blog/changelog/2025-08-28-copilot-coding-agent-now-supports-agents-md-custom-instructions/

[^3_10]: https://docs.github.com/ko/copilot/reference/customization-cheat-sheet

[^3_11]: https://github.com/nedcodes-ok/cursorrules-collection/blob/main/rules-mdc/ai-tools/copilot-instructions.mdc

[^3_12]: https://github.com/orgs/community/discussions/179953

[^3_13]: https://github.com/skills/customize-your-github-copilot-experience

[^3_14]: https://docs.github.com/ko/copilot/how-tos/configure-custom-instructions/add-repository-instructions?tool=copilotcli

[^3_15]: https://github.com/mrako/copilot-cheatsheet

[^3_16]: https://github.com/github/copilot-cli-for-beginners/blob/main/04-agents-custom-instructions/README.md

[^3_17]: https://docs.github.com/en/copilot/tutorials/customization-library

