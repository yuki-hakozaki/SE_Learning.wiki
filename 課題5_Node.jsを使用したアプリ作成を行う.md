## 5回目課題内容
Node.jsを用いてTodoアプリを作成する。
- サーバーサイドはTypescriptを用い、API形式で作成する。
- フロントエンドはReact.jsを用いる。


## 課題の狙い
Node.jsは、JavaScriptをサーバーサイドで実行するための環境であり、MiMAPの構成やCMSv1のGUIツールとして使用されている。ここではTypescriptやReactなどのNodeモジュールの扱いを学ぶことで、社内システムやアプリ開発の基礎を習得する。

## 実施環境、ツール
- Windows10 x64 OS　または　Ubuntu 22.04.2 OS
- Visual Studio Code 1.80.1 
- Node.js　18.16.0
    - Typescript 5.1.6
    - React 18.2.0

## 実施内容


### 1. Node.jsのインストール

- windowsの場合
    - Node.jsの公式サイト(https://nodejs.org/ja/download) へアクセスし、Windows用の推奨版(LTS)をダウンロード、インストールする。
    - インストール途中に出てくる「Tools for Native Modules」については、チェックを入れなくて良い。<p>
- Ubuntuの場合
    - ターミナルを開き、`sudo apt install nodejs`および`sudo apt install npm`を実行する。
    - `npm`は`Node Package Manager`の略であり、Node環境に様々なモジュールをインストールする際に使われる。基本的にNodeをインストールした際に併せてインストールされるが、稀にそうでないことがある。

<p>

どちらの場合でも、手順完了後に`node --version`および`npm --version`を実行すると、インストールできたかどうかを確認できる。

<br>

### 2. 開発環境の構築
ターミナルを開き、`npm install -g yarn `を実行する。Ubuntuの場合はsudoで実行する。
- `yarn`は`npm`と同じく、Nodeのパッケージマネージャーである。しかし、ダウンロード速度が早く、各モジュールのバージョン違いによる依存関係を自動で修正してくれる上位互換のため、基本的にはこちらを使ってモジュールをインストールする。<span style="font-size: 70%;">では何故npmをインストールしたかと言えば、yarnをインストールするのに必要なため。chromeをインストールするのに一度IEを使うようなもの。<span>
- ここでは、`yarn`をグローバルパッケージとしてインストールした。そのため、全てのディレクトリで`yarn`を使用可能になる。モジュールのインストールには、ローカルの開発環境に行うものと、`yarn`のようにグローバルに行うものの2種類があるが、それについては後述する。


<br>

__バックエンド環境の構築__


任意の場所に開発用のディレクトリを作成する。今回は「React」というフォルダーを作成し、さらにそこへ「back」というフォルダーを作成する。
- 初めにCUIで「back」ディレクトリに行き、そこで`yarn init -y`をコマンドで実行する。それにより、そのディレクトリをNodeのバックエンド開発環境として初期化する。
- コマンド実行後、nodeのパッケージを管理する「package.json」が、以下の内容で生成される。`name`の欄は、ディレクトリ名に準ずる。

```JSON
{
  "name": "back",
  "version": "1.0.0",
  "main": "index.js",
  "license": "MIT"
}
```

<br>

この環境に、NodeモジュールとしてTypescriptをインストールする。
- CUIで`yarn add typescript`を実行する。すると、package.jsonに「dependencies」という項目が追加され、その下に「typescript」が追加される。
- また、backディレクトリに「node_modules」というファイルが新たに作成されており、中にTypescriptの設定ファイルが追加されている。これにより、バックエンド開発環境にTypescriptを導入することができた。
    - Ubuntuで、古いバージョンのNodeがインストールされたことでTypescriptのインストールに失敗することがある。その場合は`sudo npm install -g n`を実行し、次いで`sudo n latest`を実行する。それにより最新版のNodeがインストールされるので、一旦ターミナルを再起動し、`node -v`でバージョンが新しくなっていることを確認する。

```JSON
{
  "name": "back",
  "version": "1.0.0",
  "main": "index.js",
  "license": "MIT",
  "dependencies": {             ←ここにパッケージ情報が追加されていく。
    "typescript": "^5.1.6"
  }
}
```
<br>

上記のように、yarnを用いてモジュールをインストールする際は、`yarn add モジュール名`をコマンドで実行する。

- この時、`yarn global add モジュール名` のようにグローバル指定オプションをつけると、yarn自身をインストールした時のようにグローバルモジュールとして使用可能になる。
- ただしグローバルインストールをすると、開発環境によってモジュールのバージョンを使い分けることが出来なくなり、意図的に過去のバージョンを使いたい場合などに不便になるので、基本は行わない。

<br>

最後に、Typescriptの初期設定を行う。CUIを開き、`npx tsc --init`を実行する。すると、「tsconfig.json」というファイルが生成される。これはTypescriptの設定ファイルで、tsファイルをjsファイルにコンパイルする際のモジュールのインポート方法などに関わる。以上で、バックエンドの環境構築が完了する。


<br>

__フロントエンド環境の構築__

ターミナルを開き、「React」ディレクトリに移動する。そこで`npx create-react-app front --template typescript`を実行する。
- これにより「front」というフォルダーが生成され、そこにReactを使用する上で必要となるモジュールが自動でインストールされる。またpackage.jsonやtsconfig.jsonも自動生成される。
- `npx`コマンドは`npm`の派生形で、「モジュールをインストールせずに一度だけ実行したい」時に使用する。なので、`npm install create-react-app`を実行した後に`reate-react-app front --template typescript`を実行しても同じことが起こるが、今回のように一度だけ使用したい場合はnpxの方が手っ取り早い。
- また、今回はオプションで`--template typescript`を指定している。これはReactによる開発で「tsxファイル」を使用できるようにする為である。(後述)

<p>

最後に、frontディレクトリでCUIを起動し、`npm start` を実行する。その後、localhost:3000でReactのデモ画面が起動すれば、フロントエンドの環境構築が完了する。

<br>

### 3. アプリ開発

<br>

__基本的な概念__

実際にAPI形式のアプリを作成していく。APIとは、極めて簡単に言えば「アプリ内で何らかのデータをやり取りする仕組み」の事である。まずは簡単な例として、乱数を生成するアプリを作成する。

- 適当な階層に「number」というフォルダーを作成し、そこで`yarn init -y`を実行する。
- 続けて、`yarn add express`を実行する。expressはWebアプリ作成のためのフレームワークであり、Pythonで言う所のFlaskに相当する。
- 同じ階層で、サーバーサイド、フロントエンドとして以下の2つのコードを作成し、保存する。

<details><summary>index.js(サーバーサイド)</summary><div>

```Javascript

const express = require('express');
const app = express();

// 静的ファイルの提供設定
app.use(express.static('public'));


// ルートディレクトリへのGETリクエストに対する処理
app.get('/', (req, res) => {
    res.sendFile(__dirname + '/index.html');
  });
  //__dirnameは現在のプロジェクトファイルを示す。ここではindex.htmlを読み込む。


// APIのルートエンドポイント
app.get('/random', (req, res) => {
  const randomNumber = Math.floor(Math.random() * 10000) + 1;
  // リクエストを受けた場合、1~10000の間で乱数を生成する。
  const responseData = {
    randomNumber: randomNumber
  };
  res.json(responseData);
  // 乱数をjson形式で渡す
});


// サーバーを起動する
app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

</div></details>


<details><summary>index.html(フロントエンド)</summary><div>

```html
<!DOCTYPE html>
<html>
<head>
  <title>乱数生成</title>
</head>
<body>
  <h1>乱数生成</h1>
  <button id="generateButton">生成</button> 
  <div id="randomNumber"></div>
  <!-- ボタンを配置し、randomNumberに表示 -->

  <script>
    // 乱数生成ボタンがクリックされたときの処理
    document.getElementById('generateButton').addEventListener('click', function() {
      // APIエンドポイントにリクエストを送信
      fetch('/random')
        .then(response => response.json())
        .then(data => {
          // レスポンスから乱数を取得して表示
          document.getElementById('randomNumber').textContent = '乱数: ' + data.randomNumber;
        })
        .catch(error => {
          console.error('Error:', error);
        });
    });
  </script>
</body>
</html>
```
</div></details>
<p>

- ターミナルを開き、`node index.js`を実行する。Javascriptで作成されたサーバーは、`node ファイル名.js`を実行することで起動できる。
- アプリがlocalhost:3000で起動するので、アクセスする。生成ボタンを押すと、ランダムに数字が表示される。<p>

この時、ブラウザのコンソール(F12キー)を開き、「ネットワーク」をタブを選択して生成ボタンを押すと、「random」という名のファイルが生成される。それをクリックし、右側の「Responce/応答」タブを表示すると、現在の乱数が保存されているJSONデータを閲覧することが出来る。<p>

- このアプリでは、サーバーサイドで生成した乱数を、JSONデータという形に変換し、フロントエンドとやり取りをしている。このように、アプリの内部で何らかのデータのやり取りを行う仕組みを「API」と呼ぶ。

<br>
<br>

__API形式を用いたTodoアプリの作成__

次に、実際にAPI形式のTodoアプリを作成する。ここでは一旦、Reactを使わないパターンで作成する。

ここにディレクトリ作成、モジュールのインストール、折りたたみコード



<br>
<br>
<br>
-- 以下、筥崎が最初に取り組んだ際の所感 --

## 学習したこと、理解できたこと


## 残課題


## 検討事項


## 所感、メモ


## 参考サイト

