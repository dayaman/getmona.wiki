# getmona

## 仕様
- Twitter bot
- Zaif APIのwebsocketを使い、Monacoinの価格をペアごとに保存
- 1時間に1回、ZaifのMonaCoinの日本円価格とBTC価格をツイート
- リプライを受け取ったとき、価格を返信する
- 昨日の終値と比較して変動があった場合、5%ごとにツイート

## 構成
- Python3
- Flask
- DB
  - SQLAlchemy
- CentOS 7

## Model
Latest_Price

|Column|Type|Other|
|----|----|----|
|pair|string|notnull|
|price|double||

Yesterday_Price

|Column|Type|Other|
|----|----|----|
|pair|string|notnull|
|price|double||
