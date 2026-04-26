# TradingView Signal Notifier MVP 設計書

## 1. 目的

TradingViewで検知した売買タイミング候補を、自動売買せずにSlackへ通知し、Googleスプレッドシートへ記録する。

このMVPは売買判断を自動化しない。通知は売買指示ではなく、人間がチャートを確認するための確認依頼として扱う。

```text
TradingView Alert
  -> Google Apps Script Web App
  -> Google Sheets logs
  -> Slack Incoming Webhook
  -> User manual review
```

## 2. スコープ

### やること

| 区分 | 内容 |
| --- | --- |
| シグナル検知 | TradingView Alert / Pine Script の条件で検知する |
| Webhook受信 | Google Apps Script Web AppでTradingViewのPOSTを受信する |
| 認証 | payload内のshared secretを検証する |
| ログ保存 | Google Sheetsの`logs`シートに1行追加する |
| 通知 | Slack Incoming Webhookに即時通知する |
| 売買判断 | ユーザーがチャートを確認して手動判断する |

### やらないこと

| 対象外 | 理由 |
| --- | --- |
| 自動売買 | 今回の要件外 |
| 証券口座API連携 | 売買を実行しないため不要 |
| Alpaca連携 | 今回の要件外 |
| LLMによる発注判断 | 売買判断は人間が行う |
| 独自サーバー構築 | Apps Script Web Appで代替する |
| VPS / EC2 / Cloud Run | MVPでは不要 |
| 高頻度トレード対応 | Sheets / Apps Script向きではない |

## 3. 全体構成とデータフロー

### 採用技術

| 項目 | 採用 |
| --- | --- |
| チャート監視 | TradingView |
| 条件判定 | TradingView Alert / Pine Script |
| Webhook受信 | Google Apps Script Web App |
| ログDB | Google Sheets |
| 通知 | Slack Incoming Webhook |
| 認証 | shared secret |
| サーバー | なし |
| 費用 | 基本無料。ただしTradingViewプラン依存 |

### 処理フロー

1. TradingView Alertが条件一致を検知する。
2. AlertのWebhook URLへJSON payloadをPOSTする。
3. Apps Script Web AppがPOST本文をJSONとして解析する。
4. payloadの`secret`をApps Script側の設定値と比較する。
5. secretが一致する場合のみ、Google Sheetsの`logs`へ1行追加する。
6. secretが一致する場合のみ、Slack Incoming Webhookへ通知する。
7. Apps ScriptはJSONレスポンスを返す。

## 4. ユースケース

### UC-01: 買い候補通知

ユーザーが設定した買い条件をTradingViewが検知し、Apps Script経由でGoogle Sheetsへログ保存し、Slackに`BUY_WATCH`通知を送る。ユーザーはTradingViewでチャートを確認して売買可否を判断する。

### UC-02: 売り候補通知

ユーザーが設定した売り条件をTradingViewが検知し、Apps Script経由でGoogle Sheetsへログ保存し、Slackに`SELL_WATCH`通知を送る。ユーザーは利確・撤退を検討する。

### UC-03: リスク警戒通知

急落・ボラティリティ上昇などの条件をTradingViewが検知し、Apps Script経由でGoogle Sheetsへログ保存し、Slackに`RISK_ALERT`通知を送る。ユーザーは新規エントリー見送りや保有確認を行う。

## 5. Webhook payload仕様

TradingView AlertのMessageにはJSON文字列を設定する。

### 入力例

```json
{
  "secret": "CHANGE_ME_TO_RANDOM_SECRET",
  "signal": "BUY_WATCH",
  "symbol": "NASDAQ:AAPL",
  "interval": "1D",
  "price": "192.30",
  "time": "2026-04-26T00:00:00Z",
  "message": "buy watch condition matched"
}
```

### フィールド

| フィールド | 必須 | 型 | 例 |
| --- | --- | --- | --- |
| `secret` | 必須 | string | `CHANGE_ME_TO_RANDOM_SECRET` |
| `signal` | 必須 | string | `BUY_WATCH` |
| `symbol` | 必須 | string | `NASDAQ:AAPL` |
| `interval` | 任意 | string | `1D` |
| `price` | 任意 | string | `192.30` |
| `time` | 任意 | string | `2026-04-26T00:00:00Z` |
| `message` | 任意 | string | `EMA cross` |

### signal種別

| signal | 意味 | Slack表示 |
| --- | --- | --- |
| `BUY_WATCH` | 買い候補 | `🟢` |
| `SELL_WATCH` | 売り候補 | `🔴` |
| `RISK_ALERT` | リスク警戒 | `⚠️` |

MVPでは上記3種類を扱う。未定義の`signal`を受け取った場合の扱いは実装時に固定し、最低限Slack表示は絵文字なしまたは`ℹ️`で通知できるようにする。

## 6. Apps Script設計

この設計書ではApps Scriptファイル自体は作成しない。実装時は以下の定数と関数責務を持つ。

### 設定値

```javascript
const SECRET = "CHANGE_ME_TO_RANDOM_SECRET";
const SLACK_WEBHOOK_URL = "https://hooks.slack.com/services/xxx/yyy/zzz";
const SHEET_NAME = "logs";
```

実運用では`SECRET`と`SLACK_WEBHOOK_URL`の実値を外部公開しない。TradingView Alert本文にもSlack Webhook URLや証券口座情報を含めない。

### 関数責務

| 関数 | 責務 |
| --- | --- |
| `doPost(e)` | Webhook POSTを受け取り、JSON解析、secret検証、ログ保存、Slack通知、JSONレスポンス返却を行う |
| `parsePayload(e)` | `e.postData.contents`をJSONとして解析する |
| `validateSecret(payload)` | `payload.secret`と`SECRET`の一致を検証する |
| `appendLog(payload, rawJson)` | `logs`シートに1行追加する |
| `postToSlack(payload)` | signalに応じたSlack文面を送信する |
| `jsonResponse(body)` | Apps ScriptのJSONレスポンスを生成する |

## 7. secret検証仕様

payloadの`secret`がApps Script側に設定した`SECRET`と一致する場合のみ処理する。

| 条件 | 処理 |
| --- | --- |
| secret一致 | ログ保存・Slack通知を実行する |
| secret不一致 | ログ保存・Slack通知を行わず、エラー応答を返す |
| secretなし | ログ保存・Slack通知を行わず、エラー応答を返す |

secretは推測困難なランダム文字列にする。例として、英数字と記号を含む32文字以上の値を使う。

## 8. Google Sheetsログ仕様

Google Sheetsには`logs`シートを作成し、1行目にヘッダーを設定する。

```text
received_at | signal | symbol | interval | price | tv_time | message | raw_json
```

### 保存カラム

| 列 | カラム名 | 内容 |
| --- | --- | --- |
| A | `received_at` | Apps Scriptが受信した時刻 |
| B | `signal` | シグナル種別 |
| C | `symbol` | 銘柄 |
| D | `interval` | 時間足 |
| E | `price` | アラート時価格 |
| F | `tv_time` | TradingView側の時刻 |
| G | `message` | 補足メッセージ |
| H | `raw_json` | 受信payload全文 |

`logs`シートが存在しない場合、MVPでは自動作成せずエラーとして扱う。

## 9. Slack通知仕様

正常なpayloadを受信した場合、Slack Incoming Webhookへ通知する。

### 通知例

```text
🟢 BUY_WATCH
Symbol: NASDAQ:AAPL
Interval: 1D
Price: 192.30
TradingView Time: 2026-04-26T00:00:00Z
Message: buy watch condition matched
```

Slackは即時通知専用とし、長期保存・集計用途には使わない。長期ログはGoogle Sheetsに保存する。

## 10. JSONレスポンス仕様

Apps Scriptは処理結果をJSONで返す。

### 成功

```json
{
  "ok": true
}
```

### 失敗

```json
{
  "ok": false,
  "error": "invalid secret"
}
```

### エラー仕様

| ケース | レスポンス | ログ保存 | Slack通知 |
| --- | --- | --- | --- |
| 正常 | `{ "ok": true }` | する | する |
| secret不一致 | `{ "ok": false, "error": "invalid secret" }` | しない | しない |
| secretなし | `{ "ok": false, "error": "invalid secret" }` | しない | しない |
| JSON不正 | `{ "ok": false, "error": "invalid json" }` | しない | しない |
| `logs`シートなし | `{ "ok": false, "error": "sheet not found: logs" }` | しない | しない |
| Slack通知失敗 | `{ "ok": false, "error": "slack notification failed" }` | する | 失敗 |

Slack通知失敗時は、Sheetsへのログ保存が成功していれば記録は残る。MVPでは失敗をレスポンスに含める例外扱いとする。

## 11. Google Sheets設定手順

1. Google Sheetsで新規スプレッドシートを作成する。
2. シート名を`logs`に変更する。
3. 1行目に以下のヘッダーを設定する。

```text
received_at | signal | symbol | interval | price | tv_time | message | raw_json
```

4. Apps Scriptはこのスプレッドシートに紐づくコンテナバインドスクリプトとして作成する。

## 12. Apps Script Web Appデプロイ手順

1. Google Sheetsから`Extensions -> Apps Script`を開く。
2. Apps ScriptにWebhook受信処理を実装する。
3. `SECRET`、`SLACK_WEBHOOK_URL`、`SHEET_NAME`を設定する。
4. `Deploy -> New deployment`を選択する。
5. Typeに`Web app`を選択する。
6. `Execute as`を`Me`に設定する。
7. `Who has access`を`Anyone`に設定する。
8. Deployを実行する。
9. 発行されたWeb App URLをTradingView AlertのWebhook URLに設定する。

## 13. TradingView Alert設定手順

| 項目 | 設定 |
| --- | --- |
| Condition | 任意のインジケーター条件 |
| Frequency | `Once Per Bar Close` |
| Webhook URL | Apps Script Web App URL |
| Message | JSON payload |
| 2FA | 有効化 |

TradingViewのWebhook利用可否はプランに依存する可能性がある。Webhook URLにはApps Script Web App URLのみを設定し、Slack Webhook URLは設定しない。

### Alert Message例

```json
{
  "secret": "CHANGE_ME_TO_RANDOM_SECRET",
  "signal": "BUY_WATCH",
  "symbol": "{{ticker}}",
  "interval": "{{interval}}",
  "price": "{{close}}",
  "time": "{{time}}",
  "message": "buy watch condition matched"
}
```

## 14. テスト用payload例

### BUY

```json
{
  "secret": "CHANGE_ME_TO_RANDOM_SECRET",
  "signal": "BUY_WATCH",
  "symbol": "NASDAQ:AAPL",
  "interval": "1D",
  "price": "192.30",
  "time": "2026-04-26T00:00:00Z",
  "message": "buy watch condition matched"
}
```

### SELL

```json
{
  "secret": "CHANGE_ME_TO_RANDOM_SECRET",
  "signal": "SELL_WATCH",
  "symbol": "NASDAQ:MSFT",
  "interval": "4H",
  "price": "425.10",
  "time": "2026-04-26T04:00:00Z",
  "message": "sell watch condition matched"
}
```

### RISK

```json
{
  "secret": "CHANGE_ME_TO_RANDOM_SECRET",
  "signal": "RISK_ALERT",
  "symbol": "NASDAQ:NVDA",
  "interval": "1H",
  "price": "880.00",
  "time": "2026-04-26T05:00:00Z",
  "message": "volatility spike detected"
}
```

### invalid secret

```json
{
  "secret": "WRONG_SECRET",
  "signal": "BUY_WATCH",
  "symbol": "NASDAQ:AAPL",
  "interval": "1D",
  "price": "192.30",
  "time": "2026-04-26T00:00:00Z",
  "message": "this should be rejected"
}
```

### 不正JSON

```json
{
  "secret": "CHANGE_ME_TO_RANDOM_SECRET",
  "signal": "BUY_WATCH",
  "symbol": "NASDAQ:AAPL"
```

## 15. 手動検証手順

1. Apps ScriptのWeb App URLに対してテストPOSTを送る。
2. valid secretのpayloadで`{ "ok": true }`が返ることを確認する。
3. Google Sheetsの`logs`に1行追加されることを確認する。
4. Slackにsignal別の通知が届くことを確認する。
5. invalid secretのpayloadで`{ "ok": false, "error": "invalid secret" }`が返ることを確認する。
6. invalid secretでは`logs`に行が追加されず、Slack通知も届かないことを確認する。
7. 不正JSONでエラーレスポンスが返り、ログ保存・Slack通知されないことを確認する。
8. TradingView Alertを実際に発火させ、同じ結果になることを確認する。

## 16. 運用ルール

### 通知の扱い

Slack通知は売買指示ではなく確認依頼として扱う。

```text
Slack通知を見る
  -> TradingViewでチャート確認
  -> 相場環境・決算・指数を確認
  -> 売買するかどうかを手動判断
```

### 推奨時間足

| 時間足 | 推奨度 |
| --- | --- |
| 日足 | 高 |
| 4時間足 | 高 |
| 1時間足 | 中 |
| 5分足以下 | MVPでは非推奨 |

## 17. MVP受け入れ条件

以下を満たせばMVP完了とする。

1. TradingView Alertが発火する。
2. Apps Script Web AppがPOSTを受信する。
3. `secret`一致時のみ処理される。
4. Google Sheetsの`logs`に1行追加される。
5. Slackに通知が届く。
6. `secret`不一致時はログ保存・Slack通知されない。
7. 売買は一切実行されない。

## 18. 非機能要件

| 項目 | 方針 |
| --- | --- |
| サーバーレス | VPS、EC2、Cloud Run等の独自サーバーは使わない |
| 低コスト | MVPは原則無料枠で運用する |
| 応答時間 | Sheetsへのappend、Slack POST、JSONレスポンスだけに留める |
| セキュリティ | Web App公開範囲は`Anyone`、認証はpayload内のsecret |
| ログ保持 | Slackは通知用途、長期ログはGoogle Sheets |

重い分析処理、成績集計、外部API連携はWebhook受信処理に含めない。

## 19. 将来拡張

MVP後に検討する候補。

| 優先度 | 機能 | 内容 |
| --- | --- | --- |
| 高 | 重複通知抑制 | 同一銘柄・同一signalを一定時間抑制する |
| 高 | 通知フォーマット改善 | signal別に文面を変更する |
| 高 | 月別シート分割 | `logs_2026_04`などに分割する |
| 中 | シグナル成績集計 | 1日後/3日後/7日後の価格変化を見る |
| 中 | Google Sheetsダッシュボード | signal別件数、銘柄別件数を可視化する |
| 中 | 複数Slackチャンネル | signal別/銘柄別に通知先を分ける |
| 低 | LLM要約 | 1日のシグナルを要約する |
| 低 | DB移行 | PostgreSQL / BigQueryへ移行する |
| 対象外 | 自動売買 | 今回は実装しない |

## 20. 過去履歴CSV分析との関係

このMVPはリアルタイム通知とログ保存を目的とする。過去トレード履歴CSVの分析は別作業として扱う。

過去履歴CSVがある場合、以下を分析できる。

- 全体成績
- 銘柄別成績
- 月別成績
- 勝率
- 平均利益 / 平均損失
- 実績リスクリワード
- 1:2達成率
- 1:3達成率
- `-3%`損切りが浅すぎるか
- `+6%`利確と`+9%`利確の比較

Pine Scriptの全シグナル有効性は、TradingViewでstrategy化してバックテストする必要がある。最終的には、過去トレード履歴CSVとstrategyバックテスト結果を比較するのが望ましい。
