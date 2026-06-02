# Shared Prerequisites

このファイルは、エージェント定義で共通利用する前提知識の保守用インデックスです。
実行時の自動 include/import は前提にせず、`*.instructions.md` で適用します。

## 共通項目
- 作業開始手順: `instructions/common-prereq-startup.instructions.md`
- 基本用語（章・話）: `instructions/common-terminology.instructions.md`
- 本文・設定ディレクトリの構造参照方針: `instructions/common-directory-structure.instructions.md`
- 書き込み書式: `instructions/common-content-tag-format.instructions.md`
- 文体クラスタ基準: `instructions/common-style-baseline.instructions.md`
- 結果返却規約: `instructions/common-result-delivery.instructions.md`
- 新規ファイル作成ポリシー: `instructions/common-file-creation-policy.instructions.md`

## 運用メモ
- retry/approval/実行管理はnovel-editor専用責務として `novel-editor.agent.md` の「実行制御ポリシー」に集約する。
- 計画・企画の立案はnovel-planner専用責務として `novel-planner.agent.md` に集約する。
- 文体クラスタ定義は `instructions/common-style-baseline.instructions.md` に集約し、各 agent には責務差のみを残す。
- 固有責務（novel-screen-writer/novel-proofreader/novel-writer）は各 agent 側に保持する。