# 012\_gs\_php\_day2

## PHP授業 全5日間の概要

| Day | テーマ | 学ぶこと |
|---|---|---|
| Day1 | PHP基礎 | 変数・配列・関数・ループ、フォーム操作、ファイル保存 |
| **Day2** | **DB入門** | **DB・テーブルの概念、SQL（INSERT/SELECT）、PHPからDB操作（PDO）** |
| Day3 | CRUD | 詳細表示・更新（UPDATE）・削除（DELETE）、コードの関数化 |
| Day4 | ログイン機能 | セッション管理、権限による処理の分岐、パスワードのハッシュ化 |
| Day5 | DBリレーション | テーブルの設計・正規化、JOINで複数テーブルを扱う |

### 授業資料 <a href="#shou-ye-zi-liao" id="shou-ye-zi-liao"></a>

{% embed url="https://gitlab.com/gs_hayato/gs-php-01/-/blob/master/php02.zip" %}

リンク先の`php02.zip`からダウンロードしてください。

## 前回のおさらい

* 今までの学習はクライアントサイドの学習
  * HTML : どのような文字などを出すかを指示する
  * CSS : どのようなレイアウトにするかを指示する
  * JS : どのような動きをするかを指示する
* サーバーサイド
  * クライアントから情報を受け取り、その内容をもとに処理をする。

## 今回やること

* 前回フォームで受け取ったデータを txt に保存しましたが、今回は DB(= データベース)への保存ができるようにします。

## 本日のタイムライン

| コマ | テーマ | 内容 |
|---|---|---|
| コマ1（50分） | DBを知る・触る | DB概念 → phpMyAdmin操作 → SQL基礎 |
| コマ2（50分） | PHPとDBをつなぐ | PDO → SELECT表示 → XSS対策 |
| コマ3（50分） | セキュリティ体感・まとめ | SQLインジェクション体感 → 宿題説明 |

### AIに渡すコンテキスト定型文

AI に質問する前に、毎回以下をチャットに貼り付けてください。これを渡すことで、授業の内容に合ったコードを生成してくれます。

```
【このAIセッションのコンテキスト】
- PHPの授業でXAMPPを使っています
- フレームワークは使わず、素のPHPで書きます
- DBはMySQLで、接続にはPDOを使います（mysql_*やmysqliは使わないでください）
- 接続情報: host=localhost、DB名=gs_db_class、charset=utf8mb4、ユーザー=root、パスワード=空文字（XAMPPの初期設定）
- テーブル: gs_an_table
- カラム: id(PK, AutoIncrement), name(varchar64), email(varchar128), content(text), date(datetime)
- SQLは必ずプレースホルダ＋bindValueで書いてください
- コードはシンプルに。初学者向けで、変数名もわかりやすく
```

---

## コマ1：DBを知る・触る

### データベース？？？

#### (※ここでは、 リレーショナルデータベースのことをデータベースとします)

* 情報を記録するもの。
  * DB と
  * テーブルで構成される。
  * その中に、表形式で記録していく。

#### 今後、データベースを DB と略して表記します

スプレッドシートでいうと、

* ファイルそのもの(XXXX.xlsx)が`DB`
* シートが`テーブル`

のイメージ。

![エクセルで言うところのファイルがDB](<../.gitbook/assets/スクリーンショット 2022-01-16 11.19.57.png>)

![](<../.gitbook/assets/スクリーンショット 2022-01-16 12.18.33.png>)

{% hint style="success" %}
**【AI活用】DBとテーブルについてAIに聞いてみよう**

出てきた回答を全体で共有します。

【サンプルプロンプト】
```
PHPの授業でデータベースを学び始めました。初学者向けにわかりやすく教えてください。

【質問】
DBとテーブルの違いを教えてください。スプレッドシート（Excelなど）に例えて簡潔に説明してください。
```
{% endhint %}

スプレッドシートだと、画面見ながら操作できる DB は **通常 CLI（コマンドラインインターフェース） = 黒い画面に文字で操作します**

それだととっつきにくいので、GUI で操作できる`phpMyAdmin`というソフトを利用する。

{% hint style="info" %}
`phpMyAdmin` = DB ではありません。 DB 操作をする際に、便利に操作するためのソフトが`phpMyAdmin`です
{% endhint %}

{% hint style="info" %}
ちなみに、リレーショナルDBの**リレーションという言葉**は、数学で「二次元表」を表す単語らしいよ
{% endhint %}

### XAMPPの全体構成

<figure><img src="../.gitbook/assets/Editor _ Mermaid Chart-2025-06-27-183653.png" alt=""><figcaption></figcaption></figure>

#### データの流れ

1. **① HTTPリクエスト** - ユーザーがフォーム送信
2. **② SQL文でやり取り** - PHPがMySQLと連携してデータを操作
3. **③ HTMLレスポンス** - 処理結果をユーザーに表示

{% hint style="info" %}
📝 **DBサーバーへのアクセス方法**

MySQLデータベースサーバーには、以下の方法でアクセスできます：

* **PHP経由** : Webアプリケーションとしてデータを操作
* **phpMyAdmin経由** : ブラウザでGUI操作
* **CLI経由** : コマンドラインで直接操作（授業ではやりません）
{% endhint %}

## phpMyAdmin

操作

1. `XAMPP`を起動。
2. chrome にて、`localhost`へ接続。
3. 画面 header メニューの`phpMyAdmin`をクリック

<figure><img src="../.gitbook/assets/スクリーンショット 2024-12-14 13.38.12.png" alt=""><figcaption></figcaption></figure>

ブラウザの URL からは、多分 `http://localhost/phpmyadmin/`で行ける。

## 📊 データベースアクセス方法

```mermaid
flowchart LR
    user["👤 USER"] -- 上級者向け --> cli["⌨️ CLI<br>コマンドライン"]
    user -- 初心者向け --> pma["🖱️ phpMyAdmin<br>GUI操作"]
    cli --> db[("🗄️ DATABASE<br>MySQL")]
    pma --> db
```

## DB 作成

### 新規 DB 作成

1. 左メニューから\[新規作成]
2. DB名は **`gs_db_class`**
3. 照合順序&#x306F;**`utf8mb4_general_ci`** (ディフォルトのまま)
4. 作成クリック。
5. 特にエラーの文言が出なければ ok

<figure><img src="../.gitbook/assets/DB作成.png" alt=""><figcaption></figcaption></figure>

<details>

<summary>utf8mb4_general_ci ってなに？</summary>

**照合順序**とは、文字を「比べる・並べ替える」ときのルールのことです。`WHERE`で検索するときや、`ORDER BY`で並べ替えるときに使われます。

`utf8mb4_general_ci` は3つに分けて読めます。

| 部分 | 意味 |
|---|---|
| `utf8mb4` | 文字コード。日本語も絵文字も保存できる |
| `general` | 比べ方のルールの種類（シンプルで速い） |
| `ci` | Case Insensitive = 大文字と小文字を区別しない |

たとえば `WHERE email = 'TEST@test.jp'` で検索すると、`test@test.jp` のデータもヒットします。

**PHPから接続するときも `utf8mb4` を指定する**

この後PHPからDBに接続するときは、`charset=utf8mb4` と書きます。

```php
$pdo = new PDO('mysql:dbname=gs_db_class;charset=utf8mb4;host=localhost', 'root', '');
```

`charset=utf8` と書くと、古い形式（`utf8mb3`）で接続されます。`utf8mb3` は絵文字を扱えないので、DBが `utf8mb4` でも、絵文字を登録しようとするとエラーになります。

</details>

### 新規テーブル作成

1. テーブル名：**`gs_an_table`**
2. カラム数：5

### カラムを作成

{% hint style="info" %}
以下の例のように、カラム名にはアルファベットを利用してください。
{% endhint %}

```
`id`:    int(12) AUTO_INCREMENT PRIMARY KEY
`name`:  varchar(64)
`email`:  varchar(128)
`content`: text
`date`: datetime
```

記入したら保存

![](<../.gitbook/assets/スクリーンショット 2022-01-16 11.37.20.png>)

<details>

<summary>varcharとtextの違い</summary>

| | varchar | text |
|---|---|---|
| 文字数の目安 | 〜255文字程度 | それ以上・上限が読めない |
| 入力欄でいうと | `<input type="text">`（1行） | `<textarea>`（複数行） |
| 使用例 | 名前・メール・タイトル | 本文・コメント・説明文 |
| 検索・並べ替え | 向いている | あまり向いていない |

**判断の目安：「上限が決まっているか？」**

* 上限が決まっている → `varchar`（例：名前は64文字以内、メールは128文字以内）
* 上限が不明・長くなりうる → `text`（例：お問い合わせ本文、ブログ記事）
* 迷ったら → 1行の入力欄なら `varchar(255)`、複数行の入力欄なら `text`

今回のテーブルも `name: varchar(64)`、`content: text` とこの考え方で使い分けています。

</details>

{% hint style="info" %}
【プライマリキー】 データを一意に識別するために使われるカラム。 例えば、データの中から、名前が「田中」を抽出した場合他の人と被る可能性がある。 連番 ID であれば、他のデータと被らない。 ※データは必ず入力しなければならない。(NULL)にはならない。
{% endhint %}

{% hint style="info" %}
【オートインクリメント】

連続した数値を自動で入れてくれる。
{% endhint %}

{% hint style="info" %}
【NULL】 データを保存する時、空白にしていいかどうか。 NULL でも ok = `Nullable`にしていい場合は、チェック入れる。 Nullable の場合、データが空白でも保存可能。 そうでない場合は、保存時にエラーが出る。
{% endhint %}

### SQL

エクセルに記入する場合は画面見ながら操作。 DB に登録や編集削除等する場合`SQL`という言語を利用します。

この章ではデータに対して

* 登録 : `INSERT`
* 取得表示 : `SELECT` の処理を行います。

### INSERT

データを記録する際に用いる。

基本的な書き方は `INSERT INTO テーブル名(カラム1,カラム2,カラム3・・・) VALUES (値1,値2,値3・・・);`

* 基本的に大文字(小文字でも動作しますが慣習的に。)
* 基本的に行の最後は`;`をつけてあげてください。(なくても動いてくれること多々あり。)

{% hint style="success" %}
**【AI活用】INSERT文をAIで生成してみよう**

生成されたSQL文を読んで、書き方を理解しましょう。

【サンプルプロンプト】
```
【コンテキスト】
- MySQLを使っています
- DB名: gs_db_class、テーブル: gs_an_table
- カラム: id(PK, AutoIncrement), name(varchar64), email(varchar128), content(text), date(datetime)

【依頼】
gs_an_tableに1件データを登録するINSERT文を書いてください。
idはNULL、dateはnow()を使ってください。
```
{% endhint %}

例文

```sql
INSERT INTO
    gs_an_table(id, name, email, content, date)
VALUES
    (NULL, '福島はやと', 'test@test.jp', '内容', now());
```

{% hint style="info" %}
SQL は１行で書いてあげてもいいが、右に長くなるので改行してあげると見やすい。 `;`までが１つの文章なので、改行したまま実行可能
{% endhint %}

{% hint style="info" %}
`INSERT`文はもう少し省略して書くことができます。どうやって書くかは、君の目で確かめてくれ！
{% endhint %}

{% hint style="success" %}
**名前やメルアドを変えて 3 つ以上登録してください**
{% endhint %}

### SELECT

データを取得表示する際に用いる。

1. 書式 `SELECT 表示するカラム FROM テーブル名;`
2. データ取得の基本バリエーション

```sql
SELECT * FROM gs_an_table; --全カラム指定取得
SELECT name FROM gs_an_table; --単一カラム指定取得
SELECT name,email FROM gs_an_table; --複数カラム指定取得
SELECT * FROM gs_an_table WHERE name='テスト太郎'; --WHEREを使った特定データの取得
```

1. 条件付き検索取得

```sql
--演算子を使った検索
SELECT * FROM テーブル名 WHERE id = 1;
SELECT * FROM テーブル名 WHERE id >= 3;

--AND,ORで検索条件を複数指定
SELECT * FROM テーブル名 WHERE id = 1 OR id = 2;
SELECT * FROM テーブル名 WHERE id = 1 AND id = 2; --両方を同時に満たすデータはないので0件になる

--曖昧検索
SELECT * FROM テーブル名 WHERE date LIKE '2021-06%';
SELECT * FROM テーブル名 WHERE email LIKE '%@gmail.com';
SELECT * FROM テーブル名 WHERE email LIKE '%@%';
```

1. ソート取得と制限取得

```sql
--ソート
SELECT * FROM テーブル名 ORDER BY ソート対象カラム ソートルール;
SELECT * FROM テーブル名 ORDER BY id DESC; --降順
SELECT * FROM テーブル名 ORDER BY id ASC; --昇順
--取得数制限
書式：SELECT * FROM テーブル名 LIMIT ***;

SELECT * FROM テーブル名 LIMIT 5; --最大5件取得
SELECT * FROM テーブル名 LIMIT 3,5; --4番目のデータから最大5件取得(0始まりであるので注意)
```

---

## コマ2：PHPとDBをつなぐ

## PHP から MySQL を操作

DB というものと、DB を操作するための`SQL`を学びました。 次に PHP 内で、`SQL`を書いて`MySQL`を操作していきます。

```mermaid
flowchart LR
    php["🌐 PHP（Apache）<br>insert.php / select.php"] -- "📤 SQL文を送る<br>INSERT・SELECT" --> db[("🗄️ DATABASE<br>MySQL")]
    db -- "📥 結果が返ってくる<br>取得データ・成功/失敗" --> php
```

### form を作成

`index.php`の form を修正する。

```
method：POST
action：insert.php
```

### DBを操作するときの4ブロック

DBに関わる処理は毎回この4ブロックで書きます。この構造はDay5まで変わりません。

| ブロック | 役割 |
|---|---|
| 1. DB接続 | MySQLにつなぐ |
| 2. SQL作成 | 何をするかSQLで書く |
| 3. 実行 | SQLを実行する |
| 4. 実行後の処理 | 成功・失敗に応じた処理 |

### 受け取り/登録処理を作成(INSERT)

{% hint style="success" %}
**【AI活用】スケルトンをAIに渡して穴埋めしてもらおう**

以下のスケルトン（骨組み）をAIに渡して、`/* */`の部分を埋めてもらいましょう。スケルトンは配布ファイルの`insert.php`と同じ中身なので、`insert.php`の中身をそのまま貼ってもOKです。

【サンプルプロンプト】
```
【コンテキスト】
- PHPの授業でXAMPPを使っています
- フレームワークは使わず、素のPHPで書きます
- DBはMySQLで、接続にはPDOを使います（mysql_*やmysqliは使わないでください）
- 接続情報: host=localhost、DB名=gs_db_class、charset=utf8mb4、ユーザー=root、パスワード=空文字（XAMPPの初期設定）
- テーブル: gs_an_table
- カラム: id(PK, AutoIncrement), name(varchar64), email(varchar128), content(text), date(datetime)
- SQLは必ずプレースホルダ＋bindValueで書いてください
- コードはシンプルに。初学者向けで、変数名もわかりやすく

【依頼】
以下のスケルトンの /* */ 部分を埋めてください。構造とコメントは変えないでください。
INSERT文では、idはNULL、dateはNOW()にしてください。

<?php
// POSTデータ取得
$name = $_POST['name'];
/* emailとcontentも同じように書く */

// 1. DB接続
try {
    $pdo = new PDO(/* 接続情報 */);
} catch (PDOException $e) {
    exit('DBConnectError:' . $e->getMessage());
}

// 2. SQL作成
$stmt = $pdo->prepare('/* INSERT文 */');
/* bindValueを3行 */

// 3. 実行
$status = $stmt->execute();

// 4. 実行後の処理
if ($status === false) {
    $error = $stmt->errorInfo();
    exit('ErrorMessage:' . print_r($error, true));
} else {
    header('Location: index.php');
}
```
{% endhint %}

`insert.php`の完成形（AIの出力と見比べてみよう）

```php
<?php
// POSTデータ取得
$name = $_POST['name'];
$email = $_POST['email'];
$content = $_POST['content'];

// 1. DB接続
try {
    //Password注意。MAMP='root'　XAMPP=''
    $pdo = new PDO('mysql:dbname=gs_db_class; charset=utf8mb4; host=localhost', 'root', '');
} catch (PDOException $e) {
    // 開発環境：学習用に詳細なエラー情報を表示
    // 本番環境：詳細情報は非表示にしてログに記録するようにしてください。
    exit('DBConnectError:' . $e->getMessage());
}

// 2. SQL作成
$stmt = $pdo->prepare('INSERT INTO gs_an_table(id, name, email, content, date)
                        VALUES(NULL, :name, :email, :content, now())');

//Integer（数値の場合 PDO::PARAM_INT)
//String（文字列の場合 PDO::PARAM_STR)
$stmt->bindValue(':name', $name, PDO::PARAM_STR);
$stmt->bindValue(':email', $email, PDO::PARAM_STR);
$stmt->bindValue(':content', $content, PDO::PARAM_STR);

// 3. 実行
$status = $stmt->execute();

// 4. 実行後の処理
if ($status === false) {
    $error = $stmt->errorInfo();
    exit('ErrorMessage:' . print_r($error, true));
} else {
    header('Location: index.php');
}
```

### insert.phpを4ブロックで読み解く

完成形のコードを、4ブロックに沿って見ていきます。

#### 1. DB接続

**PDOとは**

PDO（PHP Data Objects）は、PHPでデータベースを操作するための仕組みです。`new PDO(...)` で、MySQLに接続します。

**PDOの利点：**

* 複数のデータベース（MySQL、PostgreSQL等）を同じ方法で操作できる
* セキュリティが高い（プレースホルダが使える）
* エラーハンドリングがしやすい

{% hint style="info" %}
**try-catch**

まず try の中身を処理します。

もしエラー(例外)が起きたら、`catch`の中身が実行されます。ここでは、DBに接続できなかったときにエラーメッセージを表示して処理を止めています。
{% endhint %}

{% hint style="warning" %}
本番環境での注意点 開発・学習段階では詳細なエラー情報を表示していますが、本番環境では $e->getMessage() を直接表示せず、 ログファイルに記録して、ユーザーには一般的なエラーメッセージを表示するようにしてください。
{% endhint %}

#### 2. SQL作成

**prepare文とは**

prepare = 事前にSQL文を準備することです。値が入る場所を `:name` などの「プレースホルダ」にしておき、後から `bindValue` で値を入れます。

* セキュリティ向上（SQLインジェクション対策）
* 同じSQL文を何度も実行する場合のパフォーマンス向上

```php
$stmt = $pdo->prepare('INSERT INTO gs_an_table(id, name, email, content, date)
                        VALUES(NULL, :name, :email, :content, now())');
```

{% hint style="info" %}
**bindValueとプレースホルダについて**

`:name` `:email` `:content` のことをプレースホルダと呼びます。SQLインジェクション攻撃を防ぐための重要な仕組みです。詳しくはコマ3で体感します。
{% endhint %}

#### 3. 実行

`$stmt->execute()` で、準備したSQL文（`bindValue`で値を入れたもの）をDBに送って実行します。実行結果（成功・失敗）が `$status` に入ります。

{% hint style="info" %}
**「成功・失敗」の意味**

* **成功（`true`）**：DBがエラーなく処理を終えた。対象の行がない `UPDATE` / `DELETE` でも `true` になります
* **失敗（`false`）**：NOT NULL・UNIQUE などの制約違反、SQLの書き間違い、DB接続切れなど

実際に何件処理されたかは `$stmt->rowCount()` で確認できます。
{% endhint %}

#### 4. 実行後の処理

`$status` が `false`（失敗）なら、エラー内容を表示して処理を止めます。成功したら `header('Location: index.php')` で登録画面に戻ります。

{% hint style="info" %}
`if (!$status)` と書くこともできますが、この授業では意味がはっきりする `=== false` で統一します。
{% endhint %}

{% hint style="warning" %}
**PHP 8以降の注意**

PHP 8以降は、`execute()` が失敗すると `false` を返す前に例外（`PDOException`）が発生し、その場で処理が止まります（`Fatal error: Uncaught PDOException ...` と表示されます）。そのため、この授業のコードでは `if ($status === false)` の中に入ることは基本的にありません。この `if` は保険として書いていると考えてください。
{% endhint %}

***

### データの取得と表示(SELECT)

{% hint style="success" %}
**【AI活用】select.phpの雛形もAIで生成してみよう**

【サンプルプロンプト】
```
【コンテキスト】
- PHPの授業でXAMPPを使っています
- フレームワークは使わず、素のPHPで書きます
- DBはMySQLで、接続にはPDOを使います（mysql_*やmysqliは使わないでください）
- 接続情報: host=localhost、DB名=gs_db_class、charset=utf8mb4、ユーザー=root、パスワード=空文字（XAMPPの初期設定）
- テーブル: gs_an_table
- カラム: id(PK, AutoIncrement), name(varchar64), email(varchar128), content(text), date(datetime)
- SQLは必ずプレースホルダ＋bindValueで書いてください
- コードはシンプルに。初学者向けで、変数名もわかりやすく

【依頼】
gs_an_tableの全件データを取得して、date・name・content・emailを<p>タグで表示するPHPファイル（select.php）の、PHP部分（?>まで）だけを書いてください。
- HTML部分は配布ファイルのものを使うので不要です
- 表示用のHTMLは変数 $view に文字列として貯めてください
- 「// 1. DB接続」「// 2. SQL作成」「// 3. 実行」「// 4. 実行後の処理」の4つのコメントで区切ってください
- htmlspecialchars や h() 関数は使わないでください（この後別途対応します）
```
{% endhint %}

#### `select.php` - 1

AIの出力を、配布ファイルの`select.php`の先頭（`<?php` 〜 `?>`）に貼り付けてください。下が完成形です（AIの出力と見比べてみよう）。

```php
<?php

// 1. DB接続
try {
    //Password注意。MAMP='root'　XAMPP=''
    $pdo = new PDO('mysql:dbname=gs_db_class;charset=utf8mb4;host=localhost', 'root', '');
} catch (PDOException $e) {
    exit('DBConnectError:' . $e->getMessage());
}

// 2. SQL作成
$stmt = $pdo->prepare('SELECT * FROM gs_an_table');

// 3. 実行
$status = $stmt->execute();

// 4. 実行後の処理
$view = '';
if ($status === false) {
    $error = $stmt->errorInfo();
    exit('ErrorQuery:' . print_r($error, true));
} else {
    // FETCH_ASSOC = http://php.net/manual/ja/pdostatement.fetch.php
    while ($result = $stmt->fetch(PDO::FETCH_ASSOC)) {
        $view .= '<p>';
        $view .= $result['date'] . ':' . $result['name'] . ' ' . $result['content'] . ' ' . $result['email'];
        $view .= '</p>';
    }
}
?>
```

{% hint style="info" %}
**var_dumpで中身を確認してみよう**

うまく表示されないときや、何が入っているか知りたいときは、`var_dump()`で中身を確認できます。確認が終わったら消してください。

**① 1行分のデータ（`$result`）を見る**

whileの中に1行足すと、DBから取り出した1行分のデータが表示されます。

```php
while ($result = $stmt->fetch(PDO::FETCH_ASSOC)) {
    var_dump($result); // ← 確認用
    $view .= '<p>';
```

```
array(5) {
  ["id"]=>
  int(1)
  ["name"]=>
  string(15) "福島はやと"
  ...
```

`["name"]` のように、**カラム名がキーの連想配列**になっていることがわかります。だから `$result['name']` で取り出せます。

**② 最終的な`$view`を見る**

`?>` の直前に1行足すと、`$view`に貯まった文字列が表示されます。

```php
var_dump($view); // ← 確認用
?>
```

`<p>`タグはブラウザがHTMLとして解釈してしまうので、画面上ではタグが見えません。タグも含めて確認したいときは、右クリック →「ページのソースを表示」で見てみよう。
{% endhint %}

#### `select.php` - 2

配布ファイルにすでに入っている表示部分です（書き換え不要）。`$view` が空なら「まだデータがありません」、データがあれば `$view` の中身を表示します。

```php
<div class="data-container">
    <?php if(empty($view)): ?>
        <!-- もし $view データがない場合の表示 -->
        <div class="empty-state">
            <div class="empty-icon">
                <i class="fas fa-inbox"></i>
            </div>
            <p>まだデータがありません</p>
            <p style="margin-top: 0.5rem; font-size: 0.9rem; color: #999;">
                最初のアンケートを投稿してみましょう！
            </p>
        </div>
    <?php else: ?>
        <!-- もし $view データが存在する場合 -->
        <?= $view ?>
    <?php endif; ?>
</div>
```

<details>

<summary>なんでwhileを使うんだろう？</summary>

SQLのSELECT結果は複数行になることがある。データが何件あるかわからないので、「データがある限り1行ずつ取り出す」whileが適している。Day1で使ったforeachと同じ発想。

</details>

### セキュリティ対策 XSS -1の前に：攻撃を体験してみよう

今のselect.phpはエスケープ処理をしていない脆弱な状態です。実際に攻撃してみましょう。

{% hint style="success" %}
**【AI活用】このselect.phpを攻撃してみよう**

【サンプルプロンプト】
```
PHPの授業でXSSを学んでいます。
エスケープ処理をしていないフォームで、XSSの仕組みを理解するために、
動作確認できる簡単なscriptタグの入力例を教えてください。
どのページのどこにどんな内容を書けばいいですか？
```
{% endhint %}

{% hint style="warning" %}
AIが教えてくれた入力値をフォームに入力して、実際に動作を確認してみましょう。何が起きましたか？

AIに弾かれた場合は、以下を手で入力してみよう。
- ページ：index.phpのフォーム
- フィールド：contentなど（どこでも可）
- 入力値：`<script>alert('XSS')</script>`
- 確認：select.phpを開いてダイアログが出れば成功
{% endhint %}

### セキュリティ対策 XSS -1

`select.php`に`funcs.php`を読み込んで作成した関数を使う

```php
<?php
//select.phpの一番上に1行追記
require_once('funcs.php');
```

### セキュリティ対策 XSS - 2

\`funcs.php\`

```php
<?php
//共通に使う関数を記述
//XSS対応（ echoする場所で使用！それ以外はNG ）
function h($str)
{
    return htmlspecialchars($str, ENT_QUOTES, 'UTF-8');
}
```

`select.php` の `$result`を出力する部分に`XSS対策`をする。

```php
while ($result = $stmt->fetch(PDO::FETCH_ASSOC)) {
    $view .= '<p>';
    // dateはユーザーの入力ではない（NOW()で入れた値）が、h()を付けておく
    // 「画面に出すものは全部h()」と決めておけば、つけ忘れを防げる
    $view .= h($result['date']) . ' : ' . h($result['name']) . ' ' . h($result['content']) . ' ' . h($result['email']);
    $view .= '</p>';
}
```

---

## コマ3：セキュリティ体感・まとめ

### SQLインジェクション体感

#### Step1. insert.phpを脆弱な状態に書き換える

insert.phpの「2. SQL作成」ブロックをこう書き換えてみよう。

```php
// ※学習用の脆弱コード。実際のコードでは厳禁。
$sql = "INSERT INTO gs_an_table (id, name, email, content, date) VALUES (NULL, '$name', '$email', '$content', NOW())";
$pdo->query($sql);
```

{% hint style="warning" %}
`bindValue`の3行と`$stmt->execute()`、`$status`を使った処理は削除してください。
{% endhint %}

#### Step2. `'` を入れて送信してみる

フォームのお名前欄に以下を入力して送信してみよう。

```
O'Reilly
```

#### Step3. 何が起きた？

エラー画面が出たはずです（`You have an error in your SQL syntax` = SQLの文法がおかしい）。

PHPが組み立てたSQLはこうなっています。

```sql
INSERT INTO gs_an_table (id, name, email, content, date) VALUES (NULL, 'O'Reilly', 'test@test.jp', '内容', NOW())
```

`'O'` の時点で文字列が閉じてしまい、その後ろの `Reilly'` はSQLとして意味不明な文字になりました。

つまり、**入力した文字によって、SQLの構造そのものが壊されてしまった**ということです。

{% hint style="danger" %}
入力値をそのままSQLに埋め込むと、ユーザーが入力した文字でSQLの構造を変えられてしまいます。

今回は `'` を1つ入れただけでエラーになりましたが、悪意のある人が入力を工夫すると、データを盗み見たり、消したりするSQLに書き換えられてしまいます。これを**SQLインジェクション**と言います。
{% endhint %}

#### Step4. insert.phpを元に戻す

体感が終わったら、insert.phpを必ず元の安全なコードに戻してください。

---

#### なぜbindValueで防げるのか

**Before（脆弱）**
```php
// ※学習用の脆弱コード。実際のコードでは厳禁。
$sql = "INSERT INTO gs_an_table (id, name, email, content, date) VALUES (NULL, '$name', '$email', '$content', NOW())";
$pdo->query($sql);
```

**After（今日書いたコード）**
```php
// 2. SQL作成
$stmt = $pdo->prepare('INSERT INTO gs_an_table (id, name, email, content, date) VALUES (NULL, :name, :email, :content, NOW())');
$stmt->bindValue(':name',    $name,    PDO::PARAM_STR);
$stmt->bindValue(':email',   $email,   PDO::PARAM_STR);
$stmt->bindValue(':content', $content, PDO::PARAM_STR);
```

bindValueを使うと入力値は「単なるデータ」として扱われ、SQLの構造を壊せない。

{% hint style="info" %}
SQLインジェクションでログインを突破される例は、[sqlインジェクション確認](../sql_injection.md) のページで詳しく紹介しています。興味がある人は見てみよう。
{% endhint %}

***

### 宿題

#### 【課題】 ブックマークアプリ

1. まず、以下の通り DB とテーブルを作成

* DB 名:自由
* table 名:`gs_bm_table`
* カラム名
  * ※ カラム名は下記を参照して英語にしてください。例:書籍名は book とか、name とか。
  * ユニーク値 (int 12 , PRIMARY, AutoIncrement)
  * 書籍名 (varchar 64)
  * 書籍 URL (text)
  * 書籍コメント(text)
  * 登録日時 (datetime)

1. 授業でやったように、

* 登録画面
* 登録処理画面
* 登録内容確認画面

を作成してください。

1. 課題を提出するときは、必ず sql ファイルも提出。 ファイルの用意の仕方は[ここを参照](https://gitlab.com/gs_hayato/gs-php-01/-/blob/master/%E3%81%9D%E3%81%AE%E4%BB%96/howToExportSql.md)

{% hint style="info" %}
AIをフル活用してOKです。ただし、生成されたコードの各部分が何をしているか説明できるようにしておいてください。
{% endhint %}

---

## プラスアルファ（早く終わった人向け）

### ① h()の効果を確認する

本編でXSS攻撃を体験した。今度は`h()`が正しく防いでいるか自分で確認してみよう。

1. `<script>alert('XSS')</script>` をフォームから投稿
2. select.phpを開いてアラートが**出ない**ことを確認
3. `select.php`の`h()`を一時的に外して同じデータを投稿
4. アラートが**出る**ことを確認（攻撃成功）
5. `h()`を戻して防げることを再確認

### ② SELECTの応用をAIと遊ぶ

「登録日時の新しい順に3件だけ取得するSQL書いて」など、要件をAIに渡してSQL生成→phpMyAdminで実際に動かしてみよう。

```sql
-- ヒント：こんな形になるはず
SELECT * FROM gs_an_table ORDER BY date DESC LIMIT 3;
```

### ③ AIにコードレビューさせてみる

自分が書いたinsert.phpをAIに渡して「このコードの改善点を教えて」と聞いてみよう。AIのレビューを読んで、採用するかどうか自分で判断してみてください。

### ④ insert.phpのSQL文とbindValueを自分で書き直す

insert.phpの以下の2箇所を削除して、自分で書き直してみよう。書き終わったら、フォームから登録して動くか確認してください。

1. `prepare()`の中のSQL文（phpMyAdminで書いたINSERT文を思い出して）
2. `bindValue`の3行（Day3以降も毎回出てくるパターン）

```php
// 2. SQL作成
$stmt = $pdo->prepare('← ここを自分で書く');
$stmt->bindValue(':name', $name, PDO::PARAM_STR);    // ← この3行も自分で書く
$stmt->bindValue(':email', $email, PDO::PARAM_STR);
$stmt->bindValue(':content', $content, PDO::PARAM_STR);
```
