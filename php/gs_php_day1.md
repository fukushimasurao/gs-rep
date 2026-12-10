---
description: php 第１日目
---

# 011\_gs\_php\_day1

## PHP授業 全5日間の概要

| Day      | テーマ       | 学ぶこと                                         |
| -------- | --------- | -------------------------------------------- |
| **Day1** | **PHP基礎** | **変数・配列・関数・ループ、フォーム操作、ファイル保存**               |
| Day2     | DB入門      | DB・テーブルの概念、SQL（INSERT/SELECT）、PHPからDB操作（PDO） |
| Day3     | CRUD      | 詳細表示・更新（UPDATE）・削除（DELETE）、コードの関数化           |
| Day4     | ログイン機能    | セッション管理、権限による処理の分岐、パスワードのハッシュ化               |
| Day5     | DBリレーション  | テーブルの設計・正規化、JOINで複数テーブルを扱う                   |

### 授業資料 <a href="#shou-ye-zi-liao" id="shou-ye-zi-liao"></a>

[WEBについて超概略](https://fukushimasurao.github.io/client-server-presentation/)

{% embed url="https://designed-to-scale.vercel.app/#/request-lifecycle/1" %}

[https://gitlab.com/gs\_hayato/gs-php-01/-/blob/master/php01.zip](https://gitlab.com/gs_hayato/gs-php-01/-/blob/master/php01.zip)

![](<../.gitbook/assets/スクリーンショット 2022-01-09 2.30.21.png>)

## Gs の PHP 授業でのお願い

授業ごとに ZIP 化した配布資料を共有します。

解凍したファイルは、必ず**htdocs/gs\_code**に格納してください。

※gs\_code フォルダがなければ、作成してください。

{% hint style="danger" %}
Mac を利用されている人は、data/data.txt ファイルの書き込み権限を変更してください。（コマ3で使います）

参考 [https://support.apple.com/ja-jp/guide/mac-help/mchlp1203/mac](https://support.apple.com/ja-jp/guide/mac-help/mchlp1203/mac)
{% endhint %}

## これまでの学習

* HTML : どのような文字などを出すかを指示する
* CSS : どのようなレイアウトにするかを指示する
* JS : どのような動きをするかを指示する

ここまでは、すべて**ブラウザ（クライアント）の中**で動くものでした。

## 今回やること

* **サーバー**で動く言語、PHPに入門します
* JSとの違いを見つけながら、基本の文法を押さえます
* フォームから送られたデータを受け取り、テキストファイルに保存して表示します

{% hint style="info" %}
**この授業の進め方**

この授業は、聞くだけではなく「**予想する → Slackに書く → 動かして確かめる**」を繰り返します。

少ししんどく感じるかもしれませんが、聞くだけの授業より身につくことがわかっています。

また、**エラーは普通です**。プロでも毎日出ます。エラーが出たら、それは進んでいる証拠です。
{% endhint %}

## 本日のタイムライン

| コマ       | テーマ         | 内容                                            |
| -------- | ----------- | --------------------------------------------- |
| コマ1（50分） | PHPの基本      | 環境確認 → PHPはサーバーで動く → JSとの違い探し（余裕がある人は、おみくじ改造） |
| コマ2（50分） | フォームとXSS    | GET / POST → XSS攻撃を体験 → `h()`で対策              |
| コマ3（50分） | ファイル保存・課題説明 | ファイル書き込み・読み込み → フォームとつなぐ → `explode` → 課題説明   |

### AIに渡すコンテキスト定型文

AI に質問する前に、毎回以下をチャットに貼り付けてください。これを渡すことで、授業の内容に合った回答をしてくれます。

```
【このAIセッションのコンテキスト】
- PHPの授業でXAMPPを使っています（今日が初回）
- フレームワークは使わず、素のPHPで書きます
- DBはまだ使いません。データはテキストファイル（data/data.txt）に保存します
- コードはシンプルに。初学者向けで、変数名もわかりやすく
- 文字列はシングルクオーテーションで統一してください
- JavaScriptは学習済みなので、JSとの違いがあれば教えてください
- 私が渡したコードの翻訳や説明はOKです。ただし課題の答えになるコードは丸ごと書かず、ヒントや考え方から教えてください
```

***

## コマ1：PHPの基本（JSとの違い探し）

### ★ _gs\_code/php01/hello01.php_

まずは環境確認です。

```php
<?php

echo 'hello world';

// コメントアウトは、 スラッシュ２個

?>
```

ブラウザの URL に`localhost/gs_code/php01/hello01.php`と記入して出力を確認してみましょう。

{% hint style="info" %}
終了タグ ?> は省略可能

本当は省略が推奨だが、授業の最初は丁寧に?>を記述していきます。
{% endhint %}

{% hint style="danger" %}
MAMP を使っている場合や、設定によっては、localhost:8888/gs\_code/php01/hello01.php
{% endhint %}

{% hint style="danger" %}
エラーの場合は以下を確認してみてください。

* `XAMPP`を起動しているか。
* 開始タグ・終了タグに間違いが無いか。
* htdocs/gs\_code に格納しているか。
* 書き間違いが無いか。
* 文の最後に ; が抜けていないか。
* 全角スペースを記入していないか。
* その他不要な文字などが入ってないか。
{% endhint %}

{% hint style="danger" %}
表示がされない場合、

1\. 保存

2\. ブラウザ更新

3\. 画面の確認

の３点を行ったか確認してみてください。 この３つが基本の動作です。

もし、VScode の自動保存をしていない場合は、利用してみて下さい。
{% endhint %}

### ★ hello02.php

PHP は HTML と合わせて記述することが可能です。

```php
<!DOCTYPE html>
<html lang="ja">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <p>こんにちは。</p>
    <p>私の名前は <?php echo '福島'; ?>です。</p>
</body>

</html>
```

{% hint style="info" %}
PHP 部分は改行せずに、１行で記述しよう。
{% endhint %}

### 確認：PHPのコードはどのように書かれているか。

1. `localhost/gs_code/php01/hello02.php` をブラウザで開く
2. `開発者ツール（DevTools）`で`HTML`を確認

{% hint style="success" %}
**予想してみよう**

HTMLには `<?php echo '福島'; ?>` が書かれているでしょうか？

まず自分で予想して、Slackに書き込んでから確認してみてください。
{% endhint %}

<details>

<summary>答え</summary>

HTMLには `<?php echo '福島'; ?>` はなく、`福島` という文字だけが入っています。

JSはブラウザの中で動くので、HTMLにコードがそのまま残ります。 一方PHPは、**サーバーの上で実行され、実行結果のHTMLだけがブラウザに届きます**。 だから、ブラウザからはPHPのコードが見えません。

</details>

#### おまけ：`.html` にリネームするとどうなる？

`hello02.php` を `hello02.html` にリネームして、`localhost/gs_code/php01/hello02.html` を開いてみましょう。（試したら、`hello02.php` に戻しておきましょう）

{% hint style="success" %}
**予想してみよう**

画面には何と表示されるでしょうか？開発者ツールで見える HTML は、どうなっているでしょうか？
{% endhint %}

<details>

<summary>答え</summary>

* 画面には「私の名前は　です。」と表示されます。`福島` が出ません。
* 開発者ツールで HTML を見ると、`<?php echo '福島'; ?>` が**そのまま**入っています。

理由は、Webサーバー（Apache）が、拡張子が **`.php`** のファイルだけをPHPに渡して実行するからです。`.html` のファイルは実行されずに、そのままブラウザに返されます。

つまり、PHPが動くかどうかは「サーバーの上にあること」と「拡張子が `.php` であること」で決まります。

※ ファイルをダブルクリックして開く（`file://`）場合も、サーバーを通らないので、PHPは動きません。

</details>

### ◇ JS→PHP翻訳クイズ <a href="#js-php-quiz" id="js-php-quiz"></a>

JSのコードをAIにPHPへ翻訳してもらい、**JSとPHPの違いを3つ以上**見つけてみましょう。

{% hint style="success" %}
**【AI活用】JSのコードをPHPに翻訳してもらおう**

【サンプルプロンプト】

```
以下のJavaScriptのコードを、PHPに書き換えてください。
JavaScriptとPHPで書き方が違う部分を、箇条書きで教えてください。

let myouji = 'ふくしま';
let namae = 'はやと';
console.log(myouji + namae);

let ary = ['東京', '大阪', '愛知'];
ary.push('福岡');
console.log(ary[0]);

let profile = { name: 'はやと', age: 20, from: '東京' };
console.log(profile.name);

for (let city of ary) {
    console.log(city);
}
```
{% endhint %}

見つけた違いをSlackに書き込みましょう。そのあと、以下の解説と見比べてください。

{% hint style="info" %}
ここから「④ foreach」までは、**すべて `basics.php` の1つのファイルに書いていきます**。

`basics.php` には ①〜④ の枠（`↓ここから` 〜 `↑ここまで`）があります。見出しの番号と同じ枠の中に書きましょう。枠のあいだは `<hr>` の線で区切ってあります。
{% endhint %}

### ★ ① 変数と文字列の結合（basics.php）

```php
<?php
echo 'Hello world';
echo 'ふくしま'; // string型(文字列型)
echo 90; // int型（整数）
echo '<h1>タイトル</h1>'; // 文字列としてhtmlを表示すると、そのままhtmlとして処理される。

// 変数は、頭に $ をつけるだけ。
$myouji = 'ふくしま';
$namae = 'はやと';

// 変数/文字列を結合する場合は、ドット `.` となる。
echo $myouji . $namae;
echo $namae . 'test';

// 出力内容の詳細・データを知りたい場合はvar_dumpを利用
var_dump($namae);
?>
```

{% hint style="info" %}
**var\_dump の見方**

`var_dump()` は、中身だけでなく、「型（種類）」と「大きさ」も教えてくれます。たとえば `var_dump('TEST');` は、次のように表示されます。

```
string(4) "TEST"
```

| 部分       | 意味                        |
| -------- | ------------------------- |
| `string` | **型**。文字列（string）という意味    |
| `(4)`    | **長さ**。`TEST` は4文字なので `4` |
| `"TEST"` | **中身**（値）                 |

ほかの例です。

| コード                | 表示                | ざっくり意味                         |
| ------------------ | ----------------- | ------------------------------ |
| `var_dump(90);`    | `int(90)`         | `int` ＝ 整数。中身は 90              |
| `var_dump('90');`  | `string(2) "90"`  | クオーテーションで囲むと、数字ではなく**文字**の「90」 |
| `var_dump(3.14);`  | `float(3.14)`     | `float` ＝ 小数                   |
| `var_dump(true);`  | `bool(true)`      | `bool` ＝ 真偽値（true / false）     |
| `var_dump('はやと');` | `string(9) "はやと"` | 日本語は、3文字でも `9` になる（下の補足を参照）    |

※ `( )` の数字は、正確には文字数ではなく**バイト数**です。半角の英数字は1文字＝1バイト、日本語は1文字＝3バイトなので、`'はやと'` は 3文字 × 3 ＝ `9` になります。

`echo` では見えない「型」がわかるので、「数字の 90 と文字の '90' は別物」のような確認に使えます。
{% endhint %}

{% hint style="info" %}
JS と PHP の違い（変数・出力）

|              | JS              | PHP                   |
| ------------ | --------------- | --------------------- |
| 変数           | `let name`      | `$name`               |
| 文字列の結合       | `+`             | `.`                   |
| 画面・コンソールへの出力 | `console.log()` | `echo` / `var_dump()` |
| 文の終わりの `;`   | 省略できることもある      | **必須**                |
{% endhint %}

{% hint style="info" %}
ドット.で結合する際は、ドットの左右に半角スペースを入れると読みやすいです。

`△ echo $myouji.$namae;`

`◎ echo $myouji . $namae;`
{% endhint %}

{% hint style="info" %}
文字列を示すクオーテーションですが、シングルでもダブルでも現状はどちらでも良いです。 私はシングルクオーテーションを多用します。 大事なことは、どちらを使うか決めたら統一して利用するということです。

※なお、シングルとダブルは利用方法に違いがあります。

参考 : [https://www.php.net/manual/ja/language.types.string.php#language.types.string.parsing](https://www.php.net/manual/ja/language.types.string.php#language.types.string.parsing)
{% endhint %}

### ★ ② 配列（basics.php）

```php
<?php

$ary = ['東京', '大阪', '愛知'];
echo $ary;

?>
```

{% hint style="success" %}
**予想してみよう**

`echo $ary;` で何が表示されるでしょうか？予想してから動かしてみてください。
{% endhint %}

<details>

<summary>答え</summary>

`Array` と表示され、`Warning: Array to string conversion` という警告も出ます。`echo` では配列の中身は見られません。

中身を見るには、`var_dump()` を使います。

確認できたら、`echo $ary;` の行は消すか、行頭に `//` を付けてコメントアウトしましょう。（残しておくと、警告が画面に出続けます）

</details>

```php
<?php

$ary = ['東京', '大阪', '愛知'];
var_dump($ary);
var_dump($ary[0]);

// 配列に追加（JSの push と同じ）
$ary[] = '福岡';
var_dump($ary);
echo $ary[0];

?>
```

{% hint style="info" %}
var\_dump は\<pre>で囲ってあげると、整形されて見やすいです。

```php
echo '<pre>';
var_dump($ary);
echo '</pre>';
```
{% endhint %}

#### ◇ 演習②（配列）：自分で書いてみよう

{% hint style="warning" %}
ここは**AIを使わずに、自分で書いてみましょう**。わからなくなったら、上のコードを見返して構いません。
{% endhint %}

`basics.php` の「② 配列」の枠の中に、次のことを書いてみましょう。

1. `$loveFoods` という名前の配列を作り、**自分の好きな食べ物を3つ**入れる
2. `echo` で、**一番好きなもの**だけを表示する
3. `var_dump` で、配列の中身を**全部**表示して、確かめる
4. 好きな食べ物を**1つ追加**して、もう一度 `var_dump` で確かめる

{% hint style="info" %}
ヒント：配列の番号（インデックス）は、**1ではなく0から**始まります。一番好きなものを先頭（0番目）に入れておくと、`$loveFoods[0]` で取り出せます。

追加するときは、上のコードの `$ary[] = '福岡';` と同じ書き方です。**`[]` に番号を書かずに代入**すると、配列の末尾に追加されます。
{% endhint %}

<details>

<summary>答えの例</summary>

```php
<?php

// 1. 好きな食べ物を3つ入れた配列
$loveFoods = ['寿司', 'ラーメン二郎', 'ピザ'];

// 2. 一番好きなもの（0番目）を表示
echo $loveFoods[0];

// 3. 中身を全部確認
echo '<pre>';
var_dump($loveFoods);
echo '</pre>';

// 4. 1つ追加して、もう一度確認
$loveFoods[] = 'カレー';
echo '<pre>';
var_dump($loveFoods);
echo '</pre>';

?>
```

`寿司` と表示され、そのあとの `var_dump` では、はじめは `array(3)`、追加したあとは `array(4)` になります。`( )` の数字は、配列の要素の数です。

</details>

### ★ ③ 連想配列（basics.php）

JSのオブジェクトのように、「名前（キー）」と「値」をセットで持つ配列を**連想配列**といいます。

`basics.php` の「③ 連想配列」の枠に書いてみましょう。

```php
<?php

// キー => 値 の形で書く
$profile = [
    'name' => 'はやと',
    'age' => 20,
    'from' => '東京',
];

// 値を取り出すときは、['キー'] で指定する
echo $profile['name'];

echo '<pre>';
var_dump($profile);
echo '</pre>';

?>
```

{% hint style="info" %}
JS と PHP の違い（オブジェクトと連想配列）

|       | JS                | PHP                 |
| ----- | ----------------- | ------------------- |
| 作り方   | `{ name: 'はやと' }` | `['name' => 'はやと']` |
| 取り出し方 | `profile.name`    | `$profile['name']`  |
{% endhint %}

{% hint style="warning" %}
連想配列は、この先何度も出てきます。

* コマ2で使う、フォームから送られたデータ（`$_POST`）
* Day2で使う、DBから取り出したデータ

どちらも連想配列の形をしています。
{% endhint %}

#### ◇ 演習③（連想配列）：自分で書いてみよう

{% hint style="warning" %}
ここも**AIを使わずに、自分で書いてみましょう**。
{% endhint %}

`basics.php` の「③ 連想配列」の枠の中に、次のことを書いてみましょう。

1. `$myProfile` という名前の連想配列を作り、**自分のこと**を4つ入れる（キーは `name`・`age`・`from`・`hobby`）
2. `echo` と `.`（結合）を使って、`私の名前は〇〇です。出身は〇〇です。` と表示する
3. `var_dump` で、連想配列の中身を**全部**表示して、確かめる
4. キーを**1つ追加**（例：`food`）して、その値を `echo` で表示する

{% hint style="info" %}
ヒント：値を取り出すときは `$myProfile['name']` のように書きます。追加するときは、`$myProfile['food'] = '寿司';` のように、**キーを指定して代入**します。
{% endhint %}

<details>

<summary>答えの例</summary>

```php
<?php

// 1. 自分のプロフィール
$myProfile = [
    'name' => 'ふくしま',
    'age' => 20,
    'from' => '東京',
    'hobby' => '映画',
];

// 2. . で結合して表示
echo '私の名前は' . $myProfile['name'] . 'です。出身は' . $myProfile['from'] . 'です。';

// 3. 中身を全部確認
echo '<pre>';
var_dump($myProfile);
echo '</pre>';

// 4. キーを追加して、表示
$myProfile['food'] = '寿司';
echo $myProfile['food'];

?>
```

`var_dump` の結果は、`["name"]=> string(12) "ふくしま"` のように、**キーと値がセットで**表示されます。配列（`[0]=>`）では番号だったところが、連想配列ではキーの名前になっています。

</details>

### ★ ④ foreach（配列を一つずつ取り出す）（basics.php）

JSの `for...of` にあたるのが、PHPの `foreach` です。

```php
<?php
$lang = ['PHP', 'JS', 'Python', 'Ruby'];

// 配列の要素を、一つずつ $val に入れて繰り返す
foreach ($lang as $val) {
    echo $val . '<br>';
}
?>
```

連想配列の場合は、`キー => 値` の形で両方を取り出せます。

```php
<?php
$profile = [
    'name' => 'はやと',
    'age' => 20,
    'from' => '東京',
];

foreach ($profile as $key => $value) {
    echo $key . '：' . $value . '<br>';
}
?>
```

{% hint style="info" %}
当然、for 文もあります。 が、ここでは割愛。

```php
for ($i = 0; $i < 5; $i++) {
    echo $i;
}
```
{% endhint %}

### ★ func.php（組み込み関数）

PHPには、最初から用意されている関数（組み込み関数）がたくさんあります。 ここでは「こういう関数有るんだ〜」という確認程度の内容です。

{% hint style="info" %}
PHP にて組み込み関数を利用する時の基本的な形は、 `関数名()` の形になります。
{% endhint %}

{% hint style="success" %}
**予想してみよう**

以下のコードを動かす前に、何が表示されるか予想してみてください。何回か更新すると、表示は変わるでしょうか？
{% endhint %}

```php
<?php

// 日付表示
// ※　アルファベット大文字小文字を間違えないでください。
$today = date('Y/m/d H:i');
$today2 = date('Y年m月d日 H時');

echo $today;
echo '<br>';
echo $today2;
echo '<br>';

// ランダムな数字を表示する(rand)
// 第1引数は最小の数、第2は最大の数
$rand = rand(1, 10);
echo '<pre>';
var_dump($rand);
echo '</pre>';

// おみくじ
if ($rand === 1) {
    echo '大吉';
} else {
    echo '大凶';
}
?>
```

{% hint style="info" %}
PHP のデフォルトのタイムゾーンはUTCになっています。\
タイムゾーンの変更はこちらを参照してください。\
https://nu0640042.gitbook.io/gs\_php/php/something#xamppnotaimuzn
{% endhint %}

{% hint style="info" %}
date()の引数はたくさん種類あります。

公式サイト参照してください。

[https://www.php.net/manual/ja/function.date.php](https://www.php.net/manual/ja/function.date.php)
{% endhint %}

#### ◇ 余裕がある人向け：おみくじを改造してみよう

{% hint style="success" %}
**時間が余った人向けです**。やらなくても、次に進んで大丈夫です。
{% endhint %}

上の `func.php` のおみくじは、「大吉」と「大凶」の2つしかありません。これを**大吉・中吉・吉・凶の4つ**に改造してみましょう。

{% hint style="info" %}
ヒント：JSと同じく、`if` / `elseif` / `else` が使えます。（JSは `else if`、PHPは `elseif` と書くのが一般的です）
{% endhint %}

{% hint style="warning" %}
ここは**AIを使わずに自分で書いてみましょう**。動いたら、引いた結果をSlackに書き込んでみてください。
{% endhint %}

{% hint style="success" %}
さらに早く終わった人は、結果（大吉・中吉…）を配列に入れて、`rand()` で選ぶ書き方にも挑戦してみましょう。
{% endhint %}

<details>

<summary>その他の組み込み関数（読むだけでOK）</summary>

```php
<?php
// 文字の長さを計る
$string = 'alphabet';
$length = strlen($string);
echo $string . 'の文字数は' . $length . '文字';
echo '<br>';
// 正確には、strlen() が返すのはバイト数であり、文字数ではありません。
// 日本語の文字数を数えるときは、mb_strlen() を使います。
echo mb_strlen('ふくしま'); // 4

// 前後の空白を取り除く
// ※trim...全角スペースは取り除かない。取り除くものは↓
// https://www.php.net/manual/ja/function.trim.php
$string2 = ' abcde '; // 前後にわざと半角スペースいれている
var_dump($string2);
echo '<br>';
var_dump(trim($string2));
?>
```

</details>

***

## コマ2：フォームとXSS

### ★ Form 操作

Form を利用して、データの送信・受け取り方法を知る。

{% hint style="info" %}
Form で大事な項目は３つ。

1. action で、送信先を設定
2. method で送信メソッドを設定
3. input タグ内の name でそれぞれ送る情報に名前をつける。
{% endhint %}

#### get.php （送信側）

```php
<form action="get_confirm.php" method="get">
    お名前: <input type="text" name="name">
    EMAIL: <input type="text" name="mail">
    <input type="submit" value="送信">
</form>
```

#### get\_confirm.php （受け取り側）

```php
<?php
// GETで送られてきた名前とアドレスのデータを受け取る
// まずは、var_dump($_GET);で見てみる。
echo '<pre>';
var_dump($_GET);
echo '</pre>';

// $_GETの中身を変数に移動
$name = $_GET['name'];
$mail = $_GET['mail'];
?>

<html>

<head>
    <meta charset="utf-8">
    <title>GET練習（受信）</title>
</head>

<body>
    <p>お名前：<?= $name ?></p>
    <p>Mail：<?= $mail ?></p>
    <ul>
        <li><a href="index.php">index.php</a></li>
    </ul>
</body>

</html>
```

{% hint style="info" %}
`var_dump($_GET);` の結果を見てみましょう。コマ1でやった**連想配列**の形になっています。

input タグの `name` が**キー**、入力した内容が**値**です。
{% endhint %}

{% hint style="info" %}
HTML 内では、echo は以下のように省略した記述が可能です。

```php
<?php echo $name; ?>
// ↓
<?= $name ?>
```
{% endhint %}

### ◇ 実験：URLを書き換えてみる

get.php から送信すると、アドレスバーに `?name=xxx&mail=yyy` のような文字が付いています。

**このアドレスバーの `xxx` の部分を直接書き換えて、Enterを押してみてください。**

{% hint style="success" %}
**考えてみよう**

フォームを使わなくても、データを送れてしまいました。これはどんな場面で困るでしょうか？Slackに書き込んでみてください。
{% endhint %}

<details>

<summary>答えの例</summary>

* フォームに「選択肢」や「文字数制限」を付けても、URLを書き換えれば**どんな値でも送れてしまう**。→ 受け取った値は信用してはいけない（このあとのXSSにつながる）
* 送った内容がURLに残るので、ブラウザの履歴やURLの共有で**他人に見えてしまう**。→ パスワードなどはGETで送ってはいけない

</details>

{% hint style="success" %}
フォームに新しい input 要素(例えば、年齢や性別など)を加えて、それを受け取ってみましょう。
{% endhint %}

### ★ POST

#### post.php（送信側）

```php
<form action="post_confirm.php" method="post">
    お名前: <input type="text" name="name">
    EMAIL: <input type="text" name="mail">
    パスワード: <input type="password" name="password">
    <input type="submit" value="送信">
</form>
```

{% hint style="info" %}
get と post は method を変えるだけです。
{% endhint %}

#### post\_confirm.php（受け取り側）

```php
<?php
// POSTを受け取る
$name = $_POST['name'];
$mail = $_POST['mail'];
$password = $_POST['password'];
?>

<html>

<head>
    <meta charset="utf-8">
    <title>POST（受信）</title>
</head>

<body>
    <p>お名前：<?= $name ?></p>
    <p>EMAIL：<?= $mail ?></p>
    <p>パスワード：<?= $password ?></p>
    <ul>
        <li><a href="index.php">index.php</a></li>
    </ul>
</body>

</html>
```

{% hint style="warning" %}
ここでは「POSTで送ったデータを受け取れること」を確認するために、パスワードも画面に表示しています。

**実際のアプリでは、パスワードを画面に表示してはいけません。** パスワードの安全な扱い方（ハッシュ化）は Day4 で扱います。
{% endhint %}

{% hint style="info" %}
フォームから値が送信されていない場合、$\_POST\['name']のように直接アクセスすると「Warning: Undefined array key」が表示されることがあります。

今回のコードはシンプルさを優先していますが、実際の開発では isset($\_POST\['name']) や $\_POST\['name'] ?? '' のように、値の存在確認をしてから使うのが安全です。
{% endhint %}

### ◇ 実験：POSTは本当に隠れている？

POSTで送信すると、アドレスバーには何も出ません。では、送ったデータは誰にも見えないのでしょうか？

1. post.php を開いた状態で、開発者ツール（DevTools）を開く
2. 「Network（ネットワーク）」タブを開く
3. フォームから送信する
4. 一覧に出てきた`post_confirm.php` をクリック →「Payload（ペイロード）」タブを見る

{% hint style="info" %}
パスワードも含めて、送った内容がそのまま見えます。

POSTは「URLに出ない」だけで、**暗号化されているわけではありません**。通信を暗号化するのは HTTPS の役割です。
{% endhint %}

{% hint style="info" %}
`POST`と`GET`は以下のように違いを捉えてください。

* `POST`:リソース（DB の中身）を変化させるもの。例えば、何かを登録するときなど。
* `GET`:リソース（DB の中身）の取得をするのみ。例えば、検索してその結果を取得する場合など。
{% endhint %}

### セキュリティ / XSS(クロスサイトスクリプティング)

フォームから受け取った値を、そのまま画面に出力すると何が起きるでしょうか。実際に**自分で攻撃してみましょう**。

post.php のフォームに、以下を1つずつ入力して送信し、遷移先のページの動きを確認してください。

```html
<h1>でかい</h1>
```

```html
<script>alert('test');</script>
```

```html
<script>document.body.style.background = 'red';</script>
```

<figure><img src="../.gitbook/assets/form_with_script.png" alt=""><figcaption></figcaption></figure>

以下のような感じで、アラートが動作＝スクリプトが動作していることがわかります。

<figure><img src="../.gitbook/assets/do_script.png" alt=""><figcaption></figcaption></figure>

{% hint style="success" %}
**【AI活用】攻撃する側の視点で聞いてみよう**

【サンプルプロンプト】

```
フォームに入力された内容を、そのまま画面に表示するPHPのページがあります。
悪意のある人がこのフォームに<script>タグを入力した場合、
どんな被害が起こりえますか？初学者向けに3つ教えてください。
```
{% endhint %}

今回は簡単なアラートだけですが、**もっと悪質な script を仕込まれた場合、セキュリティ上の脅威になる可能性が高いです。**

{% hint style="danger" %}
不特定多数の人間が記入できる Form は、悪意を持った人にスクリプトを埋め込まれる可能性があります。

**WEB 上には悪いことをする人がかならずいる**という前提でプロダクト制作をしてください。
{% endhint %}

### XSS対策：`htmlspecialchars()`

この対策のために、`htmlspecialchars()`を利用します。

{% hint style="danger" %}
GET や POST で受け取ったデータ、そしてファイルや DB から読み出したデータを画面に出力する場合は**必ず**以下の処理を行ってください。

なお、**入力時には不要、出力時のみ必要**なので出力しない場合は、htmlspecialchars()を利用しなくても結構です。（コマ3で、ファイルに保存したデータを表示するときにも使います）
{% endhint %}

```php
<body>
    <p>お名前：<?= htmlspecialchars($name, ENT_QUOTES) ?></p>
    <p>Mail：<?= htmlspecialchars($mail, ENT_QUOTES) ?></p>
</body>
```

ただし、通常のフォームは項目数が多いので、すべての項目に`htmlspecialchars()`を書くのはとても面倒です。

よって、通常は**関数化**して利用します。

### ★ `h()`関数を作る（写経）

{% hint style="warning" %}
ここは**AIを使わずに、下のコードを自分の手で書き写してみましょう（写経）**。自分で書いたコードで攻撃を防ぐ体験をしてほしいからです。
{% endhint %}

`post_confirm.php`を以下のように変更してみてください。

```php
<?php
// XSS対策
function h($str)
{
    return htmlspecialchars($str, ENT_QUOTES);
}

$name = $_POST['name'];
$mail = $_POST['mail'];
$password = $_POST['password'];
?>
<html>

<head>
    <meta charset="utf-8">
    <title>POST（受信）</title>
</head>

<body>
    <p>お名前：<?= h($name) ?></p>
    <p>EMAIL：<?= h($mail) ?></p>
    <p>パスワード：<?= h($password) ?></p>
    <ul>
        <li><a href="index.php">index.php</a></li>
    </ul>
</body>
</html>
```

そして、改めてさっきの3つの攻撃を送信してみて、**スクリプトが実行されないこと**を確認してください。

{% hint style="info" %}
IPA の「安全なウェブサイトの作り方 - 1.5 クロスサイト・スクリプティング」に詳しい。

[https://www.ipa.go.jp/security/vuln/websecurity-HTML-1\_5.html](https://www.ipa.go.jp/security/vuln/websecurity-HTML-1_5.html)

なお、セキュリティについて確認したい場合は、基本的に IPA のサイト（個人のブログ等ではなく）を確認することをお勧めします。
{% endhint %}

{% hint style="warning" %}
【発展】

上記 h 関数は、さまざまな場所で利用できる可能性が高いので、任意のファイル（例えば`function.php`）に切り出して、利用したい箇所で`require_once`で呼び出すとより便利になります。

授業でも扱いますが、余力がある人はチャレンジしてみてください。
{% endhint %}

***

## コマ3：ファイル保存・課題説明

### ★ ファイル保存・読み込み <a href="#fairu" id="fairu"></a>

{% hint style="info" %}
データベースを利用した保存方法を行いたいところですが、それは次回。今回はファイルへの保存方法を学びます。
{% endhint %}

#### write.php

```php
<?php

$time = date('Y-m-d H:i:s');

// 書き込むデータの内容を整形する。
$data = $time . 'test' . PHP_EOL;

// 第３引数に、FILE_APPENDしないと上書きされちゃう
file_put_contents('data/data.txt', $data, FILE_APPEND);
?>
```

{% hint style="info" %}
`write.php`に上記コードを書いたあとに、`write.php`をブラウザで開くと、`data.txt`に自動で書き込みされます。

うまく書き込めない場合は、Macの人は data.txt の書き込み権限を確認してください（冒頭の注意を参照）。
{% endhint %}

{% hint style="info" %}
`PHP_EOL` は環境に応じた適切な改行コードを表す定数です（Windows: `\r\n` / Mac・Linux: `\n`）。`"\n"` の代わりに使うことで、どちらの環境でも正しく改行されます。
{% endhint %}

{% hint style="success" %}
**予想してみよう**

`FILE_APPEND` を消してから `write.php` を何回か開くと、data.txt はどうなるでしょうか？予想してから試してみてください。（試したら `FILE_APPEND` は元に戻しておきましょう）
{% endhint %}

#### read.php

txt ファイルに保存した内容をブラウザでも確認するため、`read.php`を準備します。

```php
<?php
// XSS対策（コマ2で作った h() と同じもの）
function h($str)
{
    return htmlspecialchars($str, ENT_QUOTES);
}

// ファイルを開いて内容を読み込む
$data = file_get_contents('data/data.txt');

// h() で無害化してから、nl2br でtextファイルの改行をHTMLの<br>に変換する
echo nl2br(h($data));
```

{% hint style="warning" %}
ファイルに保存した内容も、もとは誰かがフォームに入力したデータです。画面に出すときは、コマ2と同じように `h()` を通します。

`h()` は `post_confirm.php` の中で作ったので、`read.php` では同じ関数を書き直しています。
{% endhint %}

{% hint style="success" %}
**試してみよう（任意）**

`input.php` から `<script>alert('test');</script>` を送信してから `read.php` を開いてみましょう。`h()` を外すと、どうなるでしょうか？（試したら `h()` は元に戻しておきましょう）
{% endhint %}

記述後、ブラウザで`read.php`を開いて、保存したデータがブラウザで閲覧できることを確認してください。

<figure><img src="../.gitbook/assets/スクリーンショット 2022-12-04 18.48.51.png" alt=""><figcaption><p>txtに記述した内容が表示されればok</p></figcaption></figure>

### ★ `input.php`から`write.php`に内容を送ってみよう

#### input.php

すでに書いてあるのでそのまま。\
以下の2点を確認してください。

* `action`: 送信先が `write.php` になっているか
* `method`: `post` になっているか（`write.php` 側で `$_POST` で受け取るため）

{% hint style="warning" %}
先に、`data.txt` の中身を**一度空にして保存**しておきましょう。

さっき試した `test` の行が残っていると、このあと `/` で区切って表示するときに形がそろわず、表示が崩れます。
{% endhint %}

#### write.php

input.phpから送られてきたformの内容を受け取って、これを記録する。

```php
<?php
$name = $_POST['name'];
$birthPlace = $_POST['birthPlace'];

// 変数を用意
$time = date('Y-m-d H:i:s');

// 書き込むデータの内容を整形する。
// 区切り文字として / (スラッシュ)を結合しています。
$data = $time . '/' . $name . '/' . $birthPlace . PHP_EOL;

// 第３引数に、FILE_APPENDしないと上書きされちゃう
file_put_contents('data/data.txt', $data, FILE_APPEND);
?>
```

input.php から何件か送信して、`read.php` で表示されることを確認しましょう。

### ★ `explode`で1行を分割する

data.txt には、`2026-12-09 10:00:00/はやと/東京` のように `/` 区切りで保存されています。

これを `/` のところでバラバラにするのが `explode()` です。

{% hint style="success" %}
**【AI活用】explodeの使い方を聞いてみよう**

【サンプルプロンプト】

```
PHPの explode 関数の使い方を、初学者向けに教えてください。
引数の意味と、戻り値が何になるかを教えてください。
```
{% endhint %}

使い方がわかったら、`read.php` の下に以下を書いて試してみましょう。

```php
<?php
$line = '2026-12-09 10:00:00/はやと/東京';

$items = explode('/', $line);

echo '<pre>';
var_dump($items);
echo '</pre>';
```

{% hint style="success" %}
**考えてみよう**

1行がバラバラの配列になりました。

これと、コマ1でやった `foreach` を組み合わせたら、data.txt の中身を**表（table）で表示**できそうでしょうか？
{% endhint %}

***

## 【課題】 アンケート集計/表示アプリ

* `input.php` (データ入力)
* `write.php` (データ登録)
* `read.php` (データ表示)

1. データ登録：名前、出身地、Email、聞きたい問い（複数）
2. データ表示：登録されているデータを表示

{% hint style="info" %}
ヒント

* `input.php` には「お名前」と「出身」の欄が用意してあります。Email と 聞きたい問い の欄は、自分で追加しましょう
* data.txt を1行ずつの配列として読み込むには、`file('data/data.txt', FILE_IGNORE_NEW_LINES)` が使えます（`FILE_IGNORE_NEW_LINES` で、各行の末尾の改行が取り除かれます）
* 1行を項目ごとに分けるには、今日やった `explode('/', ...)` が使えます
* 表示するときは `h()` を忘れずに
{% endhint %}

{% hint style="info" %}
AIは「ヒントをもらう」「エラーの意味を聞く」使い方をおすすめします。

コードを丸ごと書かせた場合も、各部分が何をしているか説明できるようにしておいてください。
{% endhint %}

◇ 更に Good ライン

1. データを集計する（例：出身地ごとの人数）
2. データをグラフ化したり
3. JS と絡めてみたり

{% hint style="info" %}
次回予告：txtファイルだと「東京出身の人だけ探す」のが大変です。次回は、これを**データベース**でやります。
{% endhint %}

***

## プラスアルファ（早く終わった人向け）

### ① while 文に触れる

foreach は、配列の要素数分繰り返すものです。

一方で、回数が決まっていない・条件がある限り繰り返しには、`while文`があります。

```php
<?php
// 初期値を決める
$money = 10000;

// whileのカッコの中に継続条件を書く
while ($money >= 0) {
    echo $money . '<br>';
    $money = $money - 3000;
}
?>
```

{% hint style="info" %}
継続条件を間違えると、処理が永遠に終わらない可能性あるので注意です。
{% endhint %}

AIに「PHPの foreach と while はどう使い分ける？」と聞いてみましょう。

### ② fopen / fgets / fclose を使ったファイル操作

以前は、`file_put_contents()`ではなく、`fopen`,`fgets`,`fclose`という関数を利用していました。 より細かい作業がしたい場合や書き込む内容が膨大（１万行とか）の場合は`fopen`,`fgets`,`fclose`が便利です。

#### write.php

```php
<?php
$name = $_POST['name'];
$birthPlace = $_POST['birthPlace'];
$time = date('Y-m-d H:i:s');

// $timeや$nameをファイルに書き込む際、区切り文字として、 /(スラッシュ)を結合しています。
$str = $time . '/' . $name . '/' . $birthPlace;

// aモードでファイルをオープン
$file = fopen('data/data.txt', 'a');

// ファイルへの書き込み
fwrite($file, $str . PHP_EOL);

// ファイルを閉じる
fclose($file);
?>
```

{% hint style="info" %}
fopen の第２引数(open モード)には以下のような種類があります。間違えると、中身を削除してしまうので、ご利用は慎重に。

```
r 読み込みのみでオープンします。
r+ 読み込み/書込み用にオープンします。

w 書込みのみでオープンします。内容をまず削除、ファイルがなければ作成
w+ 読み込み/書込み用でオープンします。内容をまず削除、ファイルがなければ作成

a 追加書込み用のみでオープンします。ファイルがなければ作成
a+ 読み込み/追加書込み用でオープンします。ファイルがなければ作成
```
{% endhint %}

{% hint style="info" %}
ファイル操作の基本は、

1. open
2. 処理
3. close

の３つがセットです。
{% endhint %}

#### read.php

```php
<?php
// XSS対策（コマ2で作った h() と同じもの）
function h($str)
{
    return htmlspecialchars($str, ENT_QUOTES);
}

// ファイルを開く。モードは'r' = 読み込みのみでオープン。
$openFile = fopen('./data/data.txt', 'r');

// ファイル内容を1行ずつ読み込んで出力
while ($str = fgets($openFile)) {
    echo nl2br(h($str));
}

fclose($openFile);
```

{% hint style="info" %}
上記コードの while の部分の処理の流れは、

```
fgets($openFile)でファイルの上から１行ずつ取得して、$strに代入
$strをechoする。その際に、h()で無害化したうえで、text内の改行を<br>に変換させるnl2brを利用
もし読み込む行がなくなった場合、条件はFALSEになり、whileは終了する。
```
{% endhint %}

AIに「`file_put_contents` と `fopen` はどう使い分ける？」と聞いてみましょう。

### ③ PHPとJS/CSSを一緒に使う ... other\_lang.php

PHPで出力したHTMLにも、CSSやJSはそのまま効きます。`other_lang.php` を開いて確認してみましょう。

```php
<html>
<head>
    <meta charset="utf-8">
    <style>
        .red {
            color: red;
        }
    </style>
</head>

<body>
    <?php
    echo '<p class="red">css test</p>';
    echo '<p id="test">console test</p>';
    ?>
    <script>
        let test = document.getElementById('test');
        console.log(test);
    </script>
</body>

</html>
```

{% hint style="info" %}
コマ1の実験を思い出してください。PHPはサーバーで実行されて、**結果のHTMLだけ**がブラウザに届きます。

ブラウザから見れば、PHPで出力したHTMLも普通のHTMLなので、CSSもJSも普通に効きます。
{% endhint %}
