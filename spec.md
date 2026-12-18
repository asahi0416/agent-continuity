# API仕様（MVP）

ベースURLはデプロイ先に依存する。以下はエンドポイントの契約。

## 決定台帳

### POST /ledger
決定エントリを追記する。

```json
{ "decision": "...", "reason": "...", "rejected": [{"option": "...", "reason": "..."}], "scope": "...", "supersedes": "..." }
```

応答: `{ "ok": true, "id": "..." }`

### GET /ledger?status=active
台帳エントリを取得する。`status` 省略時は active のみ。

応答: `{ "entries": [ ... ] }`

## 人格スナップショット

### POST /snapshot
スナップショットを保存する（新しいものが最新になる）。

```json
{ "tone": "...", "address": "...", "promises": ["..."], "relationships": "...", "pending": ["..."] }
```

### GET /snapshot
最新のスナップショットを取得する。

## 復帰

### GET /recover
復帰に必要な材料を一括で返す: activeな台帳エントリ、最新スナップショット、未決事項。

応答: `{ "ledger": [...], "snapshot": {...}, "pending": [...] }`

エージェントはこれを読み、現在の要約と突き合わせてズレを修正する。

## ドリフト検出

### POST /drift/baseline
圧縮前の回答を記録する。

```json
{ "questions": [{"q": "...", "a": "..."}] }
```

### POST /drift/check
圧縮後の回答を照合する。

```json
{ "answers": [{"q": "...", "a": "..."}] }
```

応答: `{ "match_rate": 0.0, "mismatches": [{"q": "...", "before": "...", "after": "..."}] }`

一致率が閾値（既定0.8）を下回る場合は別人化として扱う。
