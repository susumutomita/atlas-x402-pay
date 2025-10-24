Atlas Agent × x402 決済体験 要件定義（SRS）

1. 概要
	•	目的：ChatGPT Atlas の Agent mode 上で、ユーザーの操作最小（実質ゼロタッチ）で x402（HTTP 402 Payment Required） による支払い → コンテンツ取得を自動完了させる。
	•	前提：
	•	決済レールは Web3（推奨：Base + USDC）。
	•	完全自動化のため AA（ERC-4337）＋セッションキー＋ペイマスター または MPC/カストディアルを採用。
	•	Webページ側は x402 で金額・資産・宛先等を提示。Agent が読み取り、自動送信→再取得。

⸻

1. ゴール / 成功基準（KPI）
	•	ユーザー操作：**最大1クリック（“Agentに任せる”許諾）**以内で支払い完了。
	•	成功率：> 98%（支払い→検証→コンテンツ取得の成功率）。
	•	決済時間（支払い発行〜コンテンツ取得）：P50 < 5s, P95 < 12s（L2前提）。
	•	誤課金ゼロ：ポリシー逸脱Txを100%ブロック（額上限・宛先・メソッド）。
	•	可観測性：全トランザクションの監査ログ100%捕捉（リクエストID・TxHash・ブロック・x402 challenge）。

⸻

2. スコープ

2.1 In
	•	Atlas Agent 用 支払いツール実装（x402クライアント + Web3送金）
	•	ポリシーエンジン（金額上限/日次上限/宛先allowlist/チェーン制限/TTL）
	•	ウォレット層：AA（セッションキー/ペイマスター）または MPC
	•	x402サーバ（有料API/ページ）：402応答 + レシート検証 + 再配信
	•	監査/通知：Txログ、Slack/メール通知、可用性メトリクス
	•	フォールバック：法定通貨（Agentic Commerce等）へ誘導可（将来拡張）

2.2 Out
	•	個人向け自前ノンカストディUI（MetaMask自動操作など）は対象外
	•	KYC/会計仕訳などバックオフィス連携は別プロジェクト

⸻

3. 利用者・ユースケース
	•	エンドユーザー：Atlas上で有料コンテンツ/APIにアクセスする人
	•	マーチャント：x402対応の有料API/ページ提供者
	•	運用者：キー/セッション管理、しきい値変更、監査

主なユーザーストーリー
	1.	ユーザーが有料ページを開く → Agentが支払い要件を検知 → 許諾1クリック → 自動決済 → 即コンテンツ表示
	2.	しきい値超過（額/回数/宛先NG） → Agentが自動ブロック → ユーザーに理由通知
	3.	決済成功したのに配信失敗 → 自動リトライ→失敗時は返金/照会プロセス提示

⸻

4. 機能要件（FR）

FR-1 x402クライアント
	•	402応答（amount/asset/chain/receiver/expiry/challenge等）をパース
	•	challenge署名・Txハッシュ・レシートを持ってAuthorizationヘッダ（規格準拠）で再リクエスト
	•	リプレイ防止（nonce/expiry検証）

FR-2 ポリシーエンジン
	•	Per-Tx上限、日次合算上限、宛先allowlist、メソッドselector allowlist、チェーン制限、時間帯/TTL
	•	逸脱時は送金不可で即エラー返却・通知

FR-3 ウォレット送金（人手なし）
	•	AA：セッションキー権限（宛先/メソッド/額/TTLスコープ）＋ ペイマスターでガススponsoring
or MPC/カストディ：ポリシーチェック合格時のみ署名
	•	レシート待ち（ブロック確定/最小Confirm数）→結果返却

FR-4 検証＆配信（サーバ）
	•	Tx検証（チェーン・トークン・宛先・金額・challenge紐付け）
	•	正常時のみコンテンツ/APIレスポンスを返却
	•	二重消費防止（challenge/nonce使い切り）

FR-5 監査・可観測性
	•	リクエストID、402 payload、TxHash、Block、署名ハッシュ、revert理由、経過時間
	•	ダッシュボード（成功率/レイテンシ/ブロック理由の分布）

FR-6 エラー処理・リトライ
	•	ネットワーク/一時失敗は指数バックオフでリトライ（上限回数あり）
	•	二重送金防止（同challengeで多重送金しない）

⸻

5. 非機能要件（NFR）
	•	可用性：99.9% 月間
	•	セキュリティ：セッションキー保護、キーリボークTTR < 60s、監査改ざん耐性
	•	パフォーマンス：先述KPI達成
	•	互換性：EVM（Base推奨）、USDC/EIP-3009系優先
	•	可監査性：すべての決済フローを追跡可能

⸻

6. アーキテクチャ

flowchart LR
  A[Atlas UI / Web] -- open paid resource --> B[x402 Server]
  B -- 402 --> A
  A -- "Agent chooses x402 tool" --> C[Agent Payment Tool]
  C -- "Policy Check" --> D[Policy Engine]
  D -- allow --> E[Wallet Orchestrator (AA/MPC)]
  E -- "Tx submit" --> F[(Chain)]
  F -- "receipt" --> E --> C
  C -- "Authorization + receipt" --> B
  B -- 200 OK (content) --> A
  C -- "audit + notify" --> G[(Log/Alert)]

6.1 コンポーネント
	•	Agent Payment Tool：Atlas Agentが呼ぶクライアントSDK（x402 + Web3）
	•	Policy Engine：サーバ側で閾値・宛先・チェーン判定
	•	Wallet Orchestrator：AA or MPCの実装差し替えポイント
	•	x402 Server：402提示・検証・配信
	•	Observer：ログ・メトリクス・通知

⸻

7. シーケンス（正常系）

sequenceDiagram
  participant U as User(Atlas)
  participant P as Page(x402 Server)
  participant A as Agent Tool
  participant PE as Policy Engine
  participant W as Wallet(AA/MPC)
  participant C as Chain

  U->>P: GET /paid-resource
  P-->>U: 402 {amount,asset,receiver,chain,expiry,challenge}
  U->>A: "Agentに任せる"（トリガー）
  A->>PE: validate(amount,receiver,chain,...)
  PE-->>A: allow
  A->>W: build+send Tx (session key / MPC)
  W->>C: submit userOp/tx
  C-->>W: receipt(txHash, block)
  A->>P: GET /paid-resource (Authorization: x402 receipt)
  P-->>U: 200 content
  A->>A: audit+notify


⸻

8. 主要API & データモデル（例）

8.1 x402 サーバ（例：Express）

GET /content/:id
- If unpaid -> 402
  {
    "amount":"1.00",
    "asset":"USDC",
    "chain":"base",
    "receiver":"0xMerchant",
    "challenge":"r-uuid",
    "expiry":"2025-10-31T00:00:00Z"
  }
- If paid -> 200 (content)

Authorization ヘッダ（例）

Authorization: X402 chain=base, asset=USDC, amount=1.00,
  receiver=0xMerchant, txhash=0x..., challenge=r-uuid, sig=0x...

8.2 Policy Engine（擬似）

type Policy = {
  maxUsdPerTx: number
  maxUsdPerDay: number
  chains: number[]
  allowedTargets: `0x${string}`[]
  allowedSelectors: `0x${string}`[]
  ttlSec: number
};


⸻

9. セキュリティ設計
	•	初回同意：ポリシー（上限/宛先/チェーン/TTL）の明示、セッションキー発行
	•	即時リボーク：キー無効化API／1クリック停止（Atlasサイドバー）
	•	二重ガード：バックエンドのポリシー + スマートアカウント側モジュール検証
	•	監査：不可逆ログ（WORM/S3 + digest）、失敗時のrevert理由保全
	•	レート制御：IP/ユーザー/宛先単位のレートリミット

⸻

10. 例外・エラー処理
	•	402取得失敗：再試行→ダウンページ表示
	•	ポリシー逸脱：処理停止、ユーザーへ理由可視化
	•	送金失敗：N回再試行（推奨3）→チャネル通知 → リカバリ手順案内
	•	配信失敗：Tx成功なのに200返らず → 1) 再リクエスト 2) サポート起票/返金規約提示

⸻

11. マイルストーン / 受け入れ基準

M1 PoC（2週間）
	•	x402サーバ試作（固定価格）
	•	Agent Toolが402→支払い→再取得の一連を通す
	•	監査ログ基盤（最低限）

受け入れ：USDC/BaseでP50 < 8sで200コンテンツ取得

M2 α（+2〜3週間）
	•	ポリシー実装・UI同意・即時リボーク
	•	監査充実、通知、失敗系ハンドリング

受け入れ：逸脱Txが100%ブロック、リトライ戦略有効

M3 β（+2週間）
	•	ペイマスター連携（ガスレス）
	•	ダッシュボード・運用Runbook

受け入れ：P50 < 5s / P95 < 12s、稼働率>99.9%

⸻

12. リスク / 対応
	•	チェーン混雑：手数料上振れ → 動的ルート/遅延許容、フォールバック法定決済
	•	規格変化（x402/Agent仕様）：抽象化レイヤ設計で吸収、契約/依存先のSLA確認
	•	鍵漏えい：HSM/KMS、最小権限、短TTLのセッションキー、即時リボーク

⸻

13. 運用
	•	アラート：成功率、レイテンシ、ブロック理由急増、チェーン異常
	•	ローテーション：セッションキー/ペイマスター鍵の定期更新
	•	監査：月次レポート（Tx集計・逸脱検知・返金率）

⸻

付録 A：実装スケルトン（擬似）

Agent Tool（TypeScript 概念）

async function payWithX402(fetcher: typeof fetch, url: string) {
  const r = await fetcher(url);
  if (r.status !== 402) return r;

  const quote = await r.json(); // {amount, asset, chain, receiver, challenge, expiry}
  await enforcePolicy(quote);

  const receipt = await wallet.send(quote); // AA/MPC: returns {txhash, block}
  const auth = buildX402AuthHeader(quote, receipt);

  return fetcher(url, { headers: { Authorization: auth } });
}

Policy（概念）

function enforcePolicy(q: Quote) {
  assert(q.amount <= cfg.maxUsdPerTx);
  assert(cfg.allowedTargets.includes(q.receiver));
  assert(cfg.chains.includes(chainIdFrom(q.chain)));
  // 日次集計はDBでチェック
}
