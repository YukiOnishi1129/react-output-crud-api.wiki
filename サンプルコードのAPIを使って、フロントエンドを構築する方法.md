# 概要
このリポジトリのバックエンドAPIのコードを使って、フロントエンドのアウトプットをしていく準備方法を説明します。

## 準備方法

ルートディレクトリ直下にご自身で作成したreactのコードを持ってきてください。


また、APIのurlがhttp://localhost:4000 なので、そのurlを指定してフロントエンドを実装していってください。


## API仕様


|   | メソッド | URI | 権限 |
| ------------- | ------------- | ------------- | ------------- |
| Todo一覧取得  | GET  | /api/v1/todos  | なし  |
| Todo詳細取得  | GET  | /api/v1/todos/:id  | なし  |
| Todo新規登録  | POST  | /api/v1/todos  | なし  |
| Todo更新  | PUT  | /api/v1/todos/:id  | なし  |
| Todo削除  | DELETE  | /api/v1/todos/:id  | なし  |



