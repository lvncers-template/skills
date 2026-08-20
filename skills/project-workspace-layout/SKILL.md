---
name: project-workspace-layout
description: bare リポジトリ + git worktree で複数ブランチを並行作業するときのディレクトリレイアウトと作業起点を定義する。通常の単一リポジトリ（git clone してそのまま作業）では使わない。worktree の作成・確認、ワークスペースルート配下の構成確認、複数ブランチ並行作業のセットアップ時に使用する。
---

# Project Workspace Layout

## 適用範囲

**bare + worktree で複数ブランチを並行作業するときだけ** このレイアウトに従う。
通常の単一リポジトリ（`git clone` してそのディレクトリで作業）では **適用しない**。

## 適用トリガー

- worktree を新規作成・一覧確認・削除しようとしている
- 「ワークスペースルートに何を置くべきか」を確認したい
- bare リポジトリ運用のディレクトリ構成が崩れていないか検証したい

## ディレクトリレイアウト（worktree 運用時のみ）

すべて **ワークスペースルート** 直下に並ぶ。ネストしない。

```txt
<workspace-root>/
├── .claude/              # ハーネス（CLAUDE.md / commands / agents）
├── <project>.git/        # bare リポジトリ（例: modern-react.git）
├── main/                 # worktree（ブランチ main）
├── feature-A/            # worktree（ブランチ feature/A → ディレクトリ名は feature-A）
└── ...
```

| パス                               | 役割                                                          |
| ----------------------------------- | -------------------------------------------------------------- |
| `<workspace-root>/.claude/`        | AI ハーネスの正本。スラッシュコマンドは **ここから** 実行する |
| `<workspace-root>/<project>.git/`  | `git --git-dir` の対象。bare                                  |
| `<workspace-root>/<worktree-dir>/` | チェックアウト作業ツリー。アプリコードはここ                  |

worktree ディレクトリ名はブランチ名の `/` を `-` に置換（`feature/foo` → `feature-foo`）。

## 作業の起点（worktree 運用時のみ）

- Claude Code は **`<workspace-root>`** を開く（worktree 単体を開かない）
- シェル操作はルートから `target_path` を指定して worktree に届ける

```sh
cd "<workspace-root>/feature-A" && npm test
```
