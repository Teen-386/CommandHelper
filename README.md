# ⚡ cohel: Command Helper

Minecraft Bedrock Edition（マイクラ統合版）のコマンド制作・配布マップ・PvP/RPG開発を劇的に拡張する **Script API ベースの高機能コマンド補助アドオン（`cohel_helper.mcpack`）＆ ブラウザ完結型ジェネレーター** です。

選択・入力した設定や外部 `player.json` データが外部サーバーに送信されることは一切なく、すべてのアドオン生成処理が自分のスマホ・PCのブラウザ内だけで完結します。

🌐 **Webポータル＆ジェネレーターを開く（GitHub Pages）**
* **トップメニュー**：[https://github.io](https://teen-386.github.io/CommandHelper/)
* **アドオンDL・カスタム設定直リンク**：[https://teen-386.github.io/CommandHelper/#install](https://teen-386.github.io/CommandHelper/#install)
* **scriptevent 全コマンド一覧直リンク**：[https://teen-386.github.io/CommandHelper/#scriptevents](https://teen-386.github.io/CommandHelper/#scriptevents)

---

## ✨ 主な機能（Features）

* **51種の自動更新スコア ＆ 行動・イベント検知タグ（`cohel:*`）**
  * スニーク・ジャンプ・歩行方向・空中滞空（`air_hold`）・落下中（`falling_hold`）・炎上中（`fire_hold`）・HPピンチ（`low_hp_hold`）・右/左クリック・しゃがみ右クリック（`sneak_rclick_trig`）・チャット送信・ブロック破壊/設置・キル/デス・視線先座標（`ray_x/y/z`）・リアル時刻（JST）・連続ログイン日数などを自動計測。
* **空島バトル・魔法FPS向け立体機動 ＆ 戦闘コマンド**
  * **移動・跳躍**：ゼロ値対応 `dash` / `move_dash` / `knockback`、視線基準前後左右上下 `dash_dir`、相対ベクトル `dash_vec`、指定座標へ放物線リープ `leap`、空中静止 `hover`、落下ダメージ無効化 `no_fall`。
  * **魔法ダイレクトダメージ（`cohel:damage`）**：地形を壊さず視線レーザー（`ray`）・球形範囲（`area`）・直方体fill範囲（`box`）・対象指定（`target`）に直接ダメージ（自分除外・同チーム除外・着火 `fire:<秒>` 対応）。
  * **炎上・着火者追跡（`cohel:fire`）**：対象・範囲の炎上＆消火、着火者タグ（`cohel:fire_by:<名前>`）自動付与、継続炎上ダメージで倒した際のキル帰属（`cohel:kill_trig` / スコアコピー）に対応。
  * **チーム機能（`cohel:team`）**：チーム分け・タグ自動同期・味方同士のダメージ無効化（フレンドリーファイア制御）。
* **全エンティティ版 `@r`（`cohel:random_tag` / `cohel:random_exec`）**
  * バニラ全セレクター引数（`type`, `r`, `rm`, `dx/dy/dz`, `tag`, `family`, `name`, `scores={...}`, `c` 等）に対応し、指定人数（省略時は1人）をランダム抽選してタグ付与（前回タグ自動削除 `true`/`false` 切替可）またはコマンド実行が可能。
* **自由UIフォーム ＆ カスタムアイテム・モブ召喚・空間3D描画**
  * **フォームUI（`cohel:form`）**：ボタン選択（ActionForm）・入力/スライダー/スイッチ（ModalForm）・確認（Confirm）をコマンド1行で表示。ボタンごとのタグ条件（`ifTag` / `notTag` / `lockTag` による非表示・ロック切替）に対応。
  * **カスタムアイテム（`cohel:item_set`）** / **モブ召喚（`cohel:summon`）** / **空間3D描画（`cohel:draw`）** / **パーティクル（`cohel:particle`）** / **擬似プレイヤーBot（`cohel:bot`・`respawn`対応）**。
* **複数 `player.json` 自動合成 ＆ カスタム `max_hp` 設定**
  * マイクラ公式ベースの有無を選択でき、他アドオンの `player.json`（4D着せ替えアドオン等）を複数読み込んで1つの `player.json` に自動統合可能。

---

## 🧱 コマンドブロック単体（`execute as` なし）対応・非対応一覧

コマンドブロックから直接 `/scriptevent cohel:...` を実行した際の挙動の違いです。

| 区分 | 対象コマンド | 動作・注意点 |
| :--- | :--- | :--- |
| **⭕ コマブロ単体で動く**<br>（`execute as` 不要） | `cmd` / `damage` (`area`, `box`) / `fire` (`area`)<br>`explode` / `summon` / `draw` / `particle`<br>`random_tag` / `random_exec` / `say`<br>`team` (`ff`, `clear`, `list`) / `setting` (値指定)<br>`copy_score` (ルール指定) / `bot` (`remove all` 等) | コマブロ自身の座標（中心 `+0.5`、`~` 相対座標や `r=...` 距離判定もコマブロ基準）またはワールド全体に対してそのまま実行されます。 |
| **🔺 対象指定が必要**<br>（`execute as @p run ...`） | `form` / `help` / `setting` (UI) / `copy_score` (UI)<br>`msg` / `sound` / `chat_tag` / `chat_cancel*`<br>`item_set` / `item_name` / `item_lore` / `item_durability`<br>`max_hp` / `hp` / `speed` / `resist` / `attack` / `no_fall`<br>`dash*` / `leap` / `hover` / `knockback` / `pull` / `push`<br>`cd` / `tag_clear` / `lock` / `login` / `name`<br>`team join` / `leave` / `bot spawn` | 「誰の画面を開くか」「誰の持ち物・体力・移動・チームを変えるか」という対象エンティティが必須のため、`execute as @p run ...` 等を付けて実行してください。 |

---

## 🎮 導入方法（How to Install）

1. [DL・カスタム設定ページ](https://github.io) から `cohel_helper.mcpack` をダウンロードします。
2. ダウンロードした `.mcpack` ファイルを開き、Minecraft 統合版へインポートします。
3. ワールド編集画面 ＞ **「実験（Experiments）」** から **「ベータAPI（Beta APIs）」** を ON にします。
4. **「ビヘイビアーパック」** から **cohel: Command Helper** を有効化してワールドを開始します。
5. ゲーム内で `/scriptevent cohel:help` を実行すると、いつでもゲーム内説明書を開けます。

---

## ⚠️ 注意事項・利用規約（Terms & Notes）

* **ベータAPI必須**：Script API（`@minecraft/server` / `@minecraft/server-ui` / `@minecraft/server-gametest` / `@minecraft/debug-utilities`）を使用しているため、ワールド設定で「ベータAPI」の有効化が必須です。
* **他アドオンとの競合回避**：他の `player.json` を含むアドオンと併用する場合は、Webポータルの「外部 `player.json` を追加」から合成したパックをビヘイビアパックの最上位に配置するか、「同梱しない（スクリプトのみ）」モードをご利用ください。
* **自作発言・無断転載の禁止**：本Webツールおよび生成されるアドオンのソースコードを、改変の有無を問わず「自分が作ったもの」として公開・配布する行為（自作発言）や無断転載は禁止です。
* **ワールド・動画での利用**：ご自身のワールド・配布マップ・動画配信等への組み込み・利用は自由です。
* **非公式ツール・免責事項**：本ツールは個人制作の非公式ファンメイドツールであり、Mojang Studios および Microsoft とは一切関係ありません。使用に伴う不具合等については責任を負いかねますので、大切なワールドでは事前にバックアップをお取りください。

---

## 🤖 開発について（Development）

* 本ツールの設計・コード・ドキュメント作成には **Google の生成AI** を活用しています。
