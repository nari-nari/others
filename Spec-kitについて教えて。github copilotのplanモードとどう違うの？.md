<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Spec-kitについて教えて。github copilotのplanモードとどう違うの？

Spec Kit は「仕様駆動開発（Spec‑Driven Development）」用のテンプレート＆エージェント群で、仕様づくり〜実装までを一連のプロセスとして支えるツールキットです。 一方 GitHub Copilot の Plan モードは、その中の「計画立て」部分だけに特化した Copilot チャットモード（エージェント）です。[^1_1][^1_2][^1_3][^1_4][^1_5][^1_6]

以下で役割と違いを整理します。

## Spec Kitとは何か

- GitHub が OSS として公開している、スペック駆動開発向けのプロジェクトテンプレート＆ワークフロー集です。[^1_5][^1_7][^1_1]
- `clarify → specify → plan → tasks → implement` のように、質問・仕様化・計画・タスク分解・実装を段階的に進める前提の構成になっています。[^1_3][^1_8]
- リポジトリには `spec.md` や `plan.md` など、各ステップで生成される成果物の型が用意されており、Copilot CLI や各種 AI エージェントと連携して、コマンド一発でそのステップを進められるようになっています。[^1_8][^1_9][^1_1][^1_3]

ざっくりいうと「SDD 用のプロジェクト雛形＋/specify /plan などの一連コマンドを定義したキット」です。[^1_1][^1_5][^1_8]

## Copilot Planモードとは何か

- GitHub Copilot Chat の一つのモードで、「コードを直接いじらずに計画立てに特化したエージェント」です。[^1_2][^1_4][^1_6]
- 既存コードの調査、要件の整理、スコープの切り出し、大きなタスクの分解などを行い、実装前の計画（プラン）を文書として提示します。[^1_4][^1_6]
- 対話的で、途中で複数案を提示してこちらに選ばせたり、オープンクエスチョンを投げて要件の穴を埋めたりする設計になっています。[^1_6][^1_4]

つまり「Copilot のチャットモードの一種で、企画・設計フェーズ専用のプランナー」という位置づけです。[^1_4][^1_6]

## 両者の役割の違い

- Spec Kit
    - 仕様駆動開発そのものの「フレームワーク＋テンプレート＋コマンド群」。
    - リポジトリ構成や `/constitution` `/specify` `/plan` `/tasks` `/implement` などの一連フローを含み、「プロジェクトの進め方」を丸ごとパッケージ化しています。[^1_9][^1_3][^1_8]
    - Copilot 以外のエージェント（Claude Code など）とも組み合わせて使える前提です。[^1_8][^1_9]
- Copilot Plan モード
    - 「計画立て」という工程だけを強化する Copilot Chat のモード。
    - どんなプロジェクト構成でも動く汎用プランナーで、Spec Kit に依存していません。[^1_2][^1_6][^1_4]
    - 生成する成果物（プラン文書）の形式はプロジェクト側で決めるか、Chat の指示で整えるイメージです。[^1_6]


## 開発フロー上での位置づけ

- Spec Kit を使うと、
    - `/clarify` で要件のあいまいさを洗い出し、
    - `/specify` で仕様を文書化し、
    - `/plan` `/tasks` で実装プランとタスク一覧を作り、
    - `/implement` でコードまで生成、と「仕様→計画→実装」までの一連が前提化されます。[^1_10][^1_3][^1_8]
- Plan モードはこの中の「/plan に相当する思考フェーズ」を単独で強くした存在で、Spec Kit の `/plan` に代えて Plan モードを使う、といった組み合わせもできます。[^1_3][^1_10][^1_6]


## どう使い分けるとよいか

- 「プロジェクト全体を SDD で回したい」「仕様書とプラン、タスクをリポジトリにきちんと残したい」
→ Spec Kit をベースに、Copilot（や他モデル）をエージェントとして呼び出す構成が向いています。[^1_11][^1_9][^1_1][^1_3]
- 「今あるリポジトリで、とりあえずこの機能の実装プランだけ整理したい」
→ VS Code の Copilot Plan モードだけを使って、要件整理＋タスク分解をしても十分です。[^1_4][^1_6]
- 「Spec Kit を使っているが、Plan の精度をもっと上げたい」
→ `/speckit.plan` を呼ぶときのモデルを Plan モード相当のエージェント（論理に強いモデル）にする運用がよく紹介されています。[^1_10][^1_9]

Spec Kit を試してみたい前提でお話してきましたが、今の開発スタイルに近いほう（「最初から SDD で型を入れたい」か「まずは小さくプランだけ欲しい」か）を教えてもらえると、もう少し具体的なおすすめ運用（コマンド例や VS Code の設定）も出せます。
<span style="display:none">[^1_12][^1_13][^1_14][^1_15]</span>

<div align="center">⁂</div>

[^1_1]: https://www.ai-souken.com/article/what-is-speckit-github

[^1_2]: https://zenn.dev/microsoft/articles/43e010c65faa9a

[^1_3]: https://developers.gnavi.co.jp/entry/advent-calendar-251222-1

[^1_4]: https://blog.nextscape.net/archives/2025/11/03/222324

[^1_5]: https://aadojo.alterbooth.com/entry/2025/09/06/020000

[^1_6]: https://qiita.com/axzxs2001/items/6257c6d540371a52dbd9

[^1_7]: https://gihyo.jp/article/2025/09/github-spec-kit

[^1_8]: https://www.youtube.com/watch?v=ZRKINFSegXM

[^1_9]: https://zenn.dev/ricckyyy/articles/speckit-getting-started

[^1_10]: https://note.com/createrns/n/n2a502764629f

[^1_11]: https://qiita.com/goataka/items/66ecf5f472208d6185ce

[^1_12]: https://www.reddit.com/r/GithubCopilot/comments/1r8ndz8/spec_kit_vs_cli_plan_mode_is_spec_kit_dead/

[^1_13]: https://qiita.com/spc_ksudoh/items/03ea948a8850b1bdb03f

[^1_14]: https://qiita.com/hisaho/items/a77fc3726f5b37b575f3

[^1_15]: https://toranoana-lab.hatenablog.com/entry/2025/12/29/120000


---

# 複数の長文FortranレガシーコードのリファクタリングをするにあたってSDDを利用すべきかお尋ねしたいです。

複数の長大な Fortran レガシーコードを「徐々に整理していく」リファクタリングなら、SDD（Spec‑Driven Development）は「必須ではないけれど、条件が合えばかなり有効な選択肢」です。 特に、段階的に仕様を可視化してから変更していきたい場合には相性が良いです。[^2_1][^2_2]

## Fortranレガシーのリファクタリングで重要なこと

- レガシー Fortran の事前改善では、GOTO の除去やループ構造の明確化など、段階的な構造化が現実的な戦略です。[^2_1]
- 配列インデックスの統一なども、一気に変えるのではなく「一つのループ・一つの配列」単位で進めてテストし、段階的に内的品質を上げていくアプローチが推奨されています。[^2_3][^2_1]
- こうしたリファクタリングは、外部から見た振る舞いを変えずに内部構造だけを改善する作業であり、設計情報が欠落しているとリスクが高くなります。[^2_4][^2_3]

この「段階的に・仕様を保ちながら書き換える」という性質が、SDD 的な進め方とよく噛み合います。[^2_2][^2_3]

## SDDを使うと得られるメリット

- SDD プラグインや Spec Kit 系のツールは、「分析 → 設計 → 実装 → テスト」といったステップを明示して、AI と一緒に仕様や設計をテキストとして残すことを支援します。[^2_2]
- レガシー Fortran の場合でも、
    - 既存コードの挙動を「現状仕様」として分析・文章化する
    - どの範囲をどのステップでリファクタリングするか設計する
    - 各ステップごとにテスト観点を整理する
という形で SD 的なプロセスを導入できます。[^2_1][^2_2]
- 結果として、「なぜこの変更をしたのか」「どこまで挙動を保証しているのか」の記録が残りやすく、将来の保守担当者にも説明しやすくなります。[^2_3][^2_2]


## SDDが特にハマるケース

- 対象コードが非常に大きく、暗黙仕様がコードの中にしか存在しない。
- 人が変わる可能性が高く、「仕様・設計メモ」をちゃんと残しておきたい。
- 複数人で分担してリファクタリングするので、どのファイル・サブルーチンをどの粒度で触るか、事前にすり合わせたい。

こうした場合は、SDD で「分析・仕様化 → リファクタリング設計 → 実装・テスト」という枠を作っておくと、事故りにくくなります。[^2_2][^2_3][^2_1]

## SDDをあえて使わないほうがいいケース

- 小規模なコードで、挙動も自分が完全に把握しており、リファクタリングのスコープも狭い。
- 既に詳細な仕様書・設計書があり、それに沿って Fortran コードを整理するだけ。
- リファクタリングよりも「早く別言語に書き直したい」が主目的で、Fortran 側の構造改善は最低限でよい。

このような場合は、SDD の手順をフルで導入すると、ドキュメント作成コストばかり増えてしまう可能性があります。[^2_3][^2_1]

## 実務的なおすすめ

- いきなり「全部 SDD」にするのではなく、
    - まず 1 ファイル（または 1 機能）を対象に「現状仕様の文章化＋小さなリファクタリング計画」を SDD 的にやってみる。
    - そのときに AI（Copilot や Claude など）に、既存 Fortran コードを読ませて仕様を書かせる、テスト観点を洗い出させる、などを試す。
- 効果が感じられたら、
    - 「GOTO 置き換え」「インデックス統一」「共通サブルーチン抽出」など、パターンごとにテンプレ仕様・テンプレ設計を作って、SDD ツールに組み込む。

この「まず 1 機能だけ SDD でやってみて、効果を見てからスケールさせる」やり方が現実的だと思います。[^2_1][^2_2]

***

判断に一番効きそうなのは「その Fortran のコード量・規模」なので、おおよその規模（ファイル数や総行数のオーダー感）を教えてもらえますか？
<span style="display:none">[^2_10][^2_11][^2_12][^2_13][^2_14][^2_15][^2_5][^2_6][^2_7][^2_8][^2_9]</span>

<div align="center">⁂</div>

[^2_1]: https://www.nag-j.co.jp/fortran/fortran-python/02-refactoring.htm

[^2_2]: https://deku.posstree.com/generative_ai/sdd-plugin-overview/

[^2_3]: http://www.bohyoh.com/ITEE/SDD/2013A/SDD2013AA49.html

[^2_4]: http://www.bohyoh.com/ITEE/SDD/2015B/SDD2015BA49.html

[^2_5]: https://sxauroratsubasa.sakura.ne.jp/documents/sdk/pdfs/g2af02-FortranUsersGuide-034.pdf

[^2_6]: http://itpass.scitec.kobe-u.ac.jp/seminar/lecture/fy2007/071228/src/2007-12-28-Fortran_etc.ppt

[^2_7]: https://amanotk.github.io/fortran-resume-public/chap02.html

[^2_8]: https://www.r-ccs.riken.jp/fugaku/docs/manual/ja/lang/j2ul-2558-01z0.pdf

[^2_9]: https://wwwnucl.ph.tsukuba.ac.jp/~hinohara/compphys2-18/doc/fortran.pdf

[^2_10]: https://amanotk.github.io/fortran-resume-public/fortran-resume.pdf

[^2_11]: https://docwiki.embarcadero.com/RADStudio/Alexandria/ja/リファクタリングの概要

[^2_12]: http://ryokbys.web.nitech.ac.jp/pages/fortran

[^2_13]: https://www1.doshisha.ac.jp/~hdeguchi/fortran_90_95_I_v41.pdf

[^2_14]: https://docs.oracle.com/cd/E19422-01/819-4758/819-4758.pdf

[^2_15]: https://docs.oracle.com/cd/E19059-01/stud.10/819-1600/819-1600.pdf


---

# 10000行です。主に以下の課題を抱えています。

・暗黙の型宣言が使われている(implicit noneが使われていない)ため、サブルーチン間で同じ変数名でも型が異なる可能性がある。
・サブルーチン間の変数のやり取りが、引数ではなくCOMMONで定義された変数を呼び出しあうことでやり取りしているため、どこでその変数が更新されているか分かりにくい。

10,000 行規模で implicit と COMMON が絡むなら、「フル SDD をガッツリ導入」よりも「SDD 的な考え方だけを薄く取り入れる」くらいがコスパ良いと思います。implicit/COMMON 問題の性質的に、まずは安全な技術的ステップを決めて、そこにだけ SDD を当てるのが現実的です。[^3_1][^3_2][^3_3]

## いま抱えている2つの問題の整理

- 暗黙の型宣言（implicit）
    - IMPLICIT を使うと、変数名の先頭文字で暗黙に型が決まり、宣言漏れのバグや、サブルーチンごとに型が微妙に違うといった問題を引き起こします。[^3_3][^3_4]
    - IMPLICIT NONE を明示すれば「必ず型宣言が必要」になるので、宣言漏れ・意図しない型の使用をコンパイラが検出できるようになります。[^3_4][^3_3]
- COMMON ブロックによる共有状態
    - COMMON は「複数の有効範囲で同じストレージを共有する仕組み」で、どこで変数が更新されているかが追いづらく、局所的な変更が全体に波及しやすいです。[^3_2][^3_4]
    - 異なるデータ型を混ぜて定義できてしまうことも、型不整合やバグの温床になります。[^3_2][^3_4]

どちらも「仕様がコードの中にしかなく、暗黙的・グローバル」であることが根本原因なので、SDD（仕様を明示的に書き下す）と方向性は合います。[^3_5][^3_1]

## SDDを「フル導入」すべきか

- フル SDD（Spec Kit などで clarify/specify/plan/tasks/implement を1プロジェクト全部に回す）
    - メリット: なぜこのリファクタをしたか、どこまで挙動を保証しているかを細かく記録でき、将来の保守性は高い。[^3_5]
    - デメリット: 既に存在する 10,000 行の Fortran について、変更のたびに仕様・設計ドキュメントを書き起こすコストが重く、個人でやるとオーバーヘッドになりがち。
- 現実的には、
    - SDD を「作業ユニット（例: 1 つの COMMON ブロック、1 グループのサブルーチン）」ごとの軽量テンプレ的な運用に留める。
    - 「フロー全体」ではなく、「暗黙仕様を明示する部分」と「リファクタリング前後の差分仕様の整理」にだけ適用する。

このくらいのレベルで取り入れるほうが、労力とリスク低減のバランスが良いと思います。[^3_6][^3_5]

## おすすめの進め方（SDD“っぽく”使う）

Fortran の技術的ステップ自体はかなり定石があるので、それを「小さな仕様メモ＋タスクリスト」に落として進めるイメージです。[^3_1][^3_4][^3_6]

1. 暗黙型まわりのミニSDD

- ステップ 1: 現状把握（仕様メモ）
    - 主要なサブルーチンごとに「使っている変数名・推定される意味・推定型」をざっとメモ（AI にコードを読ませて列挙させるのもあり）。
- ステップ 2: 方針（設計メモ）
    - 「このファイルから順に IMPLICIT NONE を追加し、コンパイルエラーを見ながら型宣言を埋める」と決める。
- ステップ 3: タスク
    - ファイル/モジュール単位で、「IMPLICIT NONE を入れる」「コンパイラの未定義変数エラーを潰す」「型を揃える」といったチェックリストを作る。

この程度の粒度でも、「どこまで終わったか」「どの型に統一したか」が仕様として残るので、後から見返すときに役立ちます。[^3_3][^3_4]

2. COMMON ブロックまわりのミニSDD

- ステップ 1: COMMON の棚卸し（仕様メモ）
    - すべての COMMON ブロック名と構成要素を列挙し、「どのサブルーチンで参照・更新しているか」を簡易マップにする（AI＋正規表現で一気に抽出可能）。[^3_7][^3_2]
- ステップ 2: 新しい流儀の決定（設計メモ）
    - 例: 「まずは COMMON をそのままに、引数への置き換えは副作用の少ないグループから行う」「最終的にはモジュール＋use に移行する」などの方針を書く。[^3_4][^3_1]
- ステップ 3: リファクタリング単位
    - COMMON を使っている一群のサブルーチンを 1 ユニットとして、「このユニットは今後このインターフェースにする」という新仕様を簡単に定義し、
    - そのユニットについて「COMMON→引数 or モジュール変数」に置き換え、テストする。

ここも、「COMMON X はこの範囲でのみ使う」「このユニットのインターフェースはこうする」といった“仕様”を簡単にテキスト化してから手を入れると、安全に進めやすくなります。[^3_7][^3_2]

## どのくらいの重さでSDDを使うか

- やった方がいいライン
    - 変更前後で挙動を保証したいコアロジック。
    - COMMON で共有され、複数サブルーチンから更新される重要な状態。
    - 今後も変更が入りそうで、「設計の意図」を残しておきたい部分。
- 「メモ程度でいい」ライン
    - 単純な IMPLICIT NONE の追加と、それに伴う型宣言の追加だけの場所。
    - ロジックに踏み込まない、明らかなクリーンアップ（未使用変数削除など）。

全体を一律に SDD に乗せるより、「危ないところだけ SDD 的に厚く、その他は軽く」でメリハリをつけるのが 10,000 行には合っていると感じます。[^3_6][^3_1]

***

ここまでを踏まえると、「どこまで厳密に挙動保証したいか（数値誤差レベルまで再現したいか、それともある程度の差は許容か）」が、SDD の厚さを決めるキーになりそうです。挙動の再現度について、どのくらいシビアに考えていますか？
<span style="display:none">[^3_10][^3_11][^3_12][^3_13][^3_14][^3_15][^3_16][^3_17][^3_8][^3_9]</span>

<div align="center">⁂</div>

[^3_1]: https://wwwnucl.ph.tsukuba.ac.jp/~hinohara/compphys2-20/doc/fortran.pdf

[^3_2]: https://www.ibm.com/docs/ja/openxl-fortran-aix/17.1.1?topic=attributes-common

[^3_3]: https://www.ibm.com/docs/zh-tw/openxl-fortran-aix/17.1.1?topic=attributes-implicit

[^3_4]: https://fortran.dokyumento.jp/learn/quickstart/gotchas/

[^3_5]: https://deku.posstree.com/generative_ai/sdd-plugin-overview/

[^3_6]: https://www.nag-j.co.jp/fortran/fortran-python/02-refactoring.htm

[^3_7]: https://zenn.dev/ohno/articles/b104fe8f506439

[^3_8]: https://www.nag-j.co.jp/fortran/FI_4.html

[^3_9]: https://www.ss.cc.tohoku.ac.jp/sscc/wp-content/uploads/pdf/Fortran入門解説書2021.pdf

[^3_10]: https://omomuki-tech.com/archives/2417

[^3_11]: https://www.nag-j.co.jp/nagfor/np72_manual/compiler_11_2.html

[^3_12]: https://docs.oracle.com/cd/E19957-01/806-4841/data.html

[^3_13]: https://qiita.com/aisha/items/5ce5971a4c179ac83c6e

[^3_14]: https://qiita.com/implicit_none/items/9164c4d35d84e6e77f29

[^3_15]: https://qiita.com/implicit_none/items/6b5c3a65cddc6ecd8e52

[^3_16]: https://sekizawa.fizyka.pw.edu.pl/files/lectures/2023/20231212_Compt.Phys.2023_TokyoTech_Lecture3.pdf

[^3_17]: https://www.ss.cc.tohoku.ac.jp/sscc/wp-content/uploads/pdf/Fortran入門2022第３部-.pdf


---

# 数値誤差レベルまで再現したい

数値誤差レベルまで完全に再現したい前提だと、「コードの意味を変えないリファクタリング」と「将来の拡張に備えたモダナイズ」をかなり慎重に分けて設計したうえで、SDD 的な記録を厚めに入れる価値があります。[^4_1][^4_2][^4_3]

## この前提だとSDDは「使ったほうがいい」

- 数値誤差レベルまで再現したい場合、ちょっとした計算順序の違いでも結果が変わりうるため、「どこまでを“同じ結果”と見なすか」の仕様を明文化しておかないと、後から差異の原因を説明できなくなります。[^4_4][^4_5]
- COMMON の扱いや暗黙の型の解消も、データの保存タイミングや初期値の扱い次第で結果が変わるため、「現状仕様」と「理想仕様」と「今回の変更でどこまで近づけるか」を分けて書いておくと、安心して変更できます。[^4_2][^4_1]

この意味で、フルの Spec Kit までいかなくても「仕様メモを一貫したフォーマットで書く」という SDD 的な運用は、かなりおすすめできます。[^4_5][^4_6]

## 暗黙の型まわり：SDDで決めておくこと

- Fortran のベストプラクティスとしては、`implicit none` を使ってすべての変数を明示的に宣言することが強く推奨されています。[^4_7][^4_1][^4_4]
- ただし、「いきなり全部に implicit none + 型宣言追加」をすると、コンパイラが推論していた型や暗黙の整数昇格などが変わってしまう可能性があります。[^4_1][^4_2]

そこで SDD 的に、以下を仕様として書き起こしてから手を入れるのが安全です。

- 現状仕様
    - 暗黙の型ルール（`implicit integer (I-N)` などの有無）と、主な変数名の先頭文字と実際の使用型の対応表。[^4_7][^4_1]
- 目標仕様
    - 全ファイルに `implicit none` を挿入し、暗黙の型宣言は禁止。
    - 型は現行挙動を再現することを最優先に決定する（例: 暗黙 double precision を使っていた箇所は double precision で明示宣言する）。[^4_3][^4_4]
- 検証方針
    - 各ステップで「代表的な入力セットで数値差分を取る」ことを仕様として決め、差分許容範囲（例: 相対誤差 1e-12 未満など）を文書化。[^4_4][^4_5]

こうしておけば、「どの段階の変更でどのくらいの誤差までを許容したか」が後から追えるようになります。[^4_6][^4_5]

## COMMONブロックまわり：SDDで抑えるべきポイント

- COMMON は歴史的には広く使われましたが、現在は module 文＋明示的な引数渡しが推奨されるほど、保守性と安全性の面で問題があります。[^4_8][^4_2]
- 特に、COMMON による暗黙 SAVE や初期化の違いが数値結果に影響しうるので、ここをいじるときこそ仕様の明文化が重要です。[^4_2][^4_8]

SDD 的にやるなら、最低限これだけは書いておくと良いです。

- 現状仕様
    - 各 COMMON ブロックごとに、「どのサブルーチンで参照／更新しているか」「初期値はどこで与えられているか」「暗黙 SAVE に依存していそうか」を整理した一覧。[^4_8][^4_2]
- 目標仕様（段階的）
    - 第 1 段階では COMMON 自体は残しつつ、「どのサブルーチンが書き込みの責任を持つか」を明示し、それ以外からは読み取りのみとする。
    - 第 2 段階で、影響範囲が小さいユニットから module 変数や引数渡しに移行していく、などの段階を定義。[^4_3][^4_8]
- 検証方針
    - COMMON をいじる単位ごとに、「典型的な計算ケースで前後の出力を bit レベルまたは指定した許容誤差で比較する」と仕様に書く。[^4_4][^4_2]

この「段階」「責任の所在」「検証パターン」を仕様ファイル（簡単な Markdown でも可）で管理しておくと、数ヶ月後・別の人が見ても判断しやすくなります。[^4_5][^4_6]

## 実務的な落としどころ（おすすめ）

あなたのケースだと、次のような「軽量 SDD＋Fortran リファクタ手順」をおすすめします。[^4_9][^4_1][^4_2]

1. テスト基準の仕様化
    - 代表的な入力条件と期待される出力（もしくは現在の実装が出す出力）を固定し、「これをゴールデンテスト」として仕様に書く。
    - 誤差許容範囲（絶対・相対）を言語化しておく。[^4_5][^4_4]
2. 暗黙の型の解消（ステップごとに仕様メモ）
    - 「このファイル／モジュールを対象に IMPLICIT NONE を導入する」と scope を小さく区切る。
    - 各ステップごとに、「どの変数の型をこう決めた」と書いておき、テスト結果の差分を記録する。[^4_1][^4_4]
3. COMMON ブロックの棚卸しと段階的整理
    - COMMON ごとに責任範囲とライフサイクルを書いた「現状仕様」ドキュメントを作る。
    - 影響範囲が小さい COMMON から順に、「このユニットではこのインターフェースに変える」と新仕様を決めてからコード変更し、ゴールデンテストで検証。[^4_2][^4_8]
4. 仕様ファイルをコードと一緒にバージョン管理
    - Git を使っているなら、`docs/refactoring-specs/` のようなディレクトリに Markdown で置き、コミットメッセージと紐づける。
    - 「仕様を先に・実装を後に」「差分は必ずテストとセット」という SDD の原則だけ守る。[^4_6][^4_5]

***

ここまで踏まえると、次に決めたいのは「テストの現状」です。
現時点で、その Fortran コードに対して自動テスト（もしくは固定入力＋出力ファイル比較のような半自動テスト）はすでにありますか？
<span style="display:none">[^4_10][^4_11][^4_12][^4_13][^4_14][^4_15][^4_16]</span>

<div align="center">⁂</div>

[^4_1]: https://www.nag-j.co.jp/fortran/FI_18.html

[^4_2]: https://www.nag-j.co.jp/nagconsul/fortran/Modernization_of_Old_Fortran_Program.htm

[^4_3]: https://qiita.com/implicit_none/items/55c47407aa376277a531

[^4_4]: https://www.ss.cc.tohoku.ac.jp/sscc/wp-content/uploads/pdf/fortran95-newtext-2024.pdf

[^4_5]: https://apidog.com/jp/blog/spec-driven-development-sdd/

[^4_6]: https://zenn.dev/suwash/articles/sdd_20260325

[^4_7]: https://wwwnucl.ph.tsukuba.ac.jp/~hinohara/compphys2-20/doc/fortran.pdf

[^4_8]: https://271.jp/class/2015IntroductiontoFortran/slide/12th.pdf

[^4_9]: https://www.nag-j.co.jp/fortran/fortran-python/02-refactoring.htm

[^4_10]: https://www.r-ccs.riken.jp/fugaku/docs/manual/ja/lang/j2ul-2558-01z0.pdf

[^4_11]: https://docs.oracle.com/cd/E19059-01/stud.9/817-7875/817-7875.pdf

[^4_12]: https://zenn.dev/ohno/articles/b104fe8f506439

[^4_13]: https://qiita.com/implicit_none/items/9164c4d35d84e6e77f29

[^4_14]: https://qiita.com/earth06/items/f8d6e2d504b24af0cbb7

[^4_15]: https://docs.oracle.com/cd/E19957-01/806-4841/data.html

[^4_16]: https://www.nag-j.co.jp/fortran/index.html


---

# 自動テストがあるかというのはどういう意図の質問？デバッガーがあるかという質問？

意図としては「デバッガが使えるか？」ではなく、「コードを書き換えたあとに、機械的に“結果が変わっていないか”を確認できる仕組みがあるか？」を確認したかった、という意味です。[^5_1][^5_2][^5_3]

## 自動テストとデバッガの違い（ここでの意味）

- 自動テスト
    - 決めた入力に対してプログラムを実行し、期待される出力（または現行の出力）と一致するかを自動でチェックしてくれる仕組みのことを指しています。[^5_3][^5_4][^5_5]
    - リファクタリングでは「機能は変えずに内部構造だけ変える」必要があるので、前後で同じ結果を出しているかを毎回人手で確認するのは厳しく、できるだけ自動で比較できると安心、という文脈です。[^5_4][^5_3]
- デバッガ
    - ブレークポイントを置いてステップ実行したり、変数の中身をウォッチしたりして、バグの原因を探るための道具です。[^5_2][^5_6][^5_1]
    - これは「なぜおかしいのか」を調べる道具であって、「大規模リファクタリング前後で結果が完全に一致しているか？」を継続的にチェックする仕組みとは別物です。[^5_6][^5_1]

なので、さっきの質問は「テストコードがあるか？」という狭い意味ではなく、
「固定した入力セットに対して、前後の Fortran 実行結果を毎回同じように比較できるような仕組み（スクリプトやテストプログラム）があるか？」
を知りたくてお聞きしました。[^5_3][^5_4]

数値誤差レベルまで再現したい場合、この“自動で比較できる土台”の有無で、SDD の厚さやリファクタの攻め方（どこまで一度に変えていいか）がかなり変わってきます。

いまのところは「毎回、人手で結果を見て判断している」感じか、それとも「ある程度決まった入力・出力ファイルのセットはもう運用されている」感じか、どちらが近いですか？
<span style="display:none">[^5_10][^5_7][^5_8][^5_9]</span>

<div align="center">⁂</div>

[^5_1]: https://genz.jp/column/systemtest_60/

[^5_2]: https://www.ibm.com/jp-ja/topics/debugging

[^5_3]: https://qiita.com/Daichi44/items/31cf356cb34067fdda9b

[^5_4]: https://www.qt.io/ja-jp/software-insights/how-to-choose-between-manual-or-automated-testing-for-your-software

[^5_5]: https://web.dev/articles/ta-types?hl=ja

[^5_6]: https://jitera.com/ja/insights/44628

[^5_7]: https://www.skygroup.jp/software/quality/article/02/

[^5_8]: https://qiita.com/kotauchisunsun/items/60a91fad2e8e550cbc6f

[^5_9]: https://impact-mirai.co.jp/knowledge/398/

[^5_10]: https://agest.co.jp/column/2023-04-21/


---

# ある程度決まった入力・出力ファイルのセットはあります

ここで言っていた「自動テストがあるか」は、
「その決まった入力ファイル群を流したときの出力を、前後のバージョンで機械的に比較できるようにしているか？」という意味でした。デバッガの有無とは別の話です。[^6_1][^6_2][^6_3]

## なぜ自動テストを気にしていたか

- レガシー Fortran をリファクタリングするとき、数値誤差レベルまで挙動を再現したいなら、
    - 「リファクタ前のコードを決まった入力で走らせた出力」
    - 「リファクタ後のコードを同じ入力で走らせた出力」
を自動で比較できるほど、安全に大きな変更がしやすくなるからです。[^6_2][^6_3][^6_1]
- 手作業で「なんとなく結果を目で見て確認」しているだけだと、10,000 行規模で implicit/COMMON に手を入れるときに、微妙な差異を見落とすリスクが高い、という意図でした。[^6_4][^6_2]

テストという言葉を使いましたが、「テストフレームワークを導入しているか？」よりも、「固定した入力・出力ファイルのセットを基準として、自動で diff を取る仕組みがあるか？」を確認したかった、というのが本筋です。[^6_3][^6_5][^6_1]

その意味では、「ある程度決まった入力・出力ファイルのセットがある」という状況は理想に近くて、

- それを“ゴールデンパターン”として保存しておく
- リファクタごとにそのセットを一括実行し、出力ファイルを前後で比較するスクリプトを 1 本用意する

だけで、SDD 的に仕様を詰めやすくなります。

この比較は OS の `diff` コマンドレベルでもよいですし、Fortran か Python の小さなプログラムで「数値列として読み込んで誤差を評価する」ような形でも大丈夫です。
<span style="display:none">[^6_10][^6_11][^6_12][^6_13][^6_14][^6_15][^6_6][^6_7][^6_8][^6_9]</span>

<div align="center">⁂</div>

[^6_1]: https://www.skygroup.jp/software/quality/article/02/

[^6_2]: https://qiita.com/Daichi44/items/31cf356cb34067fdda9b

[^6_3]: https://www.qt.io/ja-jp/software-insights/how-to-choose-between-manual-or-automated-testing-for-your-software

[^6_4]: https://qiita.com/kotauchisunsun/items/60a91fad2e8e550cbc6f

[^6_5]: https://web.dev/articles/ta-types?hl=ja

[^6_6]: https://qiita.com/angel_p_57/items/03582181e9f7a69f8168

[^6_7]: https://zenn.dev/reputeless/books/standard-cpp-for-competitive-programming/viewer/io

[^6_8]: https://software.fujitsu.com/jp/manual/manualfiles/m120001/b1wd3051/01z200/b3051-00-01-02-02.html

[^6_9]: https://tommylab.ynu.ac.jp/lecture/Algorithm/06/06.pdf

[^6_10]: https://www.amc.rocketsoftware.co.jp/manuals/ED21/html/BKFHFHSORTU005.html

[^6_11]: https://www.isc.meiji.ac.jp/~be00085/2024ji1/fileio/index.html

[^6_12]: https://www.kushiro-ct.ac.jp/yanagawa/C-2017/26-0725/index.html

[^6_13]: https://www.coins.tsukuba.ac.jp/~syspro/2026/2026-06-10/index.html

[^6_14]: https://www.kushiro-ct.ac.jp/yanagawa/pl2b-2018/04.html

[^6_15]: http://sysplan.nams.kyushu-u.ac.jp/gen/edu/InfoProcess/2019/06.pdf


---

# VScodeで開発しているのでgitによるバージョン間の比較が可能です

その環境なら、「SDD をちゃんと効かせつつ、安全に大きめのリファクタリングを回せる条件」はかなり整っています。[^7_1][^7_2]

## いま揃っているもの

- VS Code ＋ Git
    - コードの差分（どこをどう書き換えたか）は、ブランチ間やコミット間でいつでも比較できます。[^7_3][^7_2][^7_1]
- ある程度固定された入力・出力ファイルのセット
    - リファクタ前後で「同じ入力に対して同じ出力が出ているか」を比較する“基準”が既にある状態です。[^7_4][^7_5]

この 2 つが揃っていると、

- Git で「どこを変えたか」を追跡しつつ、
- 入出力ファイルを使って「結果が変わっていないか」を機械的にチェックする、

という「コードの仕様＋振る舞いの仕様」の両方を押さえた運用がしやすくなります。[^7_2][^7_3][^7_1]

## ここからどうSDDをかぶせるか（おすすめ運用像）

- Git ブランチを「仕様単位」で切る
    - 例: `refactor/implicit-none-phase1`, `refactor/common-block-X-to-module` のように、「仕様メモ 1 枚に対応する変更」を 1 ブランチにまとめる。
- 各ブランチでやること
    - 変更前に「このブランチで何を保証するか（数値誤差の許容範囲、触る範囲）」を Markdown で軽く仕様化。
    - コードを変更。
    - 固定入力セットを流して出力ファイルを生成し、前バージョンと diff（バイナリなら数値比較用の小スクリプト）で検証。
    - OK なら仕様メモと一緒に main ブランチにマージ。

こうすると、「1 つの仕様変更／リファクタリング単位ごとに、どのコミットで何を保証したか」が Git の履歴から追えるようになり、SDD 的な透明性がかなり高まります。[^7_6][^7_7][^7_8]

## 次に決めると良さそうなこと

ここまで前提が揃っているので、次の一歩としては

- まず「implicit none 導入フェーズ」と「COMMON 整理フェーズ」のどちらから始めるかを決める

のが良さそうです。
暗黙の型と COMMON、どちらから手を付けるイメージを持っていますか？
<span style="display:none">[^7_10][^7_11][^7_12][^7_13][^7_14][^7_9]</span>

<div align="center">⁂</div>

[^7_1]: https://atsum.in/vscode/diff/

[^7_2]: https://ar-aca.tech/posts/vscode-diff-comparison/

[^7_3]: https://note.com/yukikkoaimanabi/n/n636931e36d61

[^7_4]: https://software.fujitsu.com/jp/manual/manualfiles/m120001/b1wd3051/01z200/b3051-00-01-02-02.html

[^7_5]: https://www.amc.rocketsoftware.co.jp/manuals/ED21/html/BKFHFHSORTU005.html

[^7_6]: https://atmarkit.itmedia.co.jp/ait/articles/2109/17/news032.html

[^7_7]: https://apidog.com/jp/blog/spec-driven-development-sdd/

[^7_8]: https://zenn.dev/suwash/articles/sdd_20260325

[^7_9]: https://www.choge-blog.com/programming/vscodesource-2/

[^7_10]: https://qiita.com/nabenabe0928/items/9f36ee4fe1af92c215f6

[^7_11]: https://zenn.dev/haretokidoki/articles/dae3536ea55f49

[^7_12]: https://github.com/vscode-doc-jp/Docs/blob/master/userguide/versioncontrol.md

[^7_13]: https://mimura-soft.jp/blog/vscode-git-operation-memo/

[^7_14]: https://base.terrasky.co.jp/articles/hiV4z


---

# 暗黙の型を先に片付けた方が良いですよね？

結論からいうと、「暗黙の型（implicit）問題を先に片付ける」方針は妥当ですし、多くのモダナイズ事例でもその順番が推奨されています。[^8_1][^8_2][^8_3]

## 暗黙の型を先にすべき理由

- 型が曖昧なまま COMMON をいじるのは危険
    - 暗黙の型宣言が残った状態で COMMON の再設計をすると、「この変数は本当は何型なのか」が曖昧なままインターフェースを決めることになり、数値誤差レベルでの再現が難しくなります。[^8_4][^8_1]
- モダナイズの基本ルールとして「まず implicit none」は定番
    - Fortran のモダナイズガイドラインでは、「常に implicit none を使う」「すべての変数を明示的に宣言する」ことが最初期のステップとして強く勧められています。[^8_2][^8_3][^8_1]
    - implicit none を入れて型を固めておけば、その後の COMMON → module/引数 置き換えのときに「型を変えてしまったせいで数値が変わった」という事故を避けやすくなります。[^8_2][^8_4]


## COMMONより前にimplicit noneを入れるときの注意

- 手順としては「1 サブルーチン（or 1 ファイル）ずつ」がおすすめ
    - 各スコープごとに `implicit none` を入れ、コンパイルエラーを見ながら型宣言を追加していくのが一般的なやり方です。[^8_1][^8_4]
- 数値誤差再現の観点では
    - 既存の暗黙ルール（例えば `implicit real*8 (a-h,o-z)` のような指定）がもしあれば、それを仕様としてメモしておき、同じ型になるように明示宣言します。[^8_4][^8_1]
    - 代表的な入力・出力セットで、ファイルごとに変更前後の結果を比較して「型の明示によって挙動が変わっていないか」を確認するのが安全です。


## その後にCOMMONを触るメリット

- 変数の型と意味が固まった状態で COMMON を見直せる
    - 各 COMMON ブロックの要素について、「型・役割・どこで更新されるか」が整理された状態になるので、module 化や引数渡しへの移行を設計しやすくなります。[^8_5][^8_6][^8_2]
- 型が固まっていれば、「インターフェースの変更＝挙動変更」の境界もはっきりする
    - どこまでが“仕様そのもの”で、どこからが“実装の都合”なのかを分けて考えやすくなり、SDD 的な仕様メモにも書き起こしやすくなります。[^8_7][^8_2]

***

今の状況と目標（数値誤差レベルの再現）を踏まえると、

1. implicit none 導入と型の明示化（テスト付きで小さく進める）
2. 型が固まったところから順に COMMON の棚卸しと整理

という二段構えで考えるのが、一番リスクが低いと思います。
もしよければ、次は「implicit none 導入を 1 ファイル目でどう進めるか」を具体的なチェックリスト形式でまとめましょうか。
<span style="display:none">[^8_10][^8_11][^8_12][^8_13][^8_14][^8_15][^8_16][^8_8][^8_9]</span>

<div align="center">⁂</div>

[^8_1]: https://wwwnucl.ph.tsukuba.ac.jp/~hinohara/compphys2-20/doc/fortran.pdf

[^8_2]: https://fortran-lang.discourse.group/t/our-initiative-to-publish-the-fortran-lang-top-10-recommendation-for-fortran-modernization-is-it-really-new-or-even-feasible/7774/11

[^8_3]: https://fortranwiki.org/fortran/show/implicit+none

[^8_4]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2023-0/implicit.html

[^8_5]: https://fortran-lang.discourse.group/t/legacy-code-modernization-global-common-equivalence-out-modules-namelists-in/7866

[^8_6]: https://fortran-lang.discourse.group/t/question-about-the-use-of-common-blocks/2162

[^8_7]: https://apidog.com/jp/blog/spec-driven-development-sdd/

[^8_8]: https://docs.oracle.com/cd/E19957-01/806-4841/data.html

[^8_9]: https://homepages.ecs.vuw.ac.nz/~harper/f95f77.pdf

[^8_10]: https://www.ugent.be/hpc/en/training/2018/modern_fortran_materials/modernfortran2018.pdf

[^8_11]: https://wwwnucl.ph.tsukuba.ac.jp/~hinohara/compphys2-18/doc/fortran.pdf

[^8_12]: https://www.nag-j.co.jp/fortran/index.html

[^8_13]: https://fortran.dokyumento.jp/learn/quickstart/gotchas/

[^8_14]: https://stackoverflow.com/questions/24337413/where-to-put-implicit-none-in-fortran

[^8_15]: https://qiita.com/cuz/items/e6d7129a571846ca58a6

[^8_16]: https://amanotk.github.io/fortran-resume-public/chap03.html


---

# お願いします

はい、では「1 ファイル目で implicit none を導入する」ための、具体的なチェックリストをステップ順にまとめます。

## 前提：ここでのゴール

- そのファイル（or サブルーチン群）に `implicit none` を導入し、すべての変数を明示的に宣言する。
- 導入前後で、用意済みの入力・出力ファイルセットに対する結果が数値誤差レベルで一致することを確認する。
- 変更内容を Git の 1 ブランチ（または 1 コミット）に閉じ込めて、後から差分と仕様が追えるようにする。


## ステップ1: 作業単位とテストセットを決める

1. 対象ファイルを 1 つ選ぶ
    - まずは最も依存が少なそうなファイルか、ロジックが比較的単純なファイルを選ぶと安心です。
2. このファイルに関係する代表的な入力・出力ファイルの組み合わせを 1〜2 セット決めておく
    - 「この入力で、このファイルが関わる処理が確実に通る」ものを選んでおきます。

このセットが「このリファクタのゴールデンテスト」になります。

## ステップ2: 現状の型の推定（軽い仕様メモ）

1. 現行コードから変数一覧を作る
    - 変数宣言文（`integer`, `real`, `double precision`, `logical`, `character` など）をざっと確認し、明示宣言されている変数をリストアップします。[^9_1][^9_2]
    - それ以外でコード中に登場する識別子を VS Code の検索などで拾い、「暗黙の変数候補」を洗い出します。
2. 暗黙の型ルールを確認
    - もしソース先頭などに `implicit real*8 (a-h,o-z)` のような記述があれば、そのルールをメモしておきます。[^9_3][^9_4]
    - 何もなければ、標準の「I〜N が integer、それ以外が real」ルールになっているはずです。[^9_4][^9_3]
3. 主要な変数について「名前 → 使われ方（添字の有無、演算の種類など） → 推定型」を簡単にメモ
    - ここは完璧でなくてよいですが、「この変数の型を変えると危なそう」という感覚を持っておくのが目的です。[^9_3][^9_4]

## ステップ3: ブランチを切る（Git＋SDDのひと工夫）

1. Git で新しいブランチを作成
    - 例: `refactor/implicit-none-fileA`
2. `docs/refactoring-specs/fileA-implicit-none.md` のようなファイルを作り、
    - 対象ファイル名
    - 現状の暗黙ルール
    - このブランチでの変更範囲（「型は現状を尊重」「ロジックは変えない」など）
    - 使用するテスト入力・出力セット
を 5〜10 行程度で書いておきます。

これが「そのリファクタの仕様書」になります。

## ステップ4: `implicit none` を導入する

1. 対象のスコープを確認
    - program / module / subroutine / function ごとに `implicit` の有効範囲が決まります。[^9_5][^9_4]
    - 原則として、各サブルーチン／関数の冒頭に `implicit none` を入れるのが安全です。[^9_6][^9_5]
2. 1 スコープずつ `implicit none` を追加
    - いきなりファイル全体に入れるのではなく、たとえば 1 つのサブルーチンにだけ `implicit none` を入れてコンパイルし、エラーを潰す、という粒度で進めるのが現実的です。

## ステップ5: コンパイルエラーを潰しながら型宣言を追加

1. コンパイルを実行し、`implicit none` によって怒られている識別子を確認
    - 「宣言されていない変数」や「型不一致」などのエラーが出るはずです。[^9_4][^9_3]
2. 推定型に基づいて型宣言を追加
    - さきほどの仕様メモを見ながら、既存の暗黙ルールと同じ型になるように `integer`, `real`, `double precision` などを明示します。[^9_7][^9_1]
3. 既存の明示宣言と矛盾しないか確認
    - 同名変数が別スコープで違う型になっていないか、COMMON に出てくる型と食い違っていないかも、コンパイラの警告・エラーを見ながら確認します。[^9_8][^9_9]

このステップは「コンパイルが通るまで」繰り返します。

## ステップ6: ゴールデンテストで出力を比較

1. 変更前のバージョンで、対象テスト入力セットを実行し、出力ファイルを保存（すでにあるならそのままで可）。
2. ブランチの変更後コードで同じ入力セットを実行し、新しい出力ファイルを取得。
3. OS の `diff` や小さなスクリプトで比較
    - 出力がテキスト数値なら、行ごとの差を見たり、Python などで「絶対／相対誤差」を評価するスクリプトを書いてもよいです。[^9_10][^9_11]
4. 差分が許容範囲内（理想は完全一致）かどうかを判断し、その結果を仕様メモに追記
    - 例: 「テスト case1, case2 で完全一致を確認」「誤差は最大 1e-15 で許容範囲」など。

## ステップ7: コミットとマージ

1. 変更した Fortran ファイルと仕様メモをコミット
    - コミットメッセージ例: `Add implicit none and explicit declarations to fileA`
2. Pull Request を作る場合は、PR の説明欄に
    - 仕様メモの要約
    - 実行したテストケースと結果
を書いておくと、将来の自分にも親切です。
3. 問題なければ main ブランチにマージ。

***

この一連の流れを 1 ファイルで回してみて、

- どのステップが重かったか
- どのチェックをもう少し自動化したいか

が見えてきたら、その経験をもとに「2 ファイル目以降のテンプレ」を少しずつ洗練させていくイメージです。

このステップの中で、どこを一番「面倒になりそうだな」と感じましたか？ そこに合わせて、VS Code やスクリプトでの自動化案も出せます。
<span style="display:none">[^9_12][^9_13][^9_14][^9_15][^9_16][^9_17][^9_18][^9_19][^9_20][^9_21]</span>

<div align="center">⁂</div>

[^9_1]: https://www.nag-j.co.jp/fortran/FI_4.html

[^9_2]: https://amanotk.github.io/fortran-resume-public/chap03.html

[^9_3]: https://omomuki-tech.com/archives/715

[^9_4]: https://wwwnucl.ph.tsukuba.ac.jp/~hinohara/compphys2-20/doc/fortran.pdf

[^9_5]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2023-0/implicit.html

[^9_6]: https://stackoverflow.com/questions/24337413/where-to-put-implicit-none-in-fortran

[^9_7]: https://qiita.com/implicit_none/items/ab0632357bab0f549cf2

[^9_8]: https://fortran.dokyumento.jp/learn/quickstart/gotchas/

[^9_9]: https://www.nag-j.co.jp/nagconsul/fortran/Modernization_of_Old_Fortran_Program.htm

[^9_10]: https://www.skygroup.jp/software/quality/article/02/

[^9_11]: https://www.qt.io/ja-jp/software-insights/how-to-choose-between-manual-or-automated-testing-for-your-software

[^9_12]: https://www.ss.cc.tohoku.ac.jp/sscc/wp-content/uploads/pdf/Fortran入門解説書2021.pdf

[^9_13]: https://gcc.gnu.org/legacy-ml/fortran/2014-10/msg00003.html

[^9_14]: https://itpass.scitec.kobe-u.ac.jp/hiki/hiki.cgi?[itbase2017]Fortran+実習+変数

[^9_15]: https://www.nag-j.co.jp/nagfor/np72_manual/compiler_11_2.html

[^9_16]: https://qiita.com/implicit_none/items/f582f2d4e10f2655e208

[^9_17]: https://note.com/hirasu1231/n/n2a4202654bce

[^9_18]: https://www.ile.osaka-u.ac.jp/research/cmp/download/fortran90-text-v5.pdf

[^9_19]: https://home.hirosaki-u.ac.jp/jupyter/fortran/

[^9_20]: https://www.nag-j.co.jp/fortran/FI_16.html

[^9_21]: https://qiita.com/implicit_none/items/9164c4d35d84e6e77f29


---

# これらステップをgithub copilotやspec-kitを用いて自動化できるのではないの？

はい、**かなり自動化できます**。ただし「全部を安全に自動化できる」ではなく、あなたのケースでは「Copilot/Spec Kit に下ごしらえ・文書化・差分整理をやらせて、最終判断は人がする」のが現実的です。[^10_1][^10_2][^10_3][^10_4]

## 何が自動化できるか

- GitHub Copilot
    - 既存 Fortran コードを読ませて、変数一覧、暗黙の型候補、COMMON の使用箇所、サブルーチン間の依存関係を整理させるのに向いています。[^10_5][^10_1]
    - Plan モードなら、「このファイルに `implicit none` を入れるときの作業計画」「どの順番で COMMON を減らすか」といった段取り作りをかなり任せられます。[^10_6][^10_1][^10_5]
- Spec Kit
    - `clarify → specify → plan → tasks → implement` の流れで、今回のようなリファクタリング作業を“仕様付きタスク”に分解できます。[^10_2][^10_3][^10_7]
    - たとえば「このサブルーチン群では、数値結果を変えずに implicit none を導入する」「この COMMON ブロックは読み取り専用化する」といった単位で spec を残せます。[^10_3][^10_2]


## 何は自動化しきれないか

- 数値誤差レベルの再現性の最終保証
    - AI は変更案や比較スクリプトは作れますが、「この差分は本当に許容してよいか」の最終判断は、元の数値計算の意味を知る人が見る必要があります。[^10_8][^10_9]
- 暗黙仕様の確定
    - Fortran レガシーでは、変数名・COMMON・初期化の癖から“たまたま動いている”箇所があり、AI は候補を出せても断定は危険です。[^10_10][^10_11][^10_12]

なので、自動化の狙いは「人間の思考と確認作業を減らすこと」であって、「無人で安全にリファクタリング完了」ではありません。[^10_4][^10_11]

## あなたのケースでの実用的な役割分担

| 作業 | Copilot | Spec Kit | 人 |
| :-- | :-- | :-- | :-- |
| 変数・COMMONの棚卸し | 得意。[^10_1][^10_5] | 文書化に向く。[^10_2][^10_3] | 確認。 |
| `implicit none` 導入手順の作成 | 得意。[^10_6][^10_5] | タスク化に向く。[^10_2][^10_3] | 優先順位決定。 |
| 型宣言の候補生成 | 得意だが誤判定ありうる。[^10_1][^10_5] | 仕様として残せる。[^10_2] | 最終確定。 |
| COMMON→引数/module 置換案 | 得意だが慎重さ必要。[^10_3][^10_7] | 段階設計に向く。[^10_2][^10_3] | 影響評価。 |
| テスト実行・差分比較スクリプト作成 | 得意。[^10_1][^10_5] | テスト観点の整理に向く。[^10_4] | 差分の意味判断。 |

## 具体的な自動化イメージ

- Copilot Plan モードで最初にやること
    - 「この Fortran ファイルに implicit none を安全に導入する作業計画を作って。COMMON の変更は禁止。既存の数値結果を維持すること。」のように依頼する。[^10_5][^10_6]
    - すると、対象スコープ、想定エラー、必要な型宣言追加、テスト観点まで含むプランを出しやすいです。[^10_6][^10_5]
- Spec Kit でやること
    - `/specify` で「現状仕様」と「今回変えないもの」を書く。[^10_2][^10_3]
    - `/plan` で「1 サブルーチンずつ implicit none 導入、テスト実行、差分比較」という手順を固定する。[^10_3][^10_2]
    - `/tasks` で「対象ファイルAの subroutine X/Y/Z」「入力セット1/2で比較」まで分解する。[^10_2][^10_3]

この組み合わせだと、Copilot が“頭脳”として計画し、Spec Kit が“型”として記録を残す、という役割分担になります。[^10_7][^10_3]

## あなた向けのおすすめ

- 最初の 1〜2 週間は **Copilot Plan モード中心** がよいです。
    - 理由は、いま欲しいのが「まず implicit none を安全に入れる順番」と「COMMON に触らない範囲の見極め」だからです。[^10_5][^10_6]
- 作業単位が見えてきたら、**Spec Kit を薄く併用** するのが良いです。
    - 各ファイルごとの spec/plan/tasks を残すことで、10,000 行規模でも「どこまで終わったか」「どのテストで保証したか」が Git と一緒に追えるようになります。[^10_7][^10_3][^10_2]

要するに、

- Copilot は「今やるべき一手を考えさせる」
- Spec Kit は「その一手の仕様と履歴を残す」
に向いています。[^10_1][^10_2][^10_5]

次に進めるなら、あなたの Fortran 向けにそのまま使える **Copilot への指示文** と **Spec Kit の spec テンプレート** を、日本語で実用的な形にして出せます。

<div align="center">⁂</div>

[^10_1]: https://zenn.dev/microsoft/articles/43e010c65faa9a

[^10_2]: https://developers.gnavi.co.jp/entry/advent-calendar-251222-1

[^10_3]: https://www.youtube.com/watch?v=ZRKINFSegXM

[^10_4]: https://deku.posstree.com/generative_ai/sdd-plugin-overview/

[^10_5]: https://qiita.com/axzxs2001/items/6257c6d540371a52dbd9

[^10_6]: https://blog.nextscape.net/archives/2025/11/03/222324

[^10_7]: https://zenn.dev/ricckyyy/articles/speckit-getting-started

[^10_8]: https://www.ss.cc.tohoku.ac.jp/sscc/wp-content/uploads/pdf/fortran95-newtext-2024.pdf

[^10_9]: https://apidog.com/jp/blog/spec-driven-development-sdd/

[^10_10]: https://www.nag-j.co.jp/fortran/FI_18.html

[^10_11]: https://www.nag-j.co.jp/nagconsul/fortran/Modernization_of_Old_Fortran_Program.htm

[^10_12]: https://271.jp/class/2015IntroductiontoFortran/slide/12th.pdf


---

# Spec Kitのspecifyやplan,tasksってgithub copilotのようなAIが自動で作ってくれるわけではないの？人が手動で書かないといけない？

結論として、**specify / plan / tasks の中身は「人がゼロから手書きする」必要はなく、基本は AI（Copilot/Claude など）が自動生成してくれます**。ただし、「AI に投げっぱなしで何もレビューしなくていい」という意味ではなく、「人間が意図と制約を入力して、AI が文書／計画／タスクを吐く → 人がチェックして採用・修正する」形です。[^11_1][^11_2][^11_3]

## Spec Kitの各コマンドとAIの役割

- `/speckit.specify`（仕様）
    - コマンドに「やりたいこと」を自然言語で渡すと、**仕様書（spec.md）を AI が生成**します。[^11_4][^11_2][^11_1]
    - 例: 「既存 Fortran コードに implicit none を安全に導入し、数値結果を変えないこと」などを渡すと、それを構造化した仕様にしてくれます。[^11_2][^11_4]
- `/speckit.plan`（技術的な計画）
    - spec.md を前提にして、**技術的な実装方針やステップを AI が plan.md として出します**。[^11_3][^11_1][^11_2]
    - どのファイル／モジュールにどう手を入れるか、どの順にやるか、といった「設計メモ」を自動で書いてくれるイメージです。[^11_5][^11_1]
- `/speckit.tasks`（タスク分解）
    - plan.md を読ませて、**人間が実行できるレベルのタスクリスト（tasks.md）を AI が生成**します。[^11_1][^11_2][^11_5]
    - 各タスクは GitHub Issue に落とし込める形で出力されることも多く、そのままトラッキングに使えます。[^11_5][^11_1]

公式や解説記事でも、「コマンド実行だけで、AI が仕様書作成から技術選定、実装計画、タスク生成、コード生成まで行う」という“自動化”が強調されています。[^11_3][^11_1][^11_5]

## じゃあ人間は何をするのか

- 1. **「意図」と「制約」を入力する**
    - specify の引数（やプロンプト）で、「何を達成したいか」「何は変えてはいけないか」をきちんと書く必要があります。[^11_6][^11_4][^11_3]
    - あなたのケースなら「Fortran レガシーコード」「implicit none 導入」「数値誤差レベルでの再現が必須」「COMMON はこのフェーズではいじらない」など。
- 2. **生成された spec/plan/tasks をレビューし、必要なら手で直す**
    - AI が spec.md / plan.md / tasks.md を“たたき台”として作るので、それを読んで、「ここは危ない」「ここは優先度を変えたい」といった修正を人が加えます。[^11_2][^11_1][^11_3]
    - 特に数値計算コードでは、「この最適化は許容できない」といった判断は AI にはできません。
- 3. **タスクを実行しながら、Spec Kit にフィードバックを返す**
    - 実際にリファクタを進める中で、「このタスクは順番を入れ替えた」「この制約を追加した」などをまた spec/plan に反映させ、AI に再度 tasks を再生成させる、というループになります。[^11_7][^11_1]

Microsoft の公式トレーニングでも、「Spec Kit と GitHub Copilot を使って、仕様・計画・タスクとコードを“生成”しつつ、エンタープライズ標準に合わせるのは人間の役割」という前提で説明されています。[^11_3]

## 実際のイメージ（あなたのFortranリファクタの場合）

1. VS Code から Copilot / Claude 経由で `/speckit.specify` 実行
    - 例:
        - 「既存の Fortran 77 ベースの 10,000 行コードについて、数値誤差レベルで結果を変えずに implicit none 導入と明示的な型宣言を行う仕様を書いて」
    - → AI が spec.md を生成（現状制約・目標・受け入れ条件など）。[^11_4][^11_2]
2. `/speckit.plan` 実行
    - spec.md をもとに、
        - 「ファイル単位で進める」「COMMON には触れない」「テストセットを使った比較を必須」などを含む plan.md が AI から出る。[^11_1][^11_5]
3. `/speckit.tasks` 実行
    - plan.md をタスク化して、
        - 「fileA に implicit none」「テスト case1/2 実行」「差分確認」…
        - のようなタスクリストを AI が作る。[^11_2][^11_5][^11_1]
4. あなたがやること
    - これらのファイルを読んで、「COMMON に触れるタスクを消す」「テストケースを追加する」といった修正をサッと入れる。
    - そのうえで、Git ブランチと組み合わせて実際の作業に着手。

***

まとめると、**Spec Kit の specify / plan / tasksは「AI が生成する前提」で設計されていて、人が一から書き起こすのではなく“AI に書かせ、それをレビューする”のが想定フロー**です。[^11_1][^11_2][^11_3]

あなたの Fortran リファクタだと、「最初の1ファイル分だけ、実際に /speckit.specify → /plan → /tasks を回してみて、どの程度まで任せられそうか」を試すのが良さそうです。
<span style="display:none">[^11_10][^11_11][^11_12][^11_13][^11_14][^11_15][^11_8][^11_9]</span>

<div align="center">⁂</div>

[^11_1]: https://kray-blog.docbase.io/posts/3917068

[^11_2]: https://note.com/zenkok/n/nd044a0078f62

[^11_3]: https://learn.microsoft.com/ja-jp/training/modules/spec-driven-development-github-spec-kit-enterprise-developers/

[^11_4]: https://azukiazusa.dev/blog/spec-driven-development-with-spec-kit

[^11_5]: https://tech-lab.sios.jp/archives/50783

[^11_6]: https://note.com/taku_sid/n/nbe5b8444f695

[^11_7]: https://www.youtube.com/watch?v=7tjmA_0pl2c

[^11_8]: https://zenn.dev/ricckyyy/articles/speckit-getting-started

[^11_9]: https://zenn.dev/openjny/articles/840aafe3802c54

[^11_10]: https://zenn.dev/nshmura/articles/1e4a690f08562c

[^11_11]: https://toranoana-lab.hatenablog.com/entry/2025/12/29/120000

[^11_12]: https://www.youtube.com/watch?v=ZRKINFSegXM

[^11_13]: https://luka.tw/github-spec-kit-feat-github-copilot-cli/

[^11_14]: https://www.youtube.com/watch?v=SaH6nWgJ62I

[^11_15]: https://developers.gnavi.co.jp/entry/advent-calendar-251222-1


---

# specifyの中に「implicit none 導入」と「COMMON→module/引数への移行」の両方を行うように書くのはまずいの？「implicit none 導入」だけを書いた方が良いの？

結論だけ言うと、**specify には「implicit none 導入」だけを書いてフェーズを分けた方が安全**です。特に今の「数値誤差レベルまで再現したい」条件だと、そのほうがリスクも spec もシンプルに保てます。[^12_1][^12_2][^12_3]

## なぜ1つのspecに詰め込まない方がいいか

- 暗黙の型と COMMON は「別種類の大きな変更」
    - implicit none 導入は「各スコープで変数の型を明示する」話で、コンパイラエラーを活用して潰しやすい系統の変更です。[^12_4][^12_3][^12_5]
    - COMMON→module/引数 への移行は「状態共有の仕組みそのもの」を変える話で、呼び出し関係や副作用の範囲に影響し、数値結果や初期化タイミングに効いてきます。[^12_6][^12_7][^12_8]
    - これを1つの spec に入れると、Spec Kit / Copilot の plan・tasks も混ざり、原因切り分けが難しくなります。
- 「どの変更で差分が出たか」を追いづらくなる
    - 数値差分が出たとき、「型宣言を変えたせいなのか」「COMMON のライフサイクルを変えたせいなのか」が spec 上もテスト上も曖昧になります。
    - SDD の利点は「どの spec / plan / tasks の結果としてこの変更が生じたか」をトレースできることなので、そこを潰さない方がよいです。[^12_9][^12_10][^12_11]
- Fortran のモダナイズ指針的にも順番を分ける方が自然
    - 多くのガイドラインは「まず implicit none を全ユニットに入れて型を明示」「そのあとに module 化や COMMON の整理」という順番を勧めています。[^12_12][^12_13][^12_14][^12_1]


## おすすめの分け方

1. 第1フェーズ用の specify
    - 目的: 「既存 Fortran コードの挙動を変えずに、全サブルーチンに implicit none を導入し、すべての変数を明示宣言する」
    - ここでは COMMON に触れない（「共有の仕組みは変更しない」と明記）。
2. 第2フェーズ用の specify
    - 目的: 「型が明示された状態のコードについて、特定の COMMON ブロックを module / 引数渡しに段階的に移行する」
    - ここで初めて module／interface／intent などの設計を含める。[^12_2][^12_3][^12_6]

こう分けると、それぞれの spec に対して plan / tasks も素直に分かれ、テストや Git ブランチもフェーズごとに整理しやすくなります。[^12_15][^12_16][^12_17]

## もしどうしても1つにまとめたい場合

- 1 つの specify に書くとしても、少なくとも「フェーズ1: implicit none 導入」「フェーズ2: COMMON 移行」と spec の中で明示的に段階を分けて書いておくと、AI が plan を出すときにフェーズ構造を保ちやすくなります。[^12_11][^12_18]
- ただ、最初に運用を試す段階では、やはり「implicit none 導入だけの spec」から始めて、感触を掴んでから COMMON フェーズ用の spec を追加する方がストレスは少ないと思います。

あなたの目標（数値誤差レベルの再現）を考えると、まずは「implicit none 導入だけを書いた specify」を1本作って回してみるのが良さそうですが、その形で一度やってみるイメージは持てそうでしょうか。
<span style="display:none">[^12_19][^12_20][^12_21][^12_22]</span>

<div align="center">⁂</div>

[^12_1]: https://krustf.hateblo.jp/entry/2016/03/14/015338

[^12_2]: https://www.mri-jma.go.jp/Publish/Technical/DATA/VOL_84/I.pdf

[^12_3]: https://codingstyleguide.readthedocs.io/en/latest/styleRule.html

[^12_4]: https://www.rs.kagu.tus.ac.jp/yama/f90/IMPLICIT_.html

[^12_5]: https://wwwnucl.ph.tsukuba.ac.jp/~hinohara/compphys2-20/doc/fortran.pdf

[^12_6]: https://amanotk.github.io/fortran-resume-public/chap09.html

[^12_7]: https://www.nag-j.co.jp/nagconsul/fortran/Modernization_of_Old_Fortran_Program.htm

[^12_8]: https://271.jp/class/2015IntroductiontoFortran/slide/12th.pdf

[^12_9]: https://apidog.com/jp/blog/spec-driven-development-sdd/

[^12_10]: https://zenn.dev/suwash/articles/sdd_20260325

[^12_11]: https://learn.microsoft.com/ja-jp/training/modules/spec-driven-development-github-spec-kit-enterprise-developers/

[^12_12]: http://ryokbys.web.nitech.ac.jp/pages/fortran

[^12_13]: https://www.nag-j.co.jp/fortran/FI_18.html

[^12_14]: https://fortran-lang.discourse.group/t/our-initiative-to-publish-the-fortran-lang-top-10-recommendation-for-fortran-modernization-is-it-really-new-or-even-feasible/7774/11

[^12_15]: https://developers.gnavi.co.jp/entry/advent-calendar-251222-1

[^12_16]: https://kray-blog.docbase.io/posts/3917068

[^12_17]: https://tech-lab.sios.jp/archives/50783

[^12_18]: https://note.com/zenkok/n/nd044a0078f62

[^12_19]: https://blog.csdn.net/Zion__/article/details/142219535

[^12_20]: https://www.nag-j.co.jp/nagfor/np72_manual/compiler_11_2.html

[^12_21]: https://www.nag-j.co.jp/nagfor/np62_manual/compiler_8_3.html

[^12_22]: http://earth.sci.ehime-u.ac.jp/~kameyama/classes/f90-book/sec8.html

