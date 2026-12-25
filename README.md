# BniTHM

**Arcade-Style Music Result Skin (1920x1080)** for **bmz-player** & **beatoraja / LR2oraja**

[English](#english) | [日本語](#日本語)

---

## English

### Overview

**BniTHM** is a 1920x1080 music result skin for `bmz-player` and `beatoraja` (including `LR2oraja`), styled after a popular arcade rhythm game.

- **4 UI Themes** (`LMN (Default)` / `ORG` / `AMZ` / `SUN`), each with dedicated `CLEAR` and `FAILED` layouts
- **5 Languages** (`English` [Default] / `Japanese` / `Simplified Chinese` / `Traditional Chinese` / `Korean`) — Skin Config menu is unified in English
- **Real-Time Gauge-Synced Clear Banner**: switching gauge types (`Key 6`) updates the center clear banner automatically
- **Multi-Display Dan Badges**: display up to 4 independent Dan badges (`Normal` / `Insane` / `Satellite` / `Stella`), automatically right-aligned in the top-right of the `PLAYER` header
- **Enlarged Gauge Graph Toggle**: press `E1` (`START`) or keyboard `2` to toggle an enlarged gauge graph overlay with a theme-matched frame
- **Tier-Based Score Rate Coloring (`Score Rate Color`)**: colorizes `SCORE RATE` digits by score tier across all themes, with matte silver fixed on `FAILED`
- **IR Ranking Detail Panel**: TOP 10 view, automatic self-row highlight, and scrolling support

### Controls on Result Screen

| Input | Action |
| :--- | :--- |
| `Key 6` | Switch Gauge Type (center clear banner updates automatically) |
| `Key 5` (Hold) | Retry with Different Arrangement |
| `Key 7` (Hold) | Retry with Same Arrangement |
| `E2` (`SELECT`) | Toggle IR Ranking Window (also clickable via button) |
| `E1` (`START`) / Keyboard `2` | Toggle Enlarged Gauge Graph ON / OFF |

### Skin Config Options

| Option | Values |
| :--- | :--- |
| **Language** | `English` (Default) / `Japanese (日本語)` / `Simplified Chinese (简体中文)` / `Traditional Chinese (繁體中文)` / `Korean (한국어)` |
| **UI Theme** | `LMN (Default)` / `ORG` / `AMZ` / `SUN` |
| **Score Rate Color** | `ON (RATING COLOR)` / `OFF (Theme Default)` |
| **Fadeout Duration** | `OFF (0ms)` – `1500ms` (Default: `500ms`) |
| **Rank Diff Mode** | `NEXT RANK` / `NEAREST RANK` |
| **UI Background Transparency** | `0% (Opaque)` – `100% (Transparent)` (10% steps) |
| **Clear / Failed Animation** | `ON` / `OFF` |
| **Dan Badge (Normal)** | `OFF` / `初段` – `十段` |
| **Dan Badge (Insane)** | `OFF` / `★1` – `★10` / `★★` / `(^^)` |
| **Dan Badge (Satellite)** | `OFF` / `sl0` – `sl12` |
| **Dan Badge (Stella)** | `OFF` / `st0` – `st12` |

> **Dan Badges**: Multiple Dan Badges (1 to 4) can be enabled simultaneously and are automatically right-aligned in the top-right of the `PLAYER` header.

#### Score Rate Color Tiers (`ON (RATING COLOR)`)

| Score Tier | Color |
| :--- | :--- |
| `C` or below (`F` / `E` / `D` / `C`) | Bronze |
| `B` | Silver |
| `A` | Gold |
| `AA` | Platinum |
| `AAA` (up to 1 pt before `MAX-` in `NEAREST RANK`) | Rainbow |
| `AAA` (`MAX-` or higher in `NEAREST RANK`) | Rainbow (Extreme) |
| `FAILED` | Matte Silver (fixed) |

### Custom Background Folders

> **Note**: **Only the base `CLEAR` background has separate folders per UI Theme.** Switching `UI Theme` automatically loads its corresponding `CLEAR` background folder. Rank-specific `CLEAR` backgrounds (`AAA` / `AA` / `A`), `FAILED` background, and `Player Header BG` are shared across all themes.

#### Per-Theme Folders (`CLEAR` BG Only)

| Folder | Target Theme | Bundled Default |
| :--- | :--- | :--- |
| `bg/clear/` | `CLEAR BG (LMN)` | `lmndefault_clear.png` |
| `bg/clear_classic/` | `CLEAR BG (ORG)` | `theme_org_clear.png` |
| `bg/clear_amazon/` | `CLEAR BG (AMZ)` | `theme_amz_clear.png` |
| `bg/clear_sun/` | `CLEAR BG (SUN)` | `theme_sun_clear.png` |

#### Shared Folders (All Themes)

| Folder | Usage | Notes |
| :--- | :--- | :--- |
| `bg/clear_aaa/` | `CLEAR BG (AAA)` | Falls back to active theme `CLEAR` BG if empty |
| `bg/clear_aa/` | `CLEAR BG (AA)` | Falls back to active theme `CLEAR` BG if empty |
| `bg/clear_a/` | `CLEAR BG (A)` | Falls back to active theme `CLEAR` BG if empty |
| `bg/fail/` | `FAILED BG` | Default `FAILED` backgrounds bundled |
| `bg/player/` | `Player Header BG` | Recommended aspect ratio: approx. `3:1` (`412x135 px` or larger high-res `3:1` images are OK). Selecting `default` (`default.png`) automatically applies the dedicated header for the active theme |

### Terms of Use

- **No Commercial Use**: Commercial use of this skin is strictly prohibited.
- **Disclaimer**: The author assumes no responsibility or liability for any disadvantages, damages, or losses resulting from the use of this skin or from any modifications made by users.
- **Support & Updates**: While the author may update or fix this skin at their discretion, individual support is not provided.

### Credits

- **Bundled Font (`neon_black.ttf`)**: Noto Sans CJK JP Black (© 2014–2021 Adobe, licensed under the [SIL Open Font License 1.1](https://openfontlicense.org/))

---

## 日本語

`bmz-player` / `beatoraja`（`LR2oraja` 含む）両対応の、S社の某大人気音楽ゲーム風リザルトスキン **「BniTHM」**（1920x1080）です。

### 主な機能・特徴

- **4 種類の UI テーマ**（`LMN (Default)` / `ORG` / `AMZ` / `SUN`）を収録し、それぞれ `CLEAR` / `FAILED` に応じた専用レイアウトを完備
- **5 言語対応**（`English` [デフォルト] / `日本語` / `简体中文` / `繁體中文` / `한국어`）
  - スキン設定画面の項目名は英語ベースで統一されています。
- `EX SCORE` / `MYBEST` / `MISS COUNT`（過去・現在色分け＋更新ハイライト）/ `COMBO BREAK` / `MAX COMBO` / `TARGET` / ゲージ推移グラフ / 判定内訳 / `FAST・SLOW` / ランダム・ミラーレーン配置 / `TOTAL・JUDGE RANK` / `DJ LEVEL` / `SCORE RATE` / `MYBEST` 乖離表示 / IR ランキングを 1 画面に整理
- **ゲージ種別切替連動クリアバナー**：リザルト画面上で `6鍵` によりゲージ種別を切り替えると、中央のクリアバナー表示もリアルタイムに切り替わります。
- **IR ランキング詳細パネル**：TOP 10 表示・自分行の常時ハイライト・スクロール対応。
- **段位バナー複数表示（`PLAYER` 枠右上）**：通常段位・発狂段位・Satellite (`sl`)・Stella (`st`) の 4 系統を独立して設定でき、ON にしたバナー（最大 4 つ）が `PLAYER` 枠の右上に自動で右詰め整列表示されます。
- **ゲージ推移グラフ拡大トグル**：コントローラーの `E1`（`START`）ボタン、またはキーボードの `2` キー（テンキー `2` 含む）を押すたびに、ゲージ推移グラフの拡大表示を ON / OFF 切り替えられます。拡大時は `MAX COMBO`〜`FAST/SLOW` バー枠にかけてテーマ専用フレーム付きで大きく描画されます。
- **SCORE RATE 段階色分け（`Score Rate Color`）**：`ON (RATING COLOR)` 時は全テーマ共通でスコア段階に応じたレート色で表示され、`OFF (Theme Default)` 時は各テーマ標準のデザインで表示されます。

### リザルト画面での操作ガイド

| 操作 | 内容 |
| :--- | :--- |
| `6 鍵` | ゲージ種別切替（中央クリアバナーも連動） |
| `5 鍵`（長押し） | 別配置リトライ |
| `7 鍵`（長押し） | 同配置リトライ |
| `E2`（`SELECT`） | IR ウインドウを開閉（ボタンのマウスクリックでも開閉可能） |
| `E1`（`START`） / キーボード `2` | ゲージ推移グラフの拡大表示を ON / OFF トグル |

### スキン設定オプション一覧

設定画面は英語表記です。

| 項目名 | 選択肢 |
| :--- | :--- |
| **Language** | `English` (デフォルト) / `Japanese (日本語)` / `Simplified Chinese (简体中文)` / `Traditional Chinese (繁體中文)` / `Korean (한국어)` |
| **UI Theme** | `LMN (Default)` / `ORG` / `AMZ` / `SUN` |
| **Score Rate Color** | `ON (RATING COLOR)` / `OFF (Theme Default)` |
| **Fadeout Duration** | `OFF (0ms)` 〜 `1500ms`（デフォルト: `500ms`） |
| **Rank Diff Mode** | `NEXT RANK` / `NEAREST RANK` |
| **UI Background Transparency** | `0% (Opaque)` 〜 `100% (Transparent)`（10% 刻み） |
| **Clear / Failed Animation** | `ON` / `OFF`（リザルト突入時の `TRACK CLEAR` / `FAILED` 演出） |
| **Dan Badge (Normal)** | `OFF` / `初段` 〜 `十段`（複数表示対応） |
| **Dan Badge (Insane)** | `OFF` / `★1` 〜 `★10` / `★★` / `(^^)` |
| **Dan Badge (Satellite)** | `OFF` / `sl0` 〜 `sl12` |
| **Dan Badge (Stella)** | `OFF` / `st0` 〜 `st12` |

#### SCORE RATE 段階色分け（`ON (RATING COLOR)` 時）

| スコア段階 | 表示色 |
| :--- | :--- |
| C 以下（`F` / `E` / `D` / `C`） | 銅 |
| B 以上 | 銀 |
| A 以上 | 金 |
| AA 以上 | プラチナ |
| AAA（`NEAREST RANK` で `MAX-` が出る 1 点前まで） | 虹 |
| AAA（`NEAREST RANK` で `MAX-` 表記以上） | 虹（極） |
| `FAILED` 時 | マットシルバー固定 |

### カスタム背景フォルダ

スキン設定の「ファイル選択」から変更できます。

> **重要**：**基本の `CLEAR` 背景のみ、UI テーマごとに別フォルダが用意されています。** 選択中の `UI Theme` に応じて対応する `CLEAR` 背景フォルダが自動で読み込まれます。ランク別 `CLEAR` 背景（`AAA` / `AA` / `A`）・`FAILED` 背景・プレイヤー欄背景は全テーマ共通です。

#### テーマ別フォルダ（`CLEAR` 背景のみ）

| フォルダ | 対応設定 | 同梱ファイル |
| :--- | :--- | :--- |
| `bg/clear/` | `CLEAR BG (LMN)` | `lmndefault_clear.png` |
| `bg/clear_classic/` | `CLEAR BG (ORG)` | `theme_org_clear.png` |
| `bg/clear_amazon/` | `CLEAR BG (AMZ)` | `theme_amz_clear.png` |
| `bg/clear_sun/` | `CLEAR BG (SUN)` | `theme_sun_clear.png` |

#### 全テーマ共通フォルダ

| フォルダ | 対応設定 | 備考 |
| :--- | :--- | :--- |
| `bg/clear_aaa/` | `CLEAR BG (AAA)` | 未配置時は選択中テーマの `CLEAR` 背景を参照 |
| `bg/clear_aa/` | `CLEAR BG (AA)` | 未配置時は選択中テーマの `CLEAR` 背景を参照 |
| `bg/clear_a/` | `CLEAR BG (A)` | 未配置時は選択中テーマの `CLEAR` 背景を参照 |
| `bg/fail/` | `FAILED BG` | 既定の `FAILED` 背景画像を同梱 |
| `bg/player/` | `Player Header BG` | 推奨比率: 約 `3:1`（`412x135 px` 以上の大きめな `3:1` 高解像度画像もそのまま利用可能）。`default`（`default.png`）選択時は選択中テーマに合った専用ヘッダー（`FAILED` 対応）を自動適用 |

### プレイヤー名の変更方法

左上の `PLAYER` 欄には各本体側のプロファイル名が表示されます。

- **bmz-player**
  - `F1` キーで BMZ メニューを開き、プロファイル（または一般設定）の「プレイヤー名 / 表示名」を変更してください。
  - IR 連携時は IR ハイライトの自分判定にもこの表示名が使用されます。
- **beatoraja / LR2oraja**
  - **方法 1（ランチャーから変更）**：ランチャーを起動し、「基本設定（またはプレイヤー設定）」内のプレイヤー名（`Name`）を書き換えて起動してください。
  - **方法 2（設定ファイルから直接変更）**：本体を終了した状態で `player/<プロファイル名>/config_player.json` をメモ帳などで開き、`"name": "..."` の部分を書き換えて保存してください。

### beatoraja / LR2oraja で利用する際の注意点

- **IR ランキング詳細パネルの開閉について**：`bmz-player` および SELECT 入力取得（`main_state.select_pressed`）に対応した `beatoraja` / `LR2oraja` 環境では、コントローラの `E2`（`SELECT`）ボタン・マウスクリックの両方で開閉できます。
- **ゲージ推移グラフの拡大トグルについて**：`bmz-player` および `START` 入力取得に対応した `beatoraja` / `LR2oraja` 環境ではコントローラーの `E1`（`START`）ボタンで、その他の環境でもキーボードの `2` キーで拡大表示の ON / OFF を切り替えられます。
- **プレイヤー欄カスタム背景（`bg/player/`）について**：`beatoraja` / `LR2oraja` では枠サイズ（`412x135 px`）に合わせて自動フィット表示されます。縦横比を崩したくない場合は、約 `3:1` 比率の画像（`412x135 px` 以上の大きめな高解像度画像も OK）をご用意ください。
- **長い曲名・アーティスト名の表示について**：`bmz-player` では横幅に合わせた文字縮小表示（`shrinkMode`）、`beatoraja` 系では標準の横縮小表示（`overflow`）で表示されます。
- **ランダムレーンパターンの表示について**：本体側がランダム配置番号（`ref=450〜456`）を返さない環境・設定の場合は、下地の通常 7 鍵盤（白・青）が表示されます。

### 利用規約

- **商用利用の禁止**：このスキンを商用利用することを禁止します。
- **免責事項**：このスキンの利用、および利用者が改変したことによって被った不利益や損害について、制作者は一切の責任を負いません。
- **サポート・修正について**：制作者の判断によりスキンの修正・更新を行う可能性はありますが、個別のサポートは行いません。

### クレジット

- **同梱フォント（`neon_black.ttf`）**：Noto Sans CJK JP Black（© 2014–2021 Adobe / [SIL Open Font License 1.1](https://openfontlicense.org/)）
