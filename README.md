# claude-code-autoupdate

macOS起動・スリープ復帰時に `brew upgrade claude-code` を自動実行する設定。

## 概要

| タイミング | 仕組み |
|---|---|
| ログイン時 | macOS LaunchAgent |
| スリープ復帰時 | sleepwatcher |

ログは `/tmp/upgrade-claude-code.log` に追記される。

---

## ファイル一覧

### 1. `com.user.upgrade-claude-code.plist`

**配置先:** `~/Library/LaunchAgents/com.user.upgrade-claude-code.plist`

ログイン時に `brew upgrade claude-code` を自動実行するLaunchAgent。

**登録コマンド:**
```bash
cp com.user.upgrade-claude-code.plist ~/Library/LaunchAgents/
launchctl load ~/Library/LaunchAgents/com.user.upgrade-claude-code.plist
```

**削除コマンド:**
```bash
launchctl unload ~/Library/LaunchAgents/com.user.upgrade-claude-code.plist
rm ~/Library/LaunchAgents/com.user.upgrade-claude-code.plist
```

---

### 2. `wakeup` (→ `~/.wakeup`)

**配置先:** `~/.wakeup`

スリープ復帰時に `brew upgrade claude-code` を実行するスクリプト。[sleepwatcher](https://formulae.brew.sh/formula/sleepwatcher) によって呼び出される。

**セットアップ手順:**
```bash
brew install sleepwatcher
cp wakeup ~/.wakeup
chmod +x ~/.wakeup
brew services start sleepwatcher
```

**停止・削除コマンド:**
```bash
brew services stop sleepwatcher
brew uninstall sleepwatcher
rm ~/.wakeup
```

---

## ログ確認

```bash
cat /tmp/upgrade-claude-code.log
```

---

## 動作環境

- macOS (Apple Silicon / arm64)
- Homebrew: `/opt/homebrew/bin/brew`
- claude-code インストール済み (`brew install claude-code`)
