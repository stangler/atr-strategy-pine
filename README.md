# ATR Reversal Strategy — Pine Script v6

株デイトレ・スキャルピング向け **ATRフィルター + 逆張りストラテジー**。ATR%でボラ判定、RSI/Stoch/MACDで逆張りエントリ。TP/SLはATR倍率。

---

## 変更履歴
- 2026/04 初期コミット — indicator版からstrategy版へ変換  
- feat: バックテスト期間指定追加・v6互換修正（ta.stoch 引数順修正、三項演算子→if/else、timestamp安定化、テーブル行数+1）

---

## 主な特徴
- **ATR%によるエントリーフィルター**（見送り時は新規エントリ不可）  
- **逆張りエントリー**：RSI・Stochastic・MACD の AND 条件  
  - ロング：RSI ≤ 20 AND Stoch %K ≤ 20 AND MACDヒスト > 0  
  - ショート：RSI ≥ 80 AND Stoch %K ≥ 80 AND MACDヒスト < 0  
- **TP/SL**：ATR 倍率で自動計算（SL=ATR×1.5、TP=ATR×3.0）  
- **方向性判断**：RSI+Stoch 表示（参考値・エントリ未使用）  
- **チャート右上に情報テーブル**（9行）

---

## ストラテジー設定（デフォルト）
- **初期資金**：500,000円  
- **通貨**：JPY  
- **手数料**：0%  
- **ポジション**：ロング・ショート両方  
- **qty**：`strategy.fixed`（`default_qty_value=1`）

---

## バックテスト期間指定（追加）
- **入力**: `バックテスト期間` グループ → `開始日時(bt_start)` / `終了日時(bt_end)`  
- **挙動**: `in_bt_range = time >= bt_start and time <= bt_end` を満たすバーのみ新規エントリ許可（既存ポジションの決済は通常通り）  
- **注意**: `time` はバー開始時刻基準。チャートのタイムゾーン・バー長で境界ずれ発生する可能性あり。TradingView Strategy Tester の UI 範囲指定と併用可能（UI側指定の方が確実）。

---

## エントリー条件（新規）
- **ロング**：RSI ≤ `rsi_os_level` AND Stoch %K ≤ `stoch_os_level` AND MACDヒスト > 0 AND ATR% < `thresh_ng` AND `in_bt_range`  
- **ショート**：RSI ≥ `rsi_ob_level` AND Stoch %K ≥ `stoch_ob_level` AND MACDヒスト < 0 AND ATR% < `thresh_ng` AND `in_bt_range`  
- **ポジション保有中**：新規エントリ不可（`strategy.position_size == 0` 条件あり）

---

## エグジット条件
- `strategy.exit`（limit/stop）でTP/SL到達決済  
- **SL** = ATR × `sl_mult`（デフォルト 1.5）  
- **TP** = ATR × `tp_mult`（デフォルト 3.0）  
- **注意**：`strategy.exit` の limit/stop はバー確定後翌バー始値で約定するケースあり → バックテストと実トレード乖離あり得る

---

## ATRフィルター（時間足別閾値）
- 判定：`ATR% < thresh_ok` → ✅ エントリー（青）  
- 判定：`thresh_ok ≤ ATR% < thresh_ng` → ⚠️ ロット半減（黄）  
- 判定：`ATR% ≥ thresh_ng` → ❌ 見送り（赤）

**時間足別デフォルト閾値**  
- 1分：`thresh_ok=0.8` / `thresh_ng=1.5`  
- 3分：`thresh_ok=1.2` / `thresh_ng=2.0`  
- その他：`thresh_ok=1.5` / `thresh_ng=2.5`

---

## 方向性判断（参考表示のみ）
- **🟢 ロング優勢**：RSI > 50 かつ Stoch %K > %D  
- **🔴 ショート優勢**：RSI < 50 かつ Stoch %K < %D  
- **⚪ ニュートラル**：上記以外

---

## 入力パラメーター（主要）
- ATR期間 `atr_period`（デフォルト 14）  
- SL倍率 `sl_mult`（デフォルト 1.5）  
- TP倍率 `tp_mult`（デフォルト 3.0）  
- RSI期間 `rsi_length`（14）  
- Stoch %K期間 `stoch_k_length`（14）  
- Stoch %D期間 `stoch_d_length`（3）  
- RSI OB/OS レベル `rsi_ob_level`/`rsi_os_level`（80/20）  
- Stoch OB/OS レベル `stoch_ob_level`/`stoch_os_level`（80/20）  
- MACD 短期/長期/シグナル `macd_fast`/`macd_slow`/`macd_signal`（5/10/3）

---

## テーブル（右上・9行）
- row0: ヘッダー  
- row1: ATR判定（✅/⚠️/❌）  
- row2: 現在値（entry_price）  
- row3: ▲ロング TP / SL  
- row4: ▼ショート TP / SL  
- row5: 方向性判定（参考）  
- row6: 逆張りシグナル（総合）  
- row7: RSI / Stoch / MACD 個別点灯状態  
- row8: BT 範囲表示（bt_start → bt_end）

---

## Pine v6 実装注意
- **タプル返す関数内で三項演算子禁止** → `if/else` 使用（CE10163回避済）  
- **`ta.stoch` 引数順**：`ta.stoch(high, low, close, k)`  
- **`timestamp()`**：`timestamp(year, month, day, hour, min)` 形式推奨（環境差回避）  
- **`table` 行数変更注意**：表示バグの原因になり得るため最小限に留める

---

## TODO（優先順）
- qty_mode: 固定→資金比率（`strategy.percent_of_equity`）実装  
- 出来高フィルタ追加（`enable_volume`）  
- EMAトレンドフィルタ追加（`enable_ema`）  
- 時間フィルタ（ランチ除外等）  
- 閾値の実データ最適化・バックテスト観察

---

## インストール・利用手順
1. TradingView Pine Editor を開く  
2. `atr_strategy.pine` のコードを貼付け  
3. 「チャートに追加」→ ストラテジーテスターで結果確認  
4. `バックテスト期間` を設定して範囲限定バックテスト実行（必要に応じパラメータ調整）

---

## 注意事項
- スクリプト内のバックテスト範囲指定は利便性向上目的。Strategy Tester の UI 範囲指定と併用推奨。  
- 実トレードでは約定タイミング・スリッページ・手数料を考慮すること。  
- 閾値は暫定値。実データで最適化推奨。

