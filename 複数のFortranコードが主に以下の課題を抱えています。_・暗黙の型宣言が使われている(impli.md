<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# 複数のFortranコードが主に以下の課題を抱えています。

・暗黙の型宣言が使われている(implicit noneが使われていない)ため、サブルーチン間で同じ変数名でも型が異なる可能性がある。
・サブルーチン間の変数のやり取りが、引数ではなくCOMMONで定義された変数を呼び出しあうことでやり取りしているため、どこでその変数が更新されているか分かりにくい。

これらのコードをgithub copilotを用いて効率よく修正するための、instructionsやagent skills,mcp,spec-kitの用い方があれば教えてください。

はい。Fortran の「implicit none 未使用」と「COMMON 依存」を直す作業は、GitHub Copilot を“その場しのぎの補完”として使うより、**instructions で変換方針を固定し、agent mode で小さく反復し、spec-kit で修正ルールを仕様化する**ほうが安定します。[^1][^2][^3]

## 全体方針

GitHub Docs では、Copilot に対して個人用・リポジトリ用の custom instructions を与えられ、特にリポジトリ用 instructions では「このプロジェクトをどう理解し、どう build/test/validate するか」を継続的に伝えられます。[^2][^4][^1]
また agent mode は、Copilot が計画を立て、複数ファイルを横断して編集し、コマンド実行やエラー確認まで反復できるため、COMMON の段階的除去や interface 整備のような多段階作業と相性が良いです。[^2]

あなたのケースでは、まず「修正ポリシー」を instructions に固定し、次に agent mode で“1 COMMON ブロック単位”または“1 呼び出し系統単位”で変更させるのが安全です。MCP はコード外の文脈や補助機能を足すために使い、Spec Kit は「どう直すべきか」を曖昧にしないための設計書として使うのが効果的です。[^3][^5][^1][^2]

## instructions の書き方

リポジトリ単位では `.github/copilot-instructions.md` を置く方法が案内されており、リポジトリ全体に効かせる `copilot-instructions.md` と、特定パス向けの `.instructions.md` を使い分けられます。[^4][^6]
Fortran 改修では、全体ルールを `.github/copilot-instructions.md` に置き、古い数値計算コアや I/O 周辺だけ別ルールを与えたいなら path-specific instructions を併用するのが向いています。[^4][^2]

例えば、instructions には次のような内容を入れると実務で使いやすいです。

- すべての program / module / subroutine / function に `implicit none` を入れる。[^2]
- 暗黙型に依存していた識別子は、呼び出し元・呼び出し先を横断して型を一致させる。[^2]
- `COMMON` 変数は新規追加禁止、既存は段階的に引数か module 変数へ置換する。[^2]
- 置換時は「意味保存」を優先し、数値結果を変えない。[^2]
- 変更ごとに call tree を簡潔に示し、「どの変数がどこから渡るか」を説明する。
- 大きな一括変更は避け、1 回の提案で 1 系統だけ直す。
- 可能なら interface を明示し、引数の intent を付ける。
- 名前変更は最小限にし、まず型安全化、次に COMMON 除去、最後に整理の順で進める。

実際の冒頭文は、たとえば次のようにするとよいです。

> This repository contains legacy Fortran code.
> Preserve numerical behavior first.
> Always add `implicit none` before any other refactor.
> Replace `COMMON`-based data flow incrementally with explicit arguments or modules.
> For every change, explain variable ownership, where each value is updated, and why the change is behavior-preserving.

この種の instructions は、Copilot に「単なる書き換え」ではなく「安全な移行手順」を守らせるために有効です。[^1][^2]

## agent mode の使い方

agent mode は multi-step task を end-to-end で進め、必要ならコマンド実行やエラー修正まで繰り返せるので、古い Fortran の局所的モダナイズに向いています。[^2]
ただし COMMON 除去を一気にやらせると壊れやすいので、タスクを小さく切るのが重要です。[^7][^2]

おすすめの依頼単位は次の順です。

1. まず解析だけさせる。
「`COMMON /blk1/` を参照・更新している全 subroutine/function/program を列挙し、読み取り/書き込みを分類して」と依頼します。
2. 次に `implicit none` 導入だけ。
「この 3 ファイルに `implicit none` を入れ、足りない宣言を補って。挙動変更はしないで」と限定します。
3. 次に `COMMON` 置換。
「`/blk1/` のうち `a,b,c` だけを explicit arguments に変え、call chain 全体を更新して」と狭めます。
4. 最後に確認。
「変更前後で型不一致の可能性、未宣言変数、書き込み箇所の追跡性がどう改善したかをまとめて」とさせます。

Copilot への実際の指示文は、次のような形が有効です。

- `COMMON /STATE/` を使う呼び出し系統を調査し、更新元と参照先を表にして。
- まず `implicit none` と明示宣言だけ追加して。変数名は変えないで。
- 次に `COMMON /STATE/` の `dt, time, step` を引数化して。変更対象は call tree 全体だが、それ以外の COMMON は触らないで。
- 各編集後に、修正したファイル、追加した引数、変更理由、残課題を箇条書きで出して。

この進め方なら、agent mode の自律性を使いつつ、変更範囲を人間が制御できます。[^8][^2]

## MCP の使いどころ

MCP は Copilot に外部ツールや文脈を追加する仕組みで、IDE、CLI、cloud agent など複数の面で使えます。[^1]
GitHub の説明では、必要な toolset だけ有効化したほうが性能と安全性が上がるので、Fortran 改修でも“盛りすぎない”のが大事です。[^1]

この用途で有用なのは次の系統です。

- GitHub MCP
issue、PR、コード検索、レビュー文脈を Copilot に渡しやすくなります。[^1]
- ドキュメント/社内知識系 MCP
「この COMMON ブロックは物理的に何を表すか」「この配列の次元規約は何か」といった設計背景を引けると、誤変換が減ります。[^1]
- テスト/解析系 MCP
既存の回帰試験、静的解析、ビルドログを参照できると、agent mode の修正ループが安定します。[^1]

Fortran 改修向けには、MCP で何でも繋ぐより、次の 3 つに絞るのがおすすめです。

- GitHub MCP: issue・PR・コード検索用。[^1]
- ビルド/テスト結果に触れる手段: 既存 CI の失敗箇所確認用。[^1]
- 設計資料参照: 物理量や変数意味の確認用。[^1]

特に GitHub Docs では、toolsets を絞ると tool selection accuracy が上がり、不要な機能を消すと context window も節約できると説明されています。[^1]
そのため、Fortran リファクタリングでは「Issue/PR/Code Search/Actions」中心にし、関係ない周辺ツールは切る方がよいです。[^1]

## Spec Kit の使い方

Spec Kit は GitHub のオープンソースな spec-driven development 用ツールキットで、Copilot などの coding agent と組み合わせて、spec、plan、tasks を順に作る流れを提供します。[^9][^5][^3]
曖昧な「古いコードをきれいにして」ではなく、「何を、どこまで、どう安全に直すか」を文章で固定できるので、今回のような保守改修にかなり向いています。[^10][^3]

あなたのケースなら、新機能開発ではなくても十分使えます。spec には次を明記します。

- 目的: implicit typing を除去し、データフローを明示化する。[^5]
- 非目的: 数値アルゴリズム自体は変更しない。
- 受け入れ条件:
    - すべての対象単位に `implicit none` がある。
    - 対象 `COMMON` が引数または module に置換される。
    - 変数の read/write 箇所が追跡できる。
    - 既存テストまたは代表ケースの出力差が許容内である。
- edge cases:
    - EQUIVALENCE や SAVE と絡む COMMON。
    - include ファイル経由で宣言されている変数。
    - 配列次元が呼び出し側と被呼び出し側で暗黙に一致しているケース。

Spec Kit の一般的な流れとして、`specify init` でひな型を作り、`/specify` で高レベル要求、`/plan` で技術方針、`/tasks` で実装タスクへ落とすやり方が紹介されています。[^9][^3][^5]
Fortran 改修では、`tasks.md` を次のように刻むと Copilot が暴走しにくいです。

- Task 1: COMMON ブロック一覧と参照関係の棚卸し
- Task 2: 対象ディレクトリに `implicit none` 追加
- Task 3: 未宣言変数の型明示と型不一致の修正
- Task 4: `COMMON /blkA/` を引数化
- Task 5: interface / intent 整備
- Task 6: 回帰テストと差分確認
- Task 7: 次の COMMON ブロックへ進む


## 実運用のおすすめ

一番効率がよいのは、次の 4 層で固定する方法です。[^3][^2][^1]


| 層 | 役割 | Fortran 改修での中身 |
| :-- | :-- | :-- |
| Personal instructions | あなた個人の好み | 変更は小さく、説明は日本語、差分は最小限。[^11] |
| Repository instructions | プロジェクト共通ルール | `implicit none` 必須、COMMON 新規禁止、挙動保存優先。[^1][^6] |
| Agent mode | 実際の反復編集 | 1 COMMON/1 call tree 単位で解析→修正→確認。[^2] |
| Spec Kit | 作業仕様の固定 | 受け入れ条件、非目的、分割タスクを明文化。[^3][^5] |

実際には、最初に `.github/copilot-instructions.md` を作り、その後 Spec Kit で「legacy Fortran modernization」用 spec を 1 本作り、agent mode にはその spec/task を読ませながら進めるのがやりやすいです。[^6][^9][^3]

## すぐ使える雛形

まず repository instructions の最小雛形です。

```md
# Legacy Fortran modernization rules

- Preserve numerical behavior unless explicitly asked otherwise.
- Add `implicit none` to every program unit you touch.
- Do not rely on implicit typing.
- Do not introduce new COMMON blocks.
- Replace COMMON-based shared state incrementally with explicit arguments or modules.
- Prefer small, reviewable diffs.
- When replacing COMMON, update the full call chain consistently.
- Add or update interfaces and `intent(in|out|inout)` when possible.
- Before editing, identify where each shared variable is read and written.
- After editing, summarize:
  - files changed
  - variables retyped
  - COMMON members replaced
  - remaining migration work
```

次に、agent mode への依頼テンプレートです。

```txt
Analyze COMMON /STATE/ across this repository.
List every program unit that reads or writes each member.
Then refactor only the variables time, dt, and istep to explicit arguments.
Add implicit none to touched units.
Do not change algorithms or variable names unless necessary.
At the end, summarize the updated call chain and any remaining COMMON dependencies.
```

最後に、Spec Kit の spec に入れる acceptance criteria 例です。

```md
## Acceptance Criteria
- All touched Fortran program units contain `implicit none`.
- No touched unit depends on implicit typing.
- Selected COMMON block members are removed from COMMON usage and passed explicitly.
- Read/write ownership of migrated variables is traceable from call signatures.
- Regression outputs for representative cases remain unchanged within agreed tolerance.
```

必要なら次に、**Fortran 保守向けの `.github/copilot-instructions.md` 完成版**と、**Spec Kit の spec.md / plan.md の叩き台**をそのまま貼れる形で日本語で作ります。
<span style="display:none">[^12][^13][^14][^15]</span>

<div align="center">⁂</div>

[^1]: https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions

[^2]: https://devblogs.microsoft.com/visualstudio/agent-mode-is-now-generally-available-with-mcp-support/

[^3]: https://github.github.com/spec-kit/

[^4]: https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions/your-first-custom-instructions

[^5]: https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/

[^6]: https://github.blog/changelog/2025-01-21-custom-repository-instructions-are-now-available-for-copilot-on-github-com-public-preview/

[^7]: https://dev.to/carlosjcastrog/github-copilot-in-2026-is-not-what-you-think-it-is-anymore-ij3

[^8]: https://github.blog/jp/2025-04-07-github-copilot-agent-mode-activated/

[^9]: https://github.com/LinkedInLearning/spec-driven-development-with-github-spec-kit-4641001

[^10]: https://developer.microsoft.com/blog/spec-driven-development-spec-kit

[^11]: https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/configure-custom-instructions/add-personal-instructions

[^12]: https://github.blog/changelog/2026-04-02-copilot-organization-custom-instructions-are-generally-available/

[^13]: https://www.youtube.com/watch?v=ZlrQJQV14xQ

[^14]: https://docs.github.com/en/copilot/concepts/context/mcp

[^15]: https://blog.serverworks.co.jp/github-spec-kit-guide

