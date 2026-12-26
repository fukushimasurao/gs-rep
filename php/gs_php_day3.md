# 013\_gs\_php\_day3

## PHP授業 全5日間の概要

| Day | テーマ | 学ぶこと |
|---|---|---|
| Day1 | PHP基礎 | 変数・配列・関数・ループ、フォーム操作、ファイル保存 |
| Day2 | DB入門 | DB・テーブルの概念、SQL（INSERT/SELECT）、PHPからDB操作（PDO） |
| **Day3** | **CRUD** | **詳細表示・更新（UPDATE）・削除（DELETE）、コードの関数化** |
| Day4 | ログイン機能 | セッション管理、権限による処理の分岐、パスワードのハッシュ化 |
| Day5 | DBリレーション | テーブルの設計・正規化、JOINで複数テーブルを扱う |

### 授業資料 <a href="#shou-ye-zi-liao" id="shou-ye-zi-liao"></a>

[資料はこちら](https://gitlab.com/gs_hayato/gs-php-01/-/blob/master/php03.zip)

## 前回のおさらい

* DBを利用した
* `PhpMyAdmin`を利用してDBを操作した。
* `SQL`の`INSERT`を書いた
* `SQL`の`SELECT`を書いた
* PHPのフロント画面から、フォームを使ってDBに登録した。

## 今回やること

* 各ファイルにある同じような作業を一つにまとめます。(require)

前回は、CRUD機能の`Create（生成）`、`Read（読み取り）`を行いました。

今日は、`Update（更新）`、`Delete（削除）`をやっていきます。

* `CRUD`とは？ [https://wa3.i-3-i.info/word123.html](https://wa3.i-3-i.info/word123.html)

## 本日のタイムライン

| コマ | テーマ | 内容 |
|---|---|---|
| コマ1（50分） | 復習・詳細表示 | 前回復習 → detail.php実装 |
| コマ2（50分） | 更新・削除・危険体感 | update.php/delete.php実装 |
| コマ3（50分） | 関数化・まとめ | funcs.phpへのリファクタリング → 宿題説明 |

### AIに渡すコンテキスト定型文

AI に質問する前に、毎回以下をチャットに貼り付けてください。これを渡すことで、授業の内容に合ったコードを生成してくれます。

```
【このAIセッションのコンテキスト】
- PHPの授業でXAMPPを使っています
- フレームワークは使わず、素のPHPで書きます
- DBはMySQLで、接続にはPDOを使います
- DB名: gs_db_class3、テーブル: gs_an_table
- カラム: id(PK,AI), name(varchar64), email(varchar128), age(int), content(text), indate(datetime)
- コードはシンプルに。初学者向けで、変数名もわかりやすく
- mysql_*関数やmysqliは使わず、必ずPDO＋プレースホルダで書いてください
- SQLの実行（execute）は try-catch で囲み、失敗したら PDOException のメッセージを表示して止めてください
- DB接続などの共通処理は、すでにfuncs.phpにまとめる方針で進めています
```

---

## コマ1：復習・詳細表示

### XAMPPの起動、DB準備

XAMPPのapache,mysql serverを起動させてください。

http://localhost/phpmyadminを開いて、DBを用意しましょう。

↓を新たに作成してください。

```
データベース名：gs_db_class3
```

1. 作成ボタンをクリック 左側に`gs_db_class3`というデータベースができていると思います。 現在は空っぽです。

### SQLファイルからインポート

〇〇.sqlというSQLファイルをインポートしてデータを作成します。

1. 念の為、左側のメニューから`gs_db_class3`をクリック
2. gs\_db3を選択した状態でインポートタブをクリック
3. ファイルを選択をクリックして配布した資料内のSQLフォルダ内のphp3\_sql.sqlを選択
4. 実行してみる
5. 授業用のDBと中身を確認

### 登録処理までの確認（前回の復習）

{% hint style="success" %}
**Day2の4ブロック構造を思い出そう**

授業を始める前に、、、

PHPでDB操作をするとき、4ブロックで書くとお伝えしました。
どんな項目だったか思い出してみましょう。

<details>

<summary>答え</summary>

1. DB接続
2. SQL作成
3. 実行
4. 実行後の処理

</details>
{% endhint %}

### `index.php`の中身確認

まずは、`index.php`を確認してみましょう。

`form`の設置と`insert.php`へ`post`で送る処理が確認できます。

```html
<form method="POST" action="insert.php">
```

### `insert.php`の中身確認、修正

* `$db_name`の内容が問題ないか確認しましょう。
* insert処理部分が`*******`になっているので修正しましょう。
  * `gs_an_table`に、POSTで受け取った内容を挿入してください。

<details>

<summary>答え</summary>

```php
// idはAUTO_INCREMENTなので、NULLを渡すと自動で連番が入ります（Day2と同じ）。
// idごと省略して書いてもOKです。
$stmt = $pdo->prepare('INSERT INTO gs_an_table(id, name, email, age, content, indate)
                        VALUES(NULL, :name, :email, :age, :content, now())');

$stmt->bindValue(':name', $name, PDO::PARAM_STR);
$stmt->bindValue(':email', $email, PDO::PARAM_STR);
$stmt->bindValue(':age', $age, PDO::PARAM_INT); //Integer（数値の場合 PDO::PARAM_INT)
$stmt->bindValue(':content', $content, PDO::PARAM_STR);
```

</details>

ここまで確認できたら、登録処理ができるかどうかの確認をしましょう。

### 一覧画面（select.php）の確認

すでにコードは書いてあるので、どのようなSQLが記載されているか等を確認してください。

\-----（ここまでは、day2の復習）-----

## 詳細画面を実装

各項目の詳細画面を作成するために、

1. `select.php`から、更新したい項目の`id`を`detail.php`に送る。
2. `detail.php`にて、受け取った`id`を元に、その`id`の情報を表示する

の流れを作ります。

{% hint style="info" %}
**今日作る画面の全体像**

「form → 処理するphp → フロント（表示）」という流れが複数のファイルをまたいで続くので、迷子になりやすいポイントです。まずは全体の地図を確認しましょう。

```mermaid
flowchart LR
    select[select.php<br>一覧表示] -- "GET: id" --> detail["detail.php<br>WHERE id=:id で<br>1件だけ取得+表示"]
    detail -- "POST: id,name,email,age,content" --> update["update.php<br>WHERE id=:id の<br>1件だけUPDATE"]
    update -- redirect --> select
    select -- "POST: id" --> delete["delete.php<br>WHERE id=:id の<br>1件だけDELETE"]
    delete -- redirect --> select
    index[index.php<br>新規登録フォーム] -- "POST: name,email,age,content" --> insert[insert.php<br>INSERT実行]
    insert -- redirect --> select
```

* `select.php`が一覧の入口。ここから`detail.php`（更新）と`delete.php`（削除）の2方向に分岐する
* `detail.php`は「表示するphp」であり、送信先は`update.php`（別ファイル）になっている点に注意（detail.php自身はUPDATEを実行しない）
* `insert.php`・`update.php`・`delete.php`はいずれも「処理をしたらselect.phpにリダイレクトする」という同じ終わり方をする
* 図中の`WHERE id=:id`が何を意味するかは、この後の「idを渡して処理する」流れで詳しく確認します
{% endhint %}

## まず更新画面にidを送る為のリンクを作成する

`select.php`の各項目をクリックしたら、その項目の詳細画面に遷移する様にします。 よって、`detail.php`に`id`を送るために、urlに`パラメータ(URLパラメータ)`を追加して遷移させてあげます。

{% hint style="info" %}
`パラメータ(URLパラメータ)`って何だっけ？

例えば、`https://eow.alc.co.jp/search?q=english`の`q=english`の部分です。
{% endhint %}

1. `select.php`のデータ表示の`while`文内の`HTML`生成にリンクを作成(`GETデータ送信リンク`)

※表示されるイメージは、

```html
<p>
    <a href="detail.php?id=XXX">2022-09-22 16:06:42 : 徳川家康</a>
</p>
```

としたい。

```php
//GETデータ送信リンク作成
// <a>で囲う。
$view .= '<div class="data-row">';
$view .= '<a href="detail.php?id=' . $result['id'] . '">';
$view .= "{$result['indate']} : {$result['name']}"; // 文字列は、ダブルクオーテーション利用すると変数展開可能
$view .= '</a>';
$view .= '</div>';
```

{% hint style="info" %}
文字列をダブルクオーテーションで囲んであげると、 その中で変数展開が可能になります。

```php
$modifier = 'good';

echo "I am $modifier_man!!" // これだと、一見してどこまで変数か分かりづらいので、{}で囲ってあげることも可能。
echo "I am {$modifier}_man!!"  // ${modifier} でもok
```

なお、ダブルクオーテーションの中で、ダブルクオーテーションは利用できないので気をつけましょう。

❌ `$str="He is "GREAT" teacher.";` ◎　`$str='He is "GREAT" teacher.';`
{% endhint %}

{% hint style="info" %}
`htmlspecialchars()`の利用は後でやるので、ここでは一旦省略します。
{% endhint %}

書けたら、ブラウザの検証ツールからaタグのリンクの飛び先(`detail.php`)をチェック

もしくは、リンクをクリックして、

http://localhost/test/detail.php?id=XXX

に遷移するか確認する。

{% hint style="info" %}
**「idを渡して処理する」ときの注意点**

更新の場合、idは上の地図の中で「select.php → detail.php」と「detail.php → update.php」の2回、受け渡し方を変えて渡っています。

* 1回目（select→detail）は**GET**。URLの`?id=3`として渡る
* 2回目（detail→update）は**POST**。フォーム内の`<input type="hidden" name="id" value="3">`として渡る
* どちらの場合も、受け取った側は必ず`WHERE id=:id`で絞り込むこと。これを忘れると「1件だけ操作するつもりが全件に影響する」というWHERE忘れ事故になります（コマ2で詳しく体感します）
{% endhint %}

## 更新画面(detail.php)を作成する

{% hint style="success" %}
**【AI活用】detail.phpのスケルトンをAIに渡して穴埋めしてもらおう**

以下のスケルトンをAIに渡して、`/* */`の部分を埋めてもらいましょう。埋め終わったら、授業資料の完成形と見比べて「違う部分を探して」みてください。

【サンプルプロンプト】
```
【コンテキスト】
- PHPの授業でXAMPPを使っています
- フレームワークは使わず、素のPHPで書きます
- DBはMySQLで、接続にはPDOを使います
- DB名: gs_db_class3、テーブル: gs_an_table
- カラム: id(PK,AI), name(varchar64), email(varchar128), age(int), content(text), indate(datetime)

【依頼】
以下のスケルトンの /* */ 部分を埋めてください。構造とコメントは変えないでください。
select.phpから送られてくるidを使って、そのidの1件だけをSELECTするコードです。

<?php
// select.phpから送られてくる対象のIDを取得
$id = /* GETで受け取る */;

// 1. DB接続
try {
    $pdo = new PDO(/* 接続情報 */);
} catch (PDOException $e) {
    exit('DB Connection Error:' . $e->getMessage());
}

// 2. SQL作成
// WHERE id=:idを使って1件だけ取得する
$stmt = $pdo->prepare(/* SELECT文 */);
/* bindValueを1行 */

// 3. 実行
try {
    $stmt->execute();
} catch (PDOException $e) {
    exit('SQLError:' . $e->getMessage());
}

// 4. 実行後の処理
$result = /* 1件だけ連想配列で取得するfetchの書き方 */;
?>
```
{% endhint %}

1. detail.phpにデータ取得処理を記述

`detail.php`の完成形（AIの出力と見比べてみよう）

```php
<?php
//select.phpから送られてくる対象のIDを取得
$id = $_GET['id'];

// DB接続(insert.phpとかから持ってきてください)
try {
    $db_name = 'gs_db_class3';    //データベース名
    $db_id   = 'root';      //アカウント名
    $db_pw   = '';      //パスワード：MAMPは'root'
    $db_host = 'localhost'; //DBホスト
    $pdo = new PDO('mysql:dbname=' . $db_name . ';charset=utf8mb4;host=' . $db_host, $db_id, $db_pw);
} catch (PDOException $e) {
    exit('DB Connection Error:' . $e->getMessage());
}

//3．データ登録SQL作成
// WHERE id=:idを利用して、１つだけ情報を取得してください。
$stmt = $pdo->prepare('SELECT * FROM gs_an_table WHERE id=:id;');
$stmt->bindValue(':id',$id,PDO::PARAM_INT);
try {
    $stmt->execute();
} catch (PDOException $e) {
    //*** function化する！******\
    exit('SQLError:' . $e->getMessage());
}

//4．データ表示
$result = $stmt->fetch(PDO::FETCH_ASSOC);
?>
```

{% hint style="success" %}
**【自分で書こう】**

コピペして動作確認したら、以下の2箇所を削除して自分で書いてみよう。

1. `prepare()`の中のSQL文（WHERE句を忘れずに）
2. `bindValue`の1行
{% endhint %}

### HTMLを書く前に、$resultの中身を確認しよう

HTMLの`value`に埋め込む前に、`$result`にどんなデータが入っているかを`var_dump`で確認しておきましょう。

```php
echo '<pre>';
var_dump($result);
echo '</pre>';
exit();
```

`$stmt->fetch(PDO::FETCH_ASSOC)`は連想配列で返るので、`$result['name']`や`$result['email']`のようにキー名でアクセスできることを確認してください。

確認できたら、上記の`var_dump`と`exit()`は削除してください（残したままだとこの後のHTML表示に進めません）。

1. detail.phpに更新画面用のHTMLを記述

`index.php`のコードをまるっとコピーして貼り付け！

1. detail.phpのHTML内formのaction先をupdate.phpに変更する

```php
<form method="POST" action="update.php">
 .....省略
</form>
```

1. フォーム `input`に初期値を設定

```html
<label>名前：<input type="text" name="name" value="<?= $result['name'] ?>"></label><br>
<label>Email：<input type="text" name="email" value="<?= $result['email'] ?>"></label><br>
<label>年齢：<input type="text" name="age" value="<?= $result['age'] ?>"></label><br>
<label><textarea name="content" rows="4" cols="40"><?= $result['content'] ?></textarea></label>

```

1. detail.phpのHTML内formの送信ボタン直上に以下を追記

```php
 <!-- ↓追加 -->
<input type="hidden" name="id" value="<?= $result['id'] ?>">

 <!-- ↓「送信」も「更新」に直しちゃいましょう -->
<input type="submit" value="更新">
```

書き終わったら、ブラウザのdev toolsで、idが送れる状態になっているか確認しましょう。

---

## コマ2：更新・削除・危険体感

### UPDATE（データ更新）

**書式**

**whereを忘れないようにしましょう。**

```sql
UPDATE テーブル名 SET 更新対象1=:更新データ ,更新対象2=:更新データ2,... WHERE id = 対象ID;
```

{% hint style="success" %}
**【AI活用】update.phpを全部AIに書かせてみよう**

detail.phpと同じ4ブロック構造なので、今度はAIに丸ごと生成してもらい、資料と比較する形で進めます。

【サンプルプロンプト】
```
【コンテキスト】
- PHPの授業でXAMPPを使っています
- フレームワークは使わず、素のPHPで書きます
- DBはMySQLで、接続にはPDOを使います
- DB名: gs_db_class3、テーブル: gs_an_table
- カラム: id(PK,AI), name(varchar64), email(varchar128), age(int), content(text), indate(datetime)

【依頼】
detail.phpのフォームから送られてくるname, email, age, content, id を
POSTで受け取り、idを条件にUPDATEするupdate.phpを書いてください。
「1.DB接続」「2.SQL作成」「3.実行」「4.実行後の処理」の4ブロックのコメントを
入れてください。更新後はselect.phpにリダイレクトしてください。
SQLの実行（execute）は try-catch で囲み、失敗したら PDOException のメッセージを表示して止めてください
```

生成されたコードと、下の完成形コードを見比べて「同じ構造になっているか」を確認しましょう。
{% endhint %}

1. update.phpに更新処理を追記

```php
//1. POSTデータ取得
$name   = $_POST['name'];
$email  = $_POST['email'];
$age    = $_POST['age'];
$content = $_POST['content'];
$id = $_POST['id']; // ←追加

//2. DB接続します
try {
    $db_name = 'gs_db_class3';    //データベース名
    $db_id   = 'root';      //アカウント名
    $db_pw   = '';      //パスワード：XAMPPはパスワード無しに修正してください。
    $db_host = 'localhost'; //DBホスト
    $pdo = new PDO('mysql:dbname=' . $db_name . ';charset=utf8mb4;host=' . $db_host, $db_id, $db_pw);
} catch (PDOException $e) {
    exit('DB Connection Error:' . $e->getMessage());
}

//３．データ登録SQL作成

// UPDATE文にする
$stmt = $pdo->prepare( 'UPDATE gs_an_table SET name = :name, email = :email, age = :age, content = :content, indate = now() WHERE id = :id;' );

$stmt->bindValue(':name', $name, PDO::PARAM_STR);/// 文字の場合 PDO::PARAM_STR
$stmt->bindValue(':email', $email, PDO::PARAM_STR);// 文字の場合 PDO::PARAM_STR
$stmt->bindValue(':age', $age, PDO::PARAM_INT);// 数値の場合 PDO::PARAM_INT
$stmt->bindValue(':content', $content, PDO::PARAM_STR);// 文字の場合 PDO::PARAM_STR
$stmt->bindValue(':id', $id, PDO::PARAM_INT);// 数値の場合 PDO::PARAM_INT
try {
    $stmt->execute();
} catch (PDOException $e) {
    //*** function化する！******\
    exit('SQLError:' . $e->getMessage());
}

//４．データ登録処理後
//*** function化する！*****************
header('Location: select.php');
exit();
```

{% hint style="info" %}
`UPDATE`文は、,`WHERE`を忘れない様に注意
{% endhint %}

### 削除処理を実装していく

PHPの基本処理、登録・表示（取得）・更新・削除の4つのうちの最後の一つです。 削除処理は削除ボタンクリック→削除処理の流れなので比較的簡単です。

### DELETE（データ削除）

**書式**

```sql
DELETE FROM テーブル名 WHERE id = :id
```

{% hint style="info" %}
WHERE句で指定しないと、全部消えるので、超注意
{% endhint %}

### 削除ボタン（削除フォームを作成する）

1. select.phpのデータ表示のwhile文内のHTML生成に削除フォームを作成

```php
//POSTデータ送信フォーム作成
$view .= '<div class="data-row">';
$view .= '<a href="detail.php?id=' . $result['id'] . '">';
$view .= $result["indate"] . "：" . $result["name"];
$view .= '</a>';

// 削除formの実装。削除は<a>ではなく<form method="POST">で送る
$view .= '<form method="POST" action="delete.php">';
$view .= '<input type="hidden" name="id" value="' . $result['id'] . '">';
$view .= '<button type="submit">削除</button>';
$view .= '</form>';

$view .= '</div>';
```

1. delete.phpに削除処理を作成する

{% hint style="success" %}
**【AI活用】delete.phpをAIに書かせてみよう**

update.phpとの共通点・差分に注目しながら見比べてみてください。

【サンプルプロンプト】
```
【コンテキスト】
- PHPの授業でXAMPPを使っています
- DBはMySQLで、接続にはPDOを使います
- DB名: gs_db_class3、テーブル: gs_an_table

【依頼】
select.phpのフォームからPOSTで送られてくるidを受け取り、
そのidのレコードをDELETEするdelete.phpを書いてください。
update.phpと同じ4ブロック構造のコメントを入れてください。
削除後はselect.phpにリダイレクトしてください。
SQLの実行（execute）は try-catch で囲み、失敗したら PDOException のメッセージを表示して止めてください
```
{% endhint %}

AIが生成したコードの見本（`update.php`の中身をコピペして、不要部分を修正削除しても作れます）

```php
//1.対象のIDを取得
// POSTで取得するので、POSTに書き換え
$id   = $_POST['id'];

//2.DB接続します
try {
    $db_name = 'gs_db_class3'; //データベース名
    $db_id   = 'root'; //アカウント名
    $db_pw   = ''; //パスワード：MAMPは'root'
    $db_host = 'localhost'; //DBホスト
    $pdo = new PDO('mysql:dbname=' . $db_name . ';charset=utf8mb4;host=' . $db_host, $db_id, $db_pw);
} catch (PDOException $e) {
    exit('DB Connection Error:' . $e->getMessage());
}


//3.削除SQLを作成
$stmt = $pdo->prepare('DELETE FROM gs_an_table WHERE id = :id');
$stmt->bindValue(':id', $id, PDO::PARAM_INT);
try {
    $stmt->execute();
} catch (PDOException $e) {
    //*** function化する！******\
    exit('SQLError:' . $e->getMessage());
}

//４．データ登録処理後
//*** function化する！*****************
header('Location: select.php');
exit();

```

{% hint style="success" %}
**【AI活用】なぜ削除はGETよりPOSTがいいのか、AIに聞いてみよう**

出来上がったコードを見ると、detail.phpへのリンクはGET、delete.phpへの削除はPOSTになっています。この違いをAIに質問して、出てきた回答を確認しましょう。

【サンプルプロンプト】
```
PHPの授業でDBを学んでいます。初学者向けにわかりやすく教えてください。

【質問】
detail.phpへの遷移リンクはGET（<a href="detail.php?id=...">）で作りましたが、
delete.phpへの削除ボタンはPOST（<form method="POST">）で作るように言われました。
なぜ削除処理はGETではなくPOSTの方がいいのですか？
```

AIの回答を確認したら、以下を開いて答え合わせをしてみましょう。

<details>

<summary>確認してほしいポイント</summary>

* GETリンクだと、ブラウザの先読み（プリフェッチ）機能やクローラーがリンクを開いただけで削除が実行されてしまう危険がある
* GETは「データを取得するだけで、サーバー側の状態を変えない」という前提で使うもの。DELETEのようにデータを変更する処理には向かない

参考（公式）：OWASP Cheat Sheet Series「CSRF Prevention」の中でも、"Do not use GET requests for state changing operations." と明記されています。

[https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

</details>
{% endhint %}

---

### WHERE忘れ危険体感

Day2ではSQLインジェクションという「悪意ある人からの攻撃」を体感しました。今回は、**自分のミスだけで全データを壊せてしまう**危険を体感します。

{% hint style="danger" %}
これから行う操作は、必ず練習用DB（`gs_db_class3`）でのみ行ってください。終わったあとはデータを元に戻します（手順はStep5）。授業の最初にインポートしたSQLファイルをもう一度使うので、消さずに残しておいてください。
{% endhint %}

#### Step1. 危険なコードを試してみる

`update.php`のSQL作成ブロックを、一時的に以下のように書き換えてみましょう。

```php
// ※学習用の危険コード。WHEREを忘れています。実際のコードでは厳禁。
$stmt = $pdo->prepare('UPDATE gs_an_table SET name = :name');
$stmt->bindValue(':name', $name, PDO::PARAM_STR);
```

実行してみて、select.phpを開いてみましょう。

#### Step2. 何が起きた？

1件だけ更新するつもりが、**全件のnameが同じ値に書き換わっている**はずです。

同様に、`delete.php`側で以下を試すと、全件が削除されます（実行は講師のデモのみでもOK）。

```php
// ※学習用の危険コード。WHEREを忘れています。実際のコードでは厳禁。
$stmt = $pdo->prepare('DELETE FROM gs_an_table');
```

{% hint style="warning" %}
PHPはエラーを出しません。SQLとしては正しい文なので、「意図通りに全件処理された」だけです。
{% endhint %}

#### Step3. AIに聞いてみよう

以下について、AIに質問してみてください。

* 実務でこれをやってしまったら何が起きる？
* Day2のSQLインジェクションと、今回のWHERE忘れ。危険の種類はどう違う？
* どうすればこのミスを事前に防げそう？

{% hint style="success" %}
**【AI活用】WHERE忘れの危険性についてAIに聞いてみよう**

【サンプルプロンプト】
```
PHPの授業で、UPDATE/DELETE文のWHERE句を忘れると
全件が更新・削除されてしまう事故を体感しました。

【質問】
1. 実務でこれをやってしまったら何が起きますか？
2. 前回学んだSQLインジェクションと、今回のWHERE忘れ。危険の種類はどう違いますか？
3. どうすればこのミスを事前に防げますか？
```
{% endhint %}

#### Step4. AIの回答を要約してSlackに投稿してみよう

{% hint style="success" %}
**【AI活用】AIとのやり取りを共有メッセージに要約してもらう**

【サンプルプロンプト】
```
【コンテキスト】
PHPの授業で、UPDATE/DELETE文のWHERE句を忘れると何が起きるかを学びました。

【依頼】
先ほどのやり取りを、Slackに投稿する3行以内の共有メッセージにまとめてください。
初学者にも伝わる言葉で、結論を最初に書いてください。
```
{% endhint %}

まとめたメッセージを授業用のSlackチャンネルに投稿してください。投稿し終わったら、他の受講生の投稿にも目を通してみましょう。同じ質問でも、AIの回答やまとめ方に違いがあるはずです。

#### Step5. コードとデータを元に戻す

**1. コードを戻す**

`update.php` / `delete.php`を、必ず正しいWHERE句付きのコードに戻してください。

**2. データを戻す**

コードを直しても、書き換わった（消えた）データは元に戻りません。phpMyAdminでテーブルを作り直します。

1. 左側のメニューから`gs_db_class3`をクリック
2. `gs_an_table`の行にある「削除」をクリックして、テーブルごと削除する
3. `gs_db_class3`を選択した状態で「インポート」タブを開き、授業の最初に使ったSQLファイルをもう一度インポートする
4. `select.php`を開いて、データが元に戻っているか確認する

{% hint style="info" %}
テーブルを残したままインポートすると、「テーブルが既に存在します」というエラーになります。必ず先に`gs_an_table`を削除してください。
{% endhint %}

---

## コマ3：関数化・まとめ

よく使う処理は関数化するのが一般的です。 同じ処理を複数回書くのではなく関数化して再利用しましょう。

{% hint style="success" %}
**【AI活用】自分のコードをAIにリファクタリングさせよう**

insert.php・detail.php・update.php・delete.phpの「1. DB接続」ブロックは、すべて同じコードが書かれています。AIに重複を指摘・改善してもらいましょう。

【サンプルプロンプト】
```
【コンテキスト】
- PHPの授業でinsert.php, detail.php, update.php, delete.phpを作りました
- どのファイルにも同じようなDB接続処理・エラー処理・リダイレクト処理が書かれています

【依頼】
以下の4つは、insert.php・detail.php・update.php・delete.phpそれぞれの
「DB接続」〜「実行後の処理」部分です。重複しているコードを、
funcs.phpに関数としてまとめる提案をしてください。関数名と使い方も教えてください。

【insert.phpのDB接続〜実行後の処理】
（ここにinsert.phpの該当部分を貼る）

【detail.phpのDB接続〜実行後の処理】
（ここにdetail.phpの該当部分を貼る）

【update.phpのDB接続〜実行後の処理】
（ここにupdate.phpの該当部分を貼る）

【delete.phpのDB接続〜実行後の処理】
（ここにdelete.phpの該当部分を貼る）
```

貼り付け用に、自分の`insert.php`・`detail.php`・`update.php`・`delete.php`から該当部分をコピーしてきてください。自分のファイルの内容が下と多少違っていても問題ありません。

<details>

<summary>insert.phpの該当部分（参考）</summary>

```php
//1. POSTデータ取得
$name = $_POST['name'];
$email = $_POST['email'];
$age = $_POST['age'];
$content = $_POST['content'];

// 2. DB接続
try {
    $db_name = 'gs_db_class3';
    $db_id   = 'root';
    $db_pw   = '';
    $db_host = 'localhost';
    $pdo = new PDO('mysql:dbname=' . $db_name . ';charset=utf8mb4;host=' . $db_host, $db_id, $db_pw);
} catch (PDOException $e) {
    exit('DB Connection Error:' . $e->getMessage());
}

// 3．データ登録SQL作成
$stmt = $pdo->prepare('INSERT INTO gs_an_table(id, name, email, age, content, indate)
                        VALUES(NULL, :name, :email, :age, :content, now())');
$stmt->bindValue(':name', $name, PDO::PARAM_STR);
$stmt->bindValue(':email', $email, PDO::PARAM_STR);
$stmt->bindValue(':age', $age, PDO::PARAM_INT);
$stmt->bindValue(':content', $content, PDO::PARAM_STR);
try {
    $stmt->execute();
} catch (PDOException $e) {
    exit('SQLError:' . $e->getMessage());
}

// 4. 実行後の処理
header('Location: select.php');
exit();
```

</details>

<details>

<summary>detail.phpの該当部分（参考）</summary>

```php
$id = $_GET['id'];

// DB接続
try {
    $db_name = 'gs_db_class3';
    $db_id   = 'root';
    $db_pw   = '';
    $db_host = 'localhost';
    $pdo = new PDO('mysql:dbname=' . $db_name . ';charset=utf8mb4;host=' . $db_host, $db_id, $db_pw);
} catch (PDOException $e) {
    exit('DB Connection Error:' . $e->getMessage());
}

//3．データ登録SQL作成
$stmt = $pdo->prepare('SELECT * FROM gs_an_table WHERE id=:id;');
$stmt->bindValue(':id',$id,PDO::PARAM_INT);
try {
    $stmt->execute();
} catch (PDOException $e) {
    exit('SQLError:' . $e->getMessage());
}

//4．データ表示
$result = $stmt->fetch(PDO::FETCH_ASSOC);
```

</details>

<details>

<summary>update.phpの該当部分（参考）</summary>

```php
//1. POSTデータ取得
$name   = $_POST['name'];
$email  = $_POST['email'];
$age    = $_POST['age'];
$content = $_POST['content'];
$id = $_POST['id'];

//2. DB接続します
try {
    $db_name = 'gs_db_class3';
    $db_id   = 'root';
    $db_pw   = '';
    $db_host = 'localhost';
    $pdo = new PDO('mysql:dbname=' . $db_name . ';charset=utf8mb4;host=' . $db_host, $db_id, $db_pw);
} catch (PDOException $e) {
    exit('DB Connection Error:' . $e->getMessage());
}

//３．データ登録SQL作成
$stmt = $pdo->prepare( 'UPDATE gs_an_table SET name = :name, email = :email, age = :age, content = :content, indate = now() WHERE id = :id;' );
$stmt->bindValue(':name', $name, PDO::PARAM_STR);
$stmt->bindValue(':email', $email, PDO::PARAM_STR);
$stmt->bindValue(':age', $age, PDO::PARAM_INT);
$stmt->bindValue(':content', $content, PDO::PARAM_STR);
$stmt->bindValue(':id', $id, PDO::PARAM_INT);
try {
    $stmt->execute();
} catch (PDOException $e) {
    exit('SQLError:' . $e->getMessage());
}

//４．データ登録処理後
header('Location: select.php');
exit();
```

</details>

<details>

<summary>delete.phpの該当部分（参考）</summary>

```php
//1.対象のIDを取得
$id   = $_POST['id'];

//2.DB接続します
try {
    $db_name = 'gs_db_class3';
    $db_id   = 'root';
    $db_pw   = '';
    $db_host = 'localhost';
    $pdo = new PDO('mysql:dbname=' . $db_name . ';charset=utf8mb4;host=' . $db_host, $db_id, $db_pw);
} catch (PDOException $e) {
    exit('DB Connection Error:' . $e->getMessage());
}

//3.削除SQLを作成
$stmt = $pdo->prepare('DELETE FROM gs_an_table WHERE id = :id');
$stmt->bindValue(':id', $id, PDO::PARAM_INT);
try {
    $stmt->execute();
} catch (PDOException $e) {
    exit('SQLError:' . $e->getMessage());
}

//４．データ登録処理後
header('Location: select.php');
exit();
```

</details>

AIの提案と、下記の授業資料の関数名・設計を見比べてみましょう。「なぜこの3つの関数に分けるのか」を説明できるか確認してください。
{% endhint %}

1. funcs.phpにDB接続関数を作成する

※ 以下、順番に書き換えて動作を確認しましょう。

* `insert.php`
* `detail.php`
* `update.php`
* `delete.php`

```php
function db_conn()
{
    try {
        $db_name = 'gs_db_class3';
        $db_id   = 'root';
        $db_pw   = ''; // MAMPは'root'
        $db_host = 'localhost';
        $pdo = new PDO('mysql:dbname=' . $db_name . ';charset=utf8mb4;host=' . $db_host, $db_id, $db_pw);
        // return $pdo;を忘れないように。 
        return $pdo;
    } catch (PDOException $e) {
        exit('DB Connection Error:' . $e->getMessage());
    }
}
```

{% hint style="info" %}
`SET SQL_SAFE_UPDATES = 1`は、キー列を使ったWHEREが無い（＝全件が対象になる）UPDATE/DELETEをMySQL/MariaDB側でエラーにしてくれる設定です。
ここでdb_conn()に1行追加しておくだけで、insert.php・detail.php・update.php・delete.phpすべてに自動で効くようになります。

必要に応じて書き加えてください。
```php
$pdo = new PDO(...);
$pdo->exec('SET SQL_SAFE_UPDATES = 1');
// return $pdo;を忘れないように。 
return $pdo;
```
{% endhint %}

1. 利用箇所で、関数を呼び出す。

```php
// 関数を使いたいファイルの一番上に以下記入
<?php
require_once('funcs.php');
$pdo = db_conn();
```

{% hint style="info" %}
**require, require_once, include, include_once の違い**

* `require`：ファイルが読み込めない場合、致命的なエラーで処理が止まる
* `include`：ファイルが読み込めない場合、警告（warning）が出るだけで処理は続行される
* `require_once`：`require`と同じだが、同じファイルを2回以上読み込まないようにする
* `include_once`：`include`と同じだが、同じファイルを2回以上読み込まないようにする

**おすすめ**：`funcs.php`のような「絶対に必要で、1回だけ読み込めば十分」な共通ファイルには`require_once`を使うのが基本です。読み込みに失敗したら処理を止めたい（`require`の特性）かつ、複数のファイルからrequireされても二重読み込みされない（`_once`の特性）という、両方の利点を兼ね備えているためです。

参考：[require, require\_once, include, include\_once の違い](https://qiita.com/awesam86/items/3fa28e23c95ca74caddc)
{% endhint %}

### SQLエラー処理とリダイレクト処理を関数化

1. `funcs.php`にSQLエラー関数とリダイレクト処理を作成する

```php
//SQLエラー関数：sql_error($stmt)
function sql_error($stmt)
{
    $error = $stmt->errorInfo();
    exit('SQLError:' . print_r($error, true));
}

//リダイレクト関数: redirect($file_name)
function redirect($file_name)
{
    header('Location: ' . $file_name );
    exit();
}
```

1. 利用箇所で、関数を呼び出す。

```php
try {
    $stmt->execute();
} catch (PDOException $e) {
    sql_error($stmt);
}

redirect('index.php');
```

1. すでに`funcs.php`の中に、`h()`関数が用意されています。

データを出力表示している箇所を`h()`で囲ってあげましょう。

※ 以下、順番に書き換えて動作を確認しましょう。

* `select.php`
* `detail.php`

---

## 【課題】 ブックマークアプリ その２

1. まず、以下の通りDBとテーブルを作成

* DB名:自由 ※授業のDB名とかぶらないようにしてください。
* table名:自由

1. 授業でやったように、

* 登録画面
* 登録処理画面
* 登録内容確認画面

に加えて

* データ更新できるような画面
* データ削除ができるような画面 を作成してください。

前回の課題に更新・削除機能を追加して提出していただいてもいいですし、 新たに課題作成して頂いてもokです。

1. 課題を提出するときは、必ずsqlファイルも提出。 ファイルの用意の仕方は[ここを参照](https://gitlab.com/gs_hayato/gs-php-01/-/blob/master/%E3%81%9D%E3%81%AE%E4%BB%96/howToExportSql.md)

{% hint style="info" %}
AIをフル活用してOKです。ただし、生成されたコードの各部分が何をしているか説明できるようにしておいてください。
{% endhint %}

---

## プラスアルファ（早く終わった人向け）

### ① 削除前に確認画面を挟んでみる

今のdelete.phpは、ボタンを押した瞬間に即削除されます。実際のWebサービスでは「本当に削除しますか？」という確認画面を挟むことが多いです。AIに相談しながら実装してみましょう。

【サンプルプロンプト】
```
【コンテキスト】
- PHPの授業でdelete.phpを作りました。今はボタンを押すと即座に削除される仕組みです
- DBはMySQLで、接続にはPDOを使います

【依頼】
削除ボタンを押したら、いきなり削除するのではなく
「本当に削除しますか？」という確認画面を1枚挟みたいです。
どんな実装方法がありますか？初学者向けにいくつか案を教えてください。
```

出てきた案を実際に試してみて、どの方法が今の授業の構造（4ブロック構造）に一番合っているか考えてみましょう。

### ② SELECTの応用をAIと遊ぶ

「年齢が20歳以上の人だけ取得するSQL書いて」など、要件をAIに渡してSQL生成→phpMyAdminで実際に動かしてみよう。

```sql
-- ヒント：こんな形になるはず
SELECT * FROM gs_an_table WHERE age >= 20;
```

### ③ AIにコードレビューさせてみる

自分が書いたupdate.phpやdelete.phpをAIに渡して「このコードの改善点を教えて」と聞いてみよう。AIのレビューを読んで、採用するかどうか自分で判断してみてください。

### ④ 関数について理解を深める（作成方法・引数・戻り値）

コマ3で`db_conn()`・`sql_error()`・`redirect()`という3つの関数を作りました。ここで改めて「関数とは何か」をAIに聞いて整理してみましょう。

【サンプルプロンプト】
```
PHPの関数について、初学者向けに教えてください。

【質問】
1. 関数はどうやって作りますか？基本の書き方を教えてください
2. 「引数」とは何ですか？何のためにありますか？
3. 「戻り値（return）」とは何ですか？何のためにありますか？

【授業で作った関数の例】
function sql_error($stmt) {
    $error = $stmt->errorInfo();
    exit('SQLError:' . print_r($error, true));
}

function redirect($file_name) {
    header('Location: ' . $file_name);
    exit();
}
```

AIの説明を読んだら、`sql_error($stmt)`と`redirect($file_name)`を例に、以下を自分の言葉で説明できるか確認してみましょう。

* `$stmt`や`$file_name`が「引数」であること
* `db_conn()`だけが`return $pdo;`で「戻り値」を返していて、`sql_error()`や`redirect()`は返していないこと（`exit()`で処理が終わるため）

**発展：自分で新しい関数を作ってみる**

funcs.phpに、`h()`のような「引数を受け取り、戻り値を返す」関数を自分でもう1つ作ってみましょう。例えば、

```
PHPの授業で、年齢を受け取って「20歳未満」「20歳以上」を文字列で返す関数を
作りたいです。関数名の案と実装をいくつか教えてください。
```

のようにAIに相談し、実際にfuncs.phpに追加してselect.phpなどから呼び出してみてください。

### ⑤ バリデーション（受け取った内容のチェック）を入れてみる

今の`insert.php`や`update.php`は、`$_POST`で受け取った内容をチェックせずそのままSQLに使っています。実際のWebサービスでは「空で送られてきていないか」「ageが数字になっているか」など、受け取った内容を精査してからDBに保存するのが大切です。AIに相談しながら実装してみましょう。

【サンプルプロンプト】
```
【コンテキスト】
- PHPの授業でinsert.php（登録処理）を作りました
- $_POST['name']、$_POST['email']、$_POST['age']、$_POST['content']を
  そのままSQLの実行に使っています

【依頼】
DBに保存する前に、受け取った内容が正しいかチェック（バリデーション）を
入れたいです。
- 未入力の項目がないか
- ageが数字になっているか
などを確認する場合、どんな実装方法がありますか？初学者向けにいくつか案を教えてください。
```

出てきた案を試してみて、チェックに引っかかった場合にどう処理する（エラーメッセージを出す・登録処理を止める等）のが良いか、今の4ブロック構造に合わせて考えてみましょう。
