### リポジトリプッシュとデプロイ
- git push heroku ブランチ名
- ブランチがmasterなら自動デプロイされる
- master以外なら ブランチ名:master でデプロイされる

### log
- heroku logs　でログ閲覧化
- リアルタイムにログみたいなら heroku logs -tail

### migrate
- heroku run rake db:migrate でマイグレーション
- DBリセットしたい場合、heroku run rake db:migrate:reset　は権限がないためエラーになる
- その場合 heroku pg:reset DATABASE でリセット可能

### 環境変数
- https://dashboard.heroku.com/apps/rails-capricorn/settings でGUI上から環境変数の設定可能