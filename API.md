# API
## 牌 tile
萬子、筒子、索子、字牌の順に0～33で振られたidで表す

字牌は東、南、西、北、白、發、中の順
例.
- 一萬: 0
- 2筒: 9
- 🀄: 33

```json
[ 0, 1, 2, 9, 10, 11, 27, 27, 27 ]
```
一萬二萬三萬1筒2筒3筒東東東

別の記法として
```json
{ "man": "123", "pin": "123", "sou": "123", "honor": "11122" }
```
を用いる事もできる

manは萬子 pinは筒子 souは索子 honorは字牌を表す

それぞれの牌の種類ごとに1始まりで番号を振ったもの

上の表記は一萬二萬三萬1筒2筒3筒1索2索3索東東東南南を表す

## 手牌 hand
**副露牌を含まない**閉じた状態の手牌 いわゆる純手牌

アガリ牌があればアガリ牌を含む(ツモ/ロン問わず)

## 副露 melds
鳴きの種類と牌で表す
- チー: "chi"
- ポン: "pon"
- 暗槓: "ankan"
- 明槓: "minkan" (大明槓または小明槓)

```json
[
  {
    "type": "chi",
    "tiles": [ 1, 2, 3 ]
  },
  {
    "type": "pon",
    "tiles": { "honor": "666" }
  }
]
```

## アガリ判定
入力
- hand: 手牌
```json
{
  "hand": { "man": "456", "pin": "123456789", "sou": "33" }
}
```

出力
- result: アガリ形かどうか
```json
{
  "result": true
}
```

## シャンテン数
入力
- hand: 手牌
```json
{
  "hand": { "man": "34555", "pin": "223456", "sou": "99" }
}
```

出力
- result: シャンテン数 0の時テンパイ -1の時アガリ形
```json
{
  "result": 1
}
```

## 手牌計算
入力
- hand: 手牌
- winTile: アガリ牌
- melds: 副露 省略可
- doraIndicators: ドラ表示牌
- uradoraIndicators: 裏ドラ表示牌 省略可
- situation: あがった時の状況
- rules: 対局ルール
```json
{
  "hand": { "man": "444", "pin": "123456", "sou": "33" },
  "winTile": { "man": "4" },
  "melds": [
    {
      "type": "chi",
      "tiles": { "pin": "789" }
    }
  ],
  "doraIndicators": [ 13, 17 ],
  "uradoraIndicators": [ 22, 4 ],
  "situation": { "tsumo": true },
  "rules": { "kuitan": false, "player": "east", "round": "south" },
}
```

出力
- result: 計算結果
  - fu: 符
  - han: 翻
  - score: 点数
    - main: ツモ:親の点数 ロン:手の点数
    - sub: ツモ:子の点数 ロン:なし
  - yakus: 役のリスト
    - id: ID
    - han: 翻
    - name: 役の名前
  - fus: 符のリスト
    - id: ID
    - value: 符の値
    - name: 符の種類
```json
{
  "result": {
    "fu": 30
    "han": 3
    "score": {
      "main": 2000
      "sub": 1000
    },
    "yakus": [
      { "id": 19, "han": 1, "name": "一気通貫" },
      { "id": 50, "han": 2, "name": "ドラ" }
    ],
    "fus": [
      { "id": 0, "value": 20, "name": "副底" },
      { "id": 5, "value": 2, "name": "自摸" },
      { "id": 14, "value": 3, "name": "中張暗刻" }
    ]
  }
}
```

## エラー
```json
{
  "error": "error message"
}
```