# sqlインジェクション確認

サンプルファイルは[こちら](https://gitlab.com/gs_hayato/gs-php-01/-/blob/master/sql_injection.zip)。

{% hint style="warning" %}
SQLインジェクションを体験するために、**わざと脆弱にしたサンプル**です。実際のコードでは絶対に真似しないでください。
{% endhint %}

## 準備

1. phpMyAdminで、DB `sql_test` を作成
2. `SQL/users.sql` をインポート
3. `http://localhost/sql_injection/` を開く

単純なログイン機能になっています。id, pwは以下の通りです。

| id | pw | 名前 |
|---|---|---|
| user1 | password1 | 山田 |
| user2 | password2 | 田中 |
| user03 | password03 | 佐藤 |

{% hint style="info" %}
サンプルではパスワードをそのまま保存していますが、本来はハッシュ化して保存します（Day4で扱います）。
{% endhint %}

## 普通にログインする

通常は、上記の正しいidとpwを入力しないとログインできません。

たとえば id: `user2`、pw: `password2` でログインすると、実行されるSQLは以下の通りです。

```sql
SELECT * FROM users where user_id = 'user2' and password = 'password2';
```

`users`テーブルから、`user_id`が`'user2'`、かつ`password`が`'password2'`の行を探して、見つかればログインできる、という処理です。

## 攻撃してみる

pw欄に以下を入力してみましょう（idは `user2` のまま）。

```
' or 'a' = 'a
```

この時、実行されるSQLは以下の通りです。

```sql
SELECT * FROM users where user_id = 'user2' and password = '' or 'a' = 'a';
```

**ログインできてしまいます。しかも、表示されるのは田中さんではなく山田さんです。**

## 何が起きた？

SQLでは、`AND` が `OR` より先に計算されます。なので、条件は次のように読みます。

```
( user_idが'user2' かつ passwordが'' )  もしくは  ( 'a'と'a'が等しい )
```

`'a' = 'a'` は常に正しいので、**すべての行が条件に当てはまります**。

その結果、usersテーブルの全員分の行が返ってきます。プログラムは最初の1行（山田さん）を取り出すので、山田さんとしてログインできてしまいました。

つまり、**パスワードがわからなくても、それどころかidが何であっても（存在しないidでも）、先頭のユーザーとしてログインできてしまう**ということです。

{% hint style="info" %}
入力した `'` で文字列が途中で閉じられ、`or 'a' = 'a` の部分がSQLの命令として扱われてしまいました。Day2で体験した「入力した文字でSQLの構造を壊される」のと同じ仕組みです。
{% endhint %}

## 防ぎ方

フォームから送られた値を、直接SQLに埋め込まないようにします。Day2で習った、**プレースホルダ＋bindValue**を使います。

**Before（脆弱）**

```php
$sql = "SELECT * FROM users where user_id = '$id' and password = '$pw';";
$stmt = $pdo->prepare($sql);
$status = $stmt->execute();
```

**After（安全）**

```php
$stmt = $pdo->prepare('SELECT * FROM users WHERE user_id = :user_id AND password = :password');
$stmt->bindValue(':user_id', $id, PDO::PARAM_STR);
$stmt->bindValue(':password', $pw, PDO::PARAM_STR);
$status = $stmt->execute();
```

bindValueを使うと、`' or 'a' = 'a` は「そういう文字列のパスワード」として扱われます。SQLの構造は変わらないので、ログインできません。
