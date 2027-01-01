# Room Status by Lutarym

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **日本語**

![サンプルデータによるカードのプレビュー](docs/preview.png)

**Home Assistant 用の Lovelace カスタムカード**です。中央の廊下を囲む最大4部屋をオフィスの間取り図で表示します。部屋は状態（使用中 / 不在 / 空き / 予約済み / 閉鎖）ごとに色分けされ、次に空いている部屋を指すアニメーションの矢印、いずれかの部屋が使用中のときに廊下に現れる人物、状態を変更するポップアップを備えています。

**新機能:** 空いている部屋がなくなると警告（STOP 標識など）を表示する警告バナー

## 機能

- ✓ **4言語の画面表示**: ドイツ語、英語、フランス語、日本語。Home Assistant の言語に従います
- ✓ 廊下を囲む**最大4部屋**
- ✓ **部屋ごとに5つの状態**: 空き、使用中、不在、予約済み、閉鎖
- ✓ エンティティの内容を表示する**テキスト欄**（新機能）
- ✓ 空いている部屋への**アニメーション矢印**（10種類）
- ✓ 状態に応じた**部屋の色分け**
- ✓ タップして状態を変更する**ポップアップ**
- ✓ 画像と文章の**警告バナー**（新機能）
- ✓ **エディターですべて設定可能**
- ✓ モバイルとデスクトップに対応する**レスポンシブデザイン**
- ✓ **`input_select` または `input_text` ヘルパーに対応**

## HACS でのインストール

1. HACS → Frontend → **⋮** → カスタムリポジトリ
2. リポジトリの URL を入力: `https://github.com/Lutarym/Room-Status-by-Lutarym`
3. カテゴリー: **Dashboard**
4. 「Room Status by Lutarym」をインストール
5. Home Assistant を再読み込み（ブラウザのキャッシュを消去してください）

## 手動インストール

1. `lutarym-room-status-card.js` を `config/www/` にコピー
2. `Stop.png` を `config/www/` にコピー
3. Lovelace にリソースを追加:

```yaml
resources:
  - url: /local/lutarym-room-status-card.js
    type: module
```

## 基本設定

### 最小限の YAML 設定:

```yaml
type: custom:lutarym-room-status-card
rooms:
  - position: top-left
    label: オフィス 1
    entity: input_select.office1_status

  - position: top-right
    label: オフィス 2
    entity: input_select.office2_status
```

### 警告バナーあり:

```yaml
type: custom:lutarym-room-status-card
rooms:
  - position: top-left
    label: オフィス 1
    entity: input_select.office1_status
    person: 山田太郎

  - position: top-right
    label: オフィス 2
    entity: input_select.office2_status

warning_banner:
  enabled: true
  image_path: /local/Stop.png
  text: 部屋が空いてからお入りください
```

## 設定リファレンス

### 部屋の設定

| パラメーター | 型 | 例 | 説明 |
|-----------|-----|---------|-------------|
| `position` | string | `top-left` | 位置: `top-left`、`top-right`、`bottom-left`、`bottom-right` |
| `label` | string | `オフィス 1` | 部屋の名前（表示されます） |
| `entity` | string | `input_select.office_status` | 状態用のヘルパーエンティティ |
| `person` | string | `山田太郎` | 任意: 人の名前（間取り図に表示） |
| `is_exit` | boolean | `true` | 任意: 出口・非常口として表示 |

同じ位置は一度しか使えません。エディターで別の部屋がすでに使っている位置を選ぶと、
2つの部屋の位置が入れ替わります。位置が重複または無効な部屋は表示されず、
エディターに案内が出ます。

### 警告バナーの設定

| パラメーター | 型 | 初期値 | 説明 |
|-----------|-----|----------|-------------|
| `enabled` | boolean | `false` | バナーを有効にする |
| `image_path` | string | `/local/Stop.png` | 画像（PNG）のパス |
| `image_size` | number | `100` | 画像の一辺の長さ（px） |
| `font_size` | number | `16` | 警告文の文字サイズ（px） |
| `text_align` | string | `left` | 配置: `left`、`center`、`right`、`justify` |
| `text` | string | `部屋が空いてから...` | 警告文。初期値は Home Assistant の言語 |
| `show_when` | string | 空 | `immer`（常に）で常時表示。値がなければ、空いている部屋がなくなったときに表示 |

### 間取り図の高さ

間取り図の高さは固定で、警告やテキスト欄が表示・非表示になっても変わりません。
状態が変わっても部屋の大きさは同じです。

```yaml
room_height: 300
```

エディターの「間取り図の高さ(px)」でも設定できます。初期値は 250 です。

### カードの高さ

通常はカードが必要な高さを自分で計算します。ダッシュボードに合わない場合は、
値を指定できます。

```yaml
card_height: 520
```

エディターでの項目名は「カードの高さ(px)」です。空の場合はカードが自分で計算します。
値があればそれが優先され、カードは高さを測りません。

セクションレイアウトでドラッグしてサイズを変更した場合（YAML に `grid_options`
として保存）は、そのサイズが優先されます。

### テキスト欄

警告の下に、さらに2つのブロックを表示できます。ブロックの間には区切り線が
入りますが、その上に何かが表示されているときだけです。

**テキスト欄1（`info_box`）**は、中央揃えで高さ固定の文章だけの欄です。

**テキスト欄2（`info_box_2`）**は警告と同じ構成で、左に画像、右に文章が入ります。

```yaml
info_box:
  entity: input_text.room_note
  font_size: 20
  height: 80
  font_family: arial
  font_weight: bold

info_box_2:
  entity: input_text.second_note
  image_path: /local/Info.png
  image_size: 100
  font_size: 16
  text_align: left
  font_family: georgia
  italic: true
```

どちらの文章もエンティティの状態から取得します。空、`unknown`、`unavailable` の
場合は、区切り線とともに非表示になります。テキスト欄2の画像パスを空にすると、
文章だけが表示されます。

### テキスト欄1（`info_box`）

| パラメーター | 型 | 初期値 | 説明 |
|-----------|-----|----------|-------------|
| `entity` | string | | 状態を文章として表示するエンティティ |
| `font_size` | number | `18` | 文字サイズ（px） |
| `height` | number | `80` | 欄の高さ（px） |
| `font_family` | string | `theme` | フォント（下記参照） |
| `font_weight` | string | `normal` | `normal`、`semibold`、`bold` |
| `italic` | boolean | `false` | 斜体 |
| `underline` | boolean | `false` | 下線 |

この欄は常に全幅を使い、文章を中央に揃えます。

### テキスト欄2（`info_box_2`）

| パラメーター | 型 | 初期値 | 説明 |
|-----------|-----|----------|-------------|
| `entity` | string | | 状態を文章として表示するエンティティ |
| `image_path` | string | | 左の画像のパス。空: 文章のみ |
| `image_size` | number | `100` | 画像の一辺の長さ（px） |
| `font_size` | number | `16` | 文字サイズ（px） |
| `text_align` | string | `left` | `left`、`center`、`right`、`justify` |
| `font_family` | string | `theme` | フォント（下記参照） |
| `font_weight` | string | `semibold` | `normal`、`semibold`、`bold` |
| `italic` | boolean | `false` | 斜体 |
| `underline` | boolean | `false` | 下線 |

### フォント

`font_family` の値: `theme`（ダッシュボードのフォント）、`roboto`、`arial`、
`verdana`、`tahoma`、`trebuchet`、`georgia`、`times`、`courier`、およびシステム
フォントの `sans`（サンセリフ）、`serif`（セリフ）、`mono`（等幅）。

フォントは表示する端末に入っている必要があります。ない場合は似たフォントが
使われます。Roboto は Home Assistant に含まれているため、どこでも使えます。

エディターでは「テキスト欄1」と「テキスト欄2」の項目にあります。

### 全体の設定

| パラメーター | 型 | 初期値 | 説明 |
|-----------|-----|----------|-------------|
| `corridor_width` | number | `68` | 廊下の幅（px） |
| `room_height` | number | `250` | 間取り図の固定の高さ（px） |
| `card_height` | number | 自動 | HA がカード用に確保する高さ。空で自動 |
| `person_icon_size` | number | `34` | 人物アイコンの大きさ（px） |
| `arrow_animation` | number | `1` | 矢印アニメーションの種類（1-10） |
| `font_size_label` | number | `1.2` | 部屋名の文字サイズ |
| `font_size_person` | number | `0.88` | 人の名前の文字サイズ |
| `font_size_status` | number | `1.05` | 状態の文字サイズ |
| `font_size_closed` | number | `1.2` | 「閉鎖」の文字サイズ |
| `reference_width` | number | `800` | 拡大縮小の基準幅 |
| `status_labels` | object | - | 状態の独自ラベル |
| `status_show_wayfinding` | object | - | 状態ごとの矢印表示 |

## ヘルパーの準備

状態の値はヘルパーに保存されるため、どの言語でもドイツ語のままです。カードの
表示は翻訳されます。次の値をそのまま使ってください。

### `input_select` の場合（推奨）:

```yaml
input_select:
  office_status:
    name: "オフィスの状態"
    options:
      - frei
      - belegt
      - nicht besetzt
      - reserviert
      - geschlossen
    initial: frei
```

### `input_text` の場合:

```yaml
input_text:
  office_status:
    name: "オフィスの状態"
    initial: frei
```

## 状態の値

- **frei**（空き）: 部屋は空いており、矢印が指します
- **belegt**（使用中）: 人が使用中です
- **nicht besetzt**（不在）: 部屋に人がいません
- **reserviert**（予約済み）: 部屋は予約されています
- **geschlossen**（閉鎖）: 部屋は閉鎖中です（灰色で表示）

大文字と小文字、余分な空白は区別しないため、`Belegt` は `belegt` と同じです。
その他の値は閉鎖として表示され、エンティティと値がブラウザのコンソール（F12）に
出力されます。

## 使い方

- 部屋をタップすると、状態を変更するポップアップが開きます。
- 現在の状態をタップすると、ポップアップが閉じるだけです。
- エンティティのない部屋ではポップアップは開きません。
- ドロップダウンヘルパーに選択肢がないなどの理由で変更に失敗すると、
  Home Assistant が理由を表示します。

## 英語版の元のカードからの移行

元のカードの英語の値は読み取られません。`status_labels` と
`status_show_wayfinding` で名前を変更してください。

| 元の値 | 新しい値 |
|----------|---------|
| `free` | `frei` |
| `occupied` | `belegt` |
| `appointment` | `nicht besetzt` |
| `reserved` | `reserviert` |
| `closed` | `geschlossen` |

古い値が残っている場合は、ブラウザのコンソール（F12）に表示されます。

## 矢印のアニメーション

1. **Draw**: 描かれる
2. **Pulse**: 脈打つ
3. **Blink**: 点滅する
4. **Glow**: 光る
5. **Bounce**: 跳ねる
6. **Flow**: 流れる
7. **Wave**: 波の効果
8. **Chase**: 追いかける
9. **Dots**: 点
10. **Runlight**: 流れる光

## エディターでの設定

カードは Lovelace のビジュアルエディターですべて設定できます。

1. **ダッシュボードを編集** → カードを追加
2. `Room Status by Lutarym` を選択（カードの種類: `custom:lutarym-room-status-card`）
3. 右側のパネルですべての項目を設定
4. **保存**してすぐに確認

## 警告バナーの例

### 空いている部屋がなくなったら警告する:
```yaml
warning_banner:
  enabled: true
  image_path: /local/Stop.png
  text: お待ちください。空いている部屋がありません
```
空いている部屋がなくなるとバナーが表示されます。各部屋がどの状態かは関係ありません。
非常口は数えません。

| 部屋1 | 部屋2 | 部屋3 | バナー |
|--------|--------|--------|--------|
| 使用中 | 空き | 閉鎖 | いいえ |
| 使用中 | 使用中 | 空き | いいえ |
| 使用中 | 予約済み | 不在 | はい |
| 使用中 | 使用中 | 閉鎖 | はい |
| 閉鎖 | 閉鎖 | 閉鎖 | はい |

`show_when: belegt` など以前のバージョンの値も同じ動作になります。

### STOP 標識を常に表示する:
```yaml
warning_banner:
  enabled: true
  image_path: /local/Stop.png
  image_size: 120
  font_size: 22
  text_align: center
  text: 部屋が空いてからお入りください
  show_when: immer
```
`immer` を指定すると、部屋の状態に関係なく標識が表示され続けます。

### バナーの下のテキスト欄:
```yaml
info_box:
  entity: input_text.room_note
  font_size: 22
  height: 100
```
エンティティの状態が空の場合、欄は非表示になります。

## 画像の条件

- **形式:** 背景が透明な PNG
- **推奨サイズ:** 200×200 ピクセル
- **表示サイズ:** `image_size` で設定（初期値 100 px）

## サポートと不具合

- 不具合の報告: GitHub Issues
- 質問がある場合は README とエディターの説明を確認してください

## ライセンス

GNU General Public License v3.0 (GPL-3.0)。[LICENSE](LICENSE) を参照してください。

## 変更履歴

### v2.1.0
- ✨ 画面表示と README がドイツ語、英語、フランス語、日本語に対応

### v2.0.0
- ✨ 警告バナーを追加
- ✨ ドイツ語の状態名: frei、belegt、nicht besetzt、reserviert、geschlossen
- ✨ 画面表示と文書をすべてドイツ語化
- ✨ 警告バナーのエディター設定
- ✨ モバイル向けレスポンシブデザイン
- ✨ エンティティの内容を表示するテキスト欄1と2（フォント、太さ、斜体、下線を設定可能）
- ✨ カードと間取り図の高さを設定可能
- 🔧 現在の状態をタップするとポップアップが閉じるだけに変更（元のカードでは部屋が閉鎖になっていた）
- 🔧 状態の値は大文字と小文字を区別せず、不明な値と古い英語のキーをコンソールに表示
- 🔧 状態の変更に失敗すると Home Assistant にメッセージを表示
- 🔧 エディター: 項目間の移動でフォーカスを維持、最後の部屋は削除不可、重複した位置は入れ替え
- 🔧 ぼかしを使うテーマでもポップアップが画面全体を覆うように修正
- 🔧 高さ: ha-card の枠と rem 単位の行の高さを正しく考慮

---

**どうぞご活用ください！** 🚀
