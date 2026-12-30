# お会計（韓国旅行の割り勘）

姉妹2人（아야카 / 토모미）で使う、リンク共有のお会計Webアプリ。
GitHub Pages に置き、データは Firebase Realtime Database に保存する。

## ファイル

- `index.html` — アプリ本体（単一ファイル）
- `config.js` — Firebase の設定。プロジェクト作成後に実値へ差し替える

## 使い方

- 共有リンクは `https://…github.io/korea-accounting-web/#r=<部屋ID>` の形。
  部屋IDは32文字以上のランダム文字列にし、コードには書かない。
  リンクを知る人は誰でも見て直せるので、リンクは二人だけに渡す。
- 部屋IDが無いURLでは案内表示のみで、データは読まない。
- `config.js` がプレースホルダの間は「保存先に未接続」として
  その端末の中だけ（localStorage）に保存する。計算の確認用。

## データ構造

```
rooms/{roomId}/trips/{tripId}/
  name        旅行の名前
  rate        100ウォンあたりの円（例: 11.8）
  rateDate    レートの日付
  rateManual  手で直したレートかどうか（true の間は自動で上書きしない）
  createdAt
  items/{itemId}/
    amount    金額（入れたままの数字）
    currency  "KRW" か "JPY"
    payer     "아야카" か "토모미"
    memo      何の金額か
    createdAt
```

保存は旅行・項目・項目の欄ごとの単位で行い、全体を上書きしない。
相手の入力は `onValue` でほぼその場で反映される。

## レート

開いた時に frankfurter（キー不要）から KRW→JPY を取得し、
「100ウォン＝¥○○」と日付を表示する。
取得に失敗したら前回値、それも無ければ初期値 11.8 を使い、その旨を表示する。
レートは手でも直せて、直した旅行は自動で上書きされない（「自動に戻す」で解除）。
円換算は四捨五入。合計と精算は円で出す。

## Firebase ルールの例

部屋の一覧は読めず、部屋IDを知っている人だけがその部屋を読み書きできる形。
部屋そのものの削除は禁止し、値の型と長さを検証する。

```json
{
  "rules": {
    "rooms": {
      ".read": false,
      ".write": false,
      "$room": {
        ".read": true,
        ".write": "newData.exists()",
        "trips": {
          "$trip": {
            "name": { ".validate": "newData.isString() && newData.val().length <= 60" },
            "rate": { ".validate": "newData.isNumber() && newData.val() > 0 && newData.val() < 1000" },
            "items": {
              "$item": {
                "amount": { ".validate": "newData.isNumber() && newData.val() > 0 && newData.val() < 100000000" },
                "currency": { ".validate": "newData.val() === 'KRW' || newData.val() === 'JPY'" },
                "payer": { ".validate": "newData.val() === '아야카' || newData.val() === '토모미'" },
                "memo": { ".validate": "newData.isString() && newData.val().length <= 100" }
              }
            }
          }
        }
      }
    }
  }
}
```

## 公開前の確認

1. Firebase プロジェクト（Spark、カード登録なし）を作り、
   Realtime Database を asia-southeast1・ロックモードで作る。
2. 上のルールを貼る。部屋を1つ作る（初期データはアプリが作る）。
3. `config.js` に実値を入れる。
4. GitHub Pages に公開し、`#r=<部屋ID>` 付きリンクを二人で開いて
   入力が相手に反映されるか確かめる。
