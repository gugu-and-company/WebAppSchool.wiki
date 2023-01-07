>**Warning**
>未経験からWEBエンジニアへの学習ロードマップ
>[Backend Developer](https://roadmap.sh/backend)
段落。段落。段落。段落。段落。

> **Warning**
> 注意文。注意文。注意文。注意文。注意文。

段落。段落。段落。段落。段落。



# ウェブアプリケーションってなに？
[Webアプリケーションについて知ろう！](https://prog-8.com/docs/web-application)

- HTMLだけで作られたWebサイトでは、作成者が更新しないかぎり毎回同じものが表示されます。
![1618360609241.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/8bbd105a-1e54-0fde-fabb-02645336d3f5.png)

![1618361167779.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/15901b66-9e99-6dac-3432-a755a81d7730.png)

    ① ブラウザがサーバーにリクエストを送る
    ② サーバーはリクエストの内容（URLなど）に応じて該当のHTMLをブラウザに返す
    ③ ブラウザにHTMLが表示される


- しかし、あらかじめ用意したHTMLだけでは作れないものもあります。例えば、下の図のようにWebサイト上からメモを追加、閲覧できるようにするには、HTMLの知識だけでは実現できません。
![161836067165.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/c867fce9-996f-35cd-25fb-cdd8b3913452.png)

![1618361236655.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/98902e39-c566-b5a1-658f-06f0b82a15ac.png)

    ① ブラウザがサーバーにリクエストを送る
    ② サーバーはリクエストの内容（URLなど）に応じて処理を実行し、HTMLをブラウザに返す
        このとき必要に応じて、以下のような処理を行います。
        データベースを操作し、データの取得、追加、更新、削除を行う
        データベースから取得したデータをHTMLに変換し、ページの表示内容を変える
        データベースとは、Webアプリで使用するテキストや数値などの情報を保存するツールです。
    ③ ブラウザにHTMLが表示される


このような高度な機能を持ったWebサイトがWebアプリです。
世の中はWebアプリで溢れています。YouTubeのような動画サイトやAmazonのようなECサイト、FacebookのようなSNSなど、皆さんが普段使っているサービスの多くが、サーバーとデータベースを持ったWebアプリの仲間です。

![Screen Shot 2023-01-04 at 7.54.23.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/d50c3632-62e1-0087-c33c-d7340b17b9ce.png)




# Dockerってなに？

# PHPとLaravel

# 環境構築

## 1. Dockerのセットアップ

〜〜〜　略　〜〜〜
これでDockerのインストール作業は完了です。

### Dockerの動作確認

WindowsでDockerコマンドを打つときはWindows7以降についている「Windows Power Shell」を使います。

### Dockerのバージョン表示します

下記のようにDockerのバージョン情報が表示されればDockerのインストールはOKです
```:Windows Power Shell
$ docker version
Client:
 Cloud integration: v1.0.29
　~~~ 略 ~~~
```

```:Windows Power Shell
$ docker -v
Docker version 20.10.20, build 9fdeb9c
```

docker-composeのバージョンも確認しておきましょう
```:Windows Power Shell
$ docker-compose -v
Docker Compose version v2.12.0
```


## ２. ファイルの配置
- 適当な場所に`PGBootCamp`フォルダを作成
例
`C:\[Your Username]\PGBootCamp`
`Macintosh HD:\Users\[Your Username]\PGBootCamp`
- `basic_php_v3-master`をコピーして`PGBootCamp`フォルダに配置
- VSCodeでフォルダを開く
- VSCodeのTERMINALで下記のコマンドを実行
```:TERMINAL
$ docker-compose up -d   
[+] Running 1/1
 ⠿ Container basic_php_v3-master-php-1  Started 
```
- ブラウザで下記のurlにアクセス
`http://localhost:9696/index.html`
![Screen Shot 2023-01-03 at 22.42.53.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/e4b9e7c1-a406-c015-0dc5-2deb3d23b696.png)


:::note info
Dockerfile とは、Dockerコンテナを作るための構成が書かれているものになります。
コンテナに利用する イメージ情報 とそのイメージに追加する パッケージ や 構成変更を行うコマンド 等を記述することができます。
:::

:::note info
Docker Compose の設定（docker-compose.yml）
Docker Compose を利用すると、複数のコンテナを管理し、イメージ作成からコンテナ起動までいっぺんに実行することができます。
その設計図のようなものが docker-compose.yml ファイルです。
:::

[Dockerfile と docker-compose を利用すると何がうれしいのか？](https://qiita.com/sugurutakahashi12345/items/0b1ceb92c9240aacca02)
[Docker Composeとは？Dockerとの違いを現役エンジニアがわかりやすく解説](https://o2mamiblog.com/docker-beginner-2/)


PHPの環境ができあがりました。さぁ、召し上がれ😃


# PHPでウェブアプリケーションをつくってみた
Webアプリの基本を理解しましょう。
まずはシンプルなウェブアプリケーションを学ぶために、ここではLaravelフレームワークやデータベース接続は行いません。

## ブラウザに文字を表示してみる：Hello World

- workフォルダに`0_HelloWorld.php` というファイルを作成しましょう

- 0_HelloWorld.php の中に、以下のように記述しましょう。
```php:0_HelloWorld.php
<?php

echo 'Hello World!';

?>
```

:::note info
コードを埋め込むには、少し奇妙なタグなのですが、 <?php と ?> というタグの中に書いてあげます。
ここでメッセージを表示してみましょう。
echo という命令を使えば、値を表示することができます。
:::

- ブラウザに`http://localhost:9696/0_HelloWorld.php`を入力し、「Hello World!」が表示されるのを確認できます
![Screen Shot 2023-01-03 at 22.54.03.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/7d04c26e-eef9-927e-05ee-c5113c42967e.png)


- 下記のように、変数を使うこともできます
``` 0_HelloWorld.php
<?php
 
$message = "Hello World!"; 
echo $message;

?>
```

## 関数を使って表示してみる

- 自分で関数を定義して、それを呼び出しましょう
PHPの`変数`は、文字列や数値などデータを格納するための値です。
`変数`に対して、PHPの`関数`は処理をひとまとめにした部品です。

``` 0_HelloWorld.php
<?php

function say_hello() {
    $message = "Hello World!";
    echo $message;
}

say_hello();
?>
```

参考: [PHP入門編7:関数を理解しよう](https://paiza.jp/works/php/primerfemale/beginner-php7-female/2372)

- 関数に引数を渡すこともできます
同じ処理を何度も引数を変えて実行する事ができます。

``` 0_HelloWorld.php
<?php

$hello = "Hello World!";

function say_hello($message){
    echo $message;
}

say_hello($hello);
say_hello("Hello PHP!");

?>
```

- 関数から戻り値を受け取ることもできます

``` 0_HelloWorld.php
<?php

$hello = "Hello World!";

function say_hello($message){
    return "「".$message."」";
}

echo say_hello($hello);
echo say_hello("Hello PHP!");

?>
```
::: note
「.（ドット）」を使って文字列を連結する方法

PHPにて文字列を連結するには`.(ドット)`を使用します。
他の言語では「+」をつけて連結させることが多いですが、PHPでは`.(ドット)`をつけることで文字列を連結させます。
```
$変数名 = '文字列A'.'文字列B';
'文字列A'.'文字列B';
```
このように定義することで新しい文字列である`文字列1文字列2`が作成され、変数に格納することもできますし、そのまま出力することもできます。
:::



## 1から10までの数字を表示しよう

- workフォルダに`1_1to10.php` というファイルを作成しましょう
- `1_1to10.php` に以下のコードを記述しましょう
```php:1_1to10.php
<?php
 
echo '1';
echo '2';
echo '3';
echo '4';
echo '5';
echo '6';
echo '7';
echo '8';
echo '9';
echo '10';
 
?>
```

- ブラウザでどの様に表示されるか確認しましょう
`http://localhost:9696/1_1to10.php.php`

- 改行させたいので、HTMLを使いましょう。以下のように、まずPHPタグの外にHTMLタグを追加しましょう。

```php:1_1to10.php
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
</head>
<body>
 
<?php
echo '1<br/>';
echo '2<br/>';
echo '3<br/>';
echo '4<br/>';
echo '5<br/>';
echo '6<br/>';
echo '7<br/>';
echo '8<br/>';
echo '9<br/>';
echo '10<br/>';
?>
 
</body>
</html>
```

- ブラウザを更新し、改行できていることを確認しましょう
:::note warn
課題
\<br/>タグ以外にも、\<ul>\<li>タグ（箇条書き）もあります。\<ul>\<li>で書き換えてみましょう。
:::


## ループで100まで表示

- workフォルダに`2_loop.php` というファイルを作成しましょう
- `2_loop.php` に以下のコードを記述しましょう

``` 2_loop.php
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
</head>
<body>
 
<?php
echo '<ul>';
// 100回ループする
for ($i=0; $i<100; $i++) {
    echo '<li>'.($i+1).'</li>';
}
echo '</ul>';
?>
 
</body>
</html>
```
- ブラウザでどの様に表示されるか確認しましょう
`http://localhost:9696/1_1to10.php.php`

:::note warn
課題
1から100まで表示するようにコードを修正しましょう
:::


```2_loop.php
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
</head>
<body>
 
<ul>
<?php
// 100回ループする
for ($i=0; $i<100; $i++) { ?>
    <li> <?php echo $i+1; ?> </li>
<?php
} ?>
</ul>
 
</body>
</html>
 
```
:::note info
別解
文字列は`.`(ドット)でつなげつこともできる
:::


## FizzBuzz
渋滞のときはこんなパーティゲームはいかがでしょうか？
- 2人以上のプレイヤーが1から順番に数字を発言していく
- 3で割り切れるときは「Fizz」を発言
- 5で割り切れるときは「Buzz」を発言
- 両方で割り切れるときは「FizzBuzz」を発言
- 間違えた人から脱落

:::note warn
課題1
1. FizzBuzz問題を1から100までブラウザに表示してください。
1. 1から999までに変更してください。
1. 出力文字の間はスペース出力、10づつ改行を入れてください。
1. 出力文字をタブに変更してください。
1. 改行を100文字づつにして、100から10000まで出力してください。
:::

:::note warn
課題2
数値を渡すと数字かFizzかBuzzか返ってくる関数を作成してみましょう
```
function getFizzBuzz($num) {

    if ( **** ) {
        return "****"
    } elseif( **** ) {
        return "****"
    } elseif( **** ) {
        return "****"
    } else {
        return "****"
    }

}

```

:::


## インタラクティブなウェブページ：Form

>フォームはユーザーが情報を入力することを可能にする要素で、「テキストフィールド」「ラジオボタン」「チェックボックス」「テキストエリア」「サブミットボタン」などの部品があります。
これらのフォームの要素にユーザーが入力した内容は、「サブミットボタン」をクリックすることによりサーバーに送信されます。
HTML にはフォームを表示する form タグがあり、<form> で始まり、</form> で終わります。フォーム要素の詳細は「フォームの設置」を参照ください。
フォームを構成する各部品は、form タグの中に配置します。
引用: [Web Design Leaves](https://www.webdesignleaves.com/pr/php/php_basic_06.php)

``` html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title></title>
</head>
<body>
  <form>
    <p>お名前：<input type="text"></p>
    <p>性別：
      <input type="radio">男性
      <input type="radio">女性
    </p>
    <p>血液型：
      <select>
        <option>AB</option>
        <option>A</option>
        <option>B</option>
        <option>O</option>
      </select>
    </p>
    <p>ご意見：</p>
    <p><textarea cols="50" rows="5"></textarea></p>
    <p><input type="submit" value="送信"></p>
  </form>
</body>
</html>
```
![Screen Shot 2023-01-03 at 23.40.00.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/3e493d98-6f4e-0ea0-84e6-088e34040cad.png)


formタグはどの範囲がフォーム部品かを示しているタグです。formタグでは、次のようにaction属性とmethod属性を指定することで、データ送信先のURLと送信の方法を指定することができます。
`<form action=”データの送信先” method=送信方法>`
データの送信先には、データの送り先のファイル名を指定して、送信方法には「POSTメソッド」か「GETメソッド」のどちらで送信するかを指定します。

``` html
<form action="sample.php" method="post" id="form_sample1">
フォームを構成する各部品
</form>
```

>inputタグ
入力フォームを作成するのに使用するタグです。type属性で、どういった入力フォームにするか、指定できます。今回のサンプルコードでは、テキストボックス、ラジオボタン、送信ボタンのタイプを指定しました。
type属性にtextを指定すると、テキストボックスになります。name属性では、テキストボックスに入力された文字列を格納する変数名を指定することができます。

`<input type=”text” name=”変数名” >`

>type属性にradioを指定すると、ラジオボタンになります。name属性で変数名、value属性で変数に格納される値を指定できます。

`<input type=”radio” name=”変数名” value=”送信される値”>`
>type属性にsubmitを指定すると、送信ボタンになります。value属性がボタン上に表示される文字列になります。name属性で変数名を指定することもできます。このボタンを押すと、formタグで指定したURLにデータが送信されます。

<input type=”submit” name=”変数名” value=”ラベル名”>

引用: [【初心者向け】PHP 入力フォームを作成してみよう！](https://dekfractal.com/1525.html)





### フォーム部品の配置

HTMLフォームには、テキストボックスやテキストエリア、ラジオボタンなどがあります。フォーム部品を組み合わせることで、ログイン画面やお問い合わせ画面を作成することができます。

workフォルダに「5_FizzBuzzForm」フォルダを作成し、その中に「FizzBuzzForm.html」を作成しましょう。

`FizzBuzzForm.html`に、以下のコードを記述しましょう

``` FizzBuzzForm.html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title></title>
</head>
<body>
  <form>
    <p>最初の数字：<input type="text"></p>
    <p>最後の数字：<input type="text"></p>
    <p><input type="submit" value="送信"></p>
  </form>
</body>
</html>

```

- 送信側HTMLの修正
上記のコードでは、データの送信先や送信方法、変数名、送信する値といった情報を記述していませんでした。これらの情報をコードに追記すると、送信側のHTMLは次のようになります。

``` FizzBuzzForm.html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title></title>
</head>
<body>
  <!-- action属性, method属性を指定 -->
  <form action="FizzBuzzGet.php" method="get">
    <!-- name属性を指定 -->
    <p>最初の数字：<input type="text" name="startNum"></p>
    <!-- name属性を指定 -->
    <p>最後の数字：<input type="text" name="endNum"></p>
    <!-- name属性を指定 -->
    <p><input type="submit" name="submitBtn" value="送信"></p>
  </form>
</body>
</html>
```
このコードでは、`FizzBuzzGet.php`というファイルに`getメソッド`で入力データを送信するように指定しています。データを受け取る`FizzBuzzGet.php`はまだ作成していませんので、「送信ボタン」を押すとエラーが出ます。`FizzBuzzGet.php`がないからです。


- GETリクエストを受け取って結果を表示するPHPファイルを作成

`FizzBuzzGet.php`というファイルを、5_FizzBuzzFormフォルダ内に作成しましょう

`FizzBuzzGet.php`に以下のコードを記述しましょう
``` FizzBuzzGet.php
<?php
 
$startNum = $_GET["startNum"];
$endNum = $_GET["endNum"];
 
// 先ほどのループ文
for ($i = $startNum; $i <= $endNum; $i++) {
    if ($i % 15 === 0) {
        echo 'FizzBuzz';
    } elseif ($i % 3 === 0) {
        echo 'Fizz';
    } elseif ($i % 5 === 0) {
        echo 'Buzz';
    } else {
        echo $i;
    }
    echo '</br>';
}
 
?>
 
```

::: note alert
このままではセキュリティ的に良くないので気をつけて下さい)
:::

::: note
解説
\\$_GET(GET変数) は、HTTP GET メソッドでURLパラメータとして送信される値を取得する変数（配列変数）で、連想配列で使用します。 PHPの定義済み変数(=スーパーグローバル変数)の1つです。
送信された値は\\$_GETに配列で入ってきます。キーはinputのname属性の値です。
URLを確認してみると、inputに入力した値が`example.php?startNum=値&endNum=値`のように表示されていると思います。formタグのmethod属性をgetにして送信すると、URLにパラメータとして表示され、それを$_GETで受け取ることができます。
:::

::: note
解説2
指定した範囲のFizzBuzzが表示さました。
10万くらいまでは問題なく表示できるかと思います。
人間では途方に暮れるような膨大な作業でもコンピュータなら一瞬で処理していまします。
コンピュータの得意なことは、同じことを何回も（文句を言わず）繰り返すことです。
逆に1度きりの計算などは不向きです。ですので、以外にも数学者はコンピュータを使わないそうです。
:::


::: note warn
課題1
西暦和暦変換プログラムを作成してください

![Screen Shot 2023-01-04 at 0.20.59.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/dbfdec1b-48c8-bc0d-3773-65bc00ec9ed7.png)
```
各元号は、下記の年月日から始まります
    昭和元年（大正15年）12月25日
    平成元年（昭和64年）1月8日
    令和元年（平成31年）5月1日
```
:::

::: note warn
課題2
今年があと何日あるかを本日の日付から算出して
「今年はあと○○日」
と出力するプログラムを作ってください。

例)今日が2022年12月30日なら「今月はあと2日」と出力する
:::


::: note warn
課題3
和暦を西暦に変換するプログラムを作成してください

```
各元号は、下記の年月日から始まります
    昭和元年（大正15年）12月25日
    平成元年（昭和64年）1月8日
    令和元年（平成31年）5月1日
```

:::

::: note warn
課題（Level4）
5科目のテストの点数が格納されている配列変数scoresがあります。
```
  $scores = array('国語' => 87, '数学' => 86, '英語' => 70, '理科' => 73, '社会' => 80);

```
このscoresを引数に受け取って、国語・数学・英語の3科目の平均点を返す関数を作成してください。

:::


::: note warn
課題（Level4）
複利計算機を作成する
:::



::: note warn
課題（Level5）
cssでフロントを整える
:::


::: note warn
課題（Level7）
tailwindでフロントを整える（1日目の課題）

```html
<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <title></title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>

<body>
  <form action="FizzBuzzGet.php" method="get" class="md:w-1/3 m-20">
    <div class="md:flex md:items-center mb-6">
      <div class="md:w-1/3">
        <label class="block text-gray-500 font-bold md:text-right mb-1 md:mb-0 pr-4" for="inline-full-name">
          最初の数字：
        </label>
      </div>
      <div class="md:w-2/3">
        <input
          class="bg-gray-200 appearance-none border-2 border-gray-200 rounded w-full py-2 px-4 text-gray-700 leading-tight focus:outline-none focus:bg-white focus:border-purple-500"
          id="inline-full-name" type="text" name="startNum" value="1">
      </div>
    </div>
    <div class="md:flex md:items-center mb-6">
      <div class="md:w-1/3">
        <label class="block text-gray-500 font-bold md:text-right mb-1 md:mb-0 pr-4" for="inline-full-name">
          最後の数字：
        </label>
      </div>
      <div class="md:w-2/3">
        <input
          class="bg-gray-200 appearance-none border-2 border-gray-200 rounded w-full py-2 px-4 text-gray-700 leading-tight focus:outline-none focus:bg-white focus:border-purple-500"
          id="inline-full-name" type="text" name="endNum" value="99">
      </div>
    </div>
    </div>
    <div class="md:flex md:items-center">
      <div class="md:w-1/3"></div>
      <div class="md:w-2/3">
        <button
          class="shadow bg-purple-500 hover:bg-purple-400 focus:shadow-outline focus:outline-none text-white font-bold py-2 px-4 rounded"
          type="submit">
          送信
        </button>
      </div>
    </div>
  </form>
</body>

</html>
```
:::


::: note warn
課題（Level7）
動物占いプログラムを作成してください。
※ 配列の操作、VSCodeのショートカットを駆使して〜
https://mama-search.com/2799.html

:::

::: note warn
課題（Level7）
動物占いプログラムを関数を使って作成してください。

``` php
<?php

$dob = $_GET["dob"];

function getAnimal($dob)
{
  return ’TORA’;
}

$animal = getAnimal($dob)
echo $animal;
```
:::




# 番外編（未完🍊）

https://ja.wikipedia.org/wiki/2%E3%81%A1%E3%82%83%E3%82%93%E3%81%AD%E3%82%8B
https://find.2ch.sc/?STR=%92%86%93c%93%D6%95F&TYPE=TITLE&x=0&y=0&BBS=ALL&ENCODING=SJIS&COUNT=50
https://hayabusa3.2ch.sc/test/read.cgi/mnewsplus/1672477950/0-


[【Docker入門】初心者向け！Dockerの基本を学んでコンテナ型の仮想環境を作ろう！](https://www.youtube.com/watch?v=B5tSZr_QqXw)


- 22chでemailを入力して、emailに届いたリンクをクリックした投稿だけが表示される
[【Laravel Sail】会員登録時にメールを送信する機能を実装する](https://qiita.com/itaitasan/items/d9b70156139365c575b9)
[Laravelでメール送信を行う方法を紹介](https://migisanblog.com/laravel-mail-send/)



[【React / Laravel / AWS Lambda】ポートフォリオ (カンバン方式のタスク管理アプリ) を作成しました。](https://qiita.com/zuka-e/items/9a985f0dd5db21bc48d7)

[https://capture.dropbox.com/coiwGXx7Gq5KOinC](https://y-ohgi.com/2019-aws-handson/ecs/docker-compose/)
![Screen Shot 2023-01-04 at 0.40.42.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/484172/54285e0a-2bdc-8b51-80c7-a0a28be6d30d.png)


[アプリケーションを EC2 の docker 上で起動するための git と docker の設定手順](https://hackerdemy.com/2020/09/11/ec2-docker-setting/)
