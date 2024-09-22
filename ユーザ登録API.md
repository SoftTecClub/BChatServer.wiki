# 機能要件
- ユーザ登録ができるAPIを作成する
- パスワードはMD5でハッシュ化する
- 入力チェック機能があること
- 入力内容に誤りがあったとき、レスポンスでどこに誤りがあるかわかる状態で返すこと

# 入力
## Name
ユーザが表示する名前

## userId
ログインする時のID

## email
ユーザのメールアドレス

## phoneNumber
ユーザの電話番号　※セキュリティの観点から必須ではないように設定する予定。
E.264形式に準拠した電話番号を設定する

## Jsonテンプレート
```json
{
  "name": "string",
  "userId": "string",
  "email": "string",
  "password": "string",
  "phoneNumber": "string"
}
```

# 出力
## 入力エラー 400
下記のようなフォーマットでエラー箇所がTrueになって返ってくる

```json
{
  "nameIsError": false,
  "userIdIsError": false,
  "emailIsError": true,
  "phoneNumberIsError": true,
  "passwordIsError": false
}
```

## 成功時 200
特にデータは返していないため、200が返ってきたらアカウントが発行されたことになります。

