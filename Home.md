###　概要
* spring securityにて認証し、クライアント(AngularJS)側で認可処理を行う。
* メールアドレス＆パスワードにて認証を行う。
* 認証結果をlocalStorageに格納し、格納された権限に応じて認可処理をする。
* mysqlにてdemoという名前でスキーマを作成すれば、初期データ投入まで行う。

ざっくり解説はこちら→[Qiita](http://qiita.com/HHFactory/items/0fcdb0dd2543d46a78fd#%E5%8F%82%E8%80%83%E8%B3%87%E6%96%99)  

### デモデータのログイン情報  
鈴木一朗[ロール:ROLE_ADMIN]:admin@hhfacotry.com/PW:admin  
田中太郎[ロール:ROLE_USER]:user@hhfacotry.com/PW:user  
佐藤花子[ロール:ROLE_GUEST]:guest@hhfacotry.com/PW:guest

  
  
