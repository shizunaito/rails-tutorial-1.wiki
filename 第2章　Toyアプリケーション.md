# やること
- Railsの機能紹介のためのアプリ作成
- scaffoldジェネレータを使う

## アプリケーションの計画
アプリケーション自体を作成するための準備。

- toy_appの作成　：　```rails _5.0.0.1_ new toy_app```
- Gemfileの変更し、インストール　：　```bundle install --without production```
- helloアクションを追加し、herokuにデプロイ  
（`git push heroku hogehoge:master`でブランチからデプロイできる）

### ユーザーのモデル設計
- Users　：　テーブル
- id,name,email　：　テーブルのカラム

![Users](https://github.com/shizunaito/rails-tutorial/wiki/images/Userstable.png)

### マイクロポストのモデル設計
user_id　：　マイクロポストとユーザーを関連づける役割

![Microposts](https://github.com/shizunaito/rails-tutorial/wiki/images/Micropost-table.png)

## Usersリソース
Usersリソースをscaffoldで作成。

- scaffoldで生成 ```rails generate scaffold リソース名（単数） モデル属性```  
今回は ```User name:string email:string```
- データベースをマイグレート ```rails db:migrate```

### ユーザーページを探索
Userの表示、作成、編集、削除を確認。

作られたページの一覧
![UsersUrl](https://github.com/shizunaito/rails-tutorial/wiki/images/users-url.png)

#### 演習
1. bodyの初めのpタグにあったがリロードでなくなった
2. 名前だけで作成可能
3. 間違ったメールアドレス(@aaa.com)で作成可能
4. ```User was successfully destroyed.```

### MVCの挙動
**/users にあるindexページをブラウザで開く**
