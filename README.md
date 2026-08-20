# skills

[lvncer](https://github.com/lvncer) が作成した、`lvncers-template/ai-configs`（Claude Code ハーネス）向けの Skills 本体を管理するリポジトリ。

## Skills 一覧

🔒 = 手動実行限定（`disable-model-invocation: true`）。会話中に自動起動されず、スラッシュコマンドなどで明示的に呼び出す必要がある。マークがないものは未指定（自動起動可）。

```text
skills/
├── git/
│   ├── branch/SKILL.md 🔒
│   ├── commit/SKILL.md 🔒
│   ├── git-sync/SKILL.md 🔒
│   └── submodule-remove/SKILL.md 🔒
├── github/
│   ├── issue-create/SKILL.md 🔒
│   ├── pr-create/SKILL.md 🔒
│   ├── pr-review/SKILL.md
│   └── pr-review-commit-driven/SKILL.md
├── slides/
│   ├── slide-draft/SKILL.md
│   └── slide-slidev/SKILL.md
├── testing/
│   ├── test-run/SKILL.md
│   └── test-write/SKILL.md
└── worktree/
    ├── setup-init-bare/SKILL.md (+ scripts/) 🔒
    ├── worktree-create-already-onremote/SKILL.md 🔒
    ├── worktree-create-new-branch/SKILL.md 🔒
    ├── worktree-list/SKILL.md
    └── worktree-remove/SKILL.md
```
