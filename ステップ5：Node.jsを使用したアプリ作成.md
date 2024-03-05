## 本課題内容
Node.jsは、JavaScriptをバックエンドで実行するための環境であり、MiMAPの構成やCMSv1のGUIツールとして使用されている。ここではTypescriptやReactなどのNodeモジュールの扱いを学び、ライブラリを用いたアプリ開発の基礎を習得する。

今回もTodoアプリ作成を通して理解を深める。要件は以下の通りである：
- バックエンドはTypescriptを用い、API形式で作成する。
- フロントエンドはReact.jsを用いる。

<br>
<br>


## 実施環境、ツール
- Windows10 x64 OS　または　Ubuntu 22.04.2 OS
- Visual Studio Code 1.80.1 
- Node.js　18.16.0
    - Typescript 5.1.6
    - React 18.2.0

<br>
<br>

## 到達目標
- Typescriptの記述方法、およびReactの使い方(TSXの記述方法やコンポーネントの作り方)について理解する。

<br>
<br>

## 実施内容
※コードが上手く動かない時は、コード内のコメントを全て削除してから種々の操作を実行してください。

<br>


### 1. Node.jsのインストール

Node.jsはJavascriptの実行・開発環境であり、主にフロントエンドで使われるJavascriptをバックエンドでも使用できるようにするためのフレームワークである。豊富なモジュールが存在し、今後出てくるTypescript、React、Expressなどは全てNode.jsのモジュールである。

- windowsの場合
    - Node.jsの公式サイト(https://nodejs.org/ja/download) へアクセスし、Windows用の推奨版(LTS)をダウンロード、インストールする。
    - インストール途中に出てくる「Tools for Native Modules」については、チェックを入れなくて良い。
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/77c77ef4-ba44-44d3-8fa7-1a7d3bef925c)


<br>

- Ubuntuの場合
    - ターミナルを開き、`sudo apt install nodejs`および`sudo apt install npm`を実行する。
    - `npm`は`Node Package Manager`の略であり、Node環境に様々なモジュールをインストールする際に使われる。基本的にNodeをインストールした際に併せてインストールされるが、稀にそうでないことがあるので、念のため手動でもインストールする。

<br>

どちらの場合でも、手順完了後に`node --version`および`npm --version`を実行すると、インストールできたかどうかを確認できる。

<br>
<br>

### 2. yarnのインストール

`yarn`は`npm`と同じく、Nodeのパッケージマネージャーである。しかし、ダウンロード速度が早く、各モジュールのバージョン違いによる依存関係を自動で修正してくれる上位互換のため、基本的にはこちらを使ってモジュールをインストールする。

- ターミナルを開き、`npm install -g yarn `を実行することで、`yarn`をインストールする。Ubuntuの場合はsudoで実行する。
- `-g`オプションをつけることで、グローバルパッケージとしてインストールする。これにより、全てのディレクトリで`yarn`を実行可能になる。
- モジュールのインストールには、ローカルの開発環境に行うものと、`yarn`のようにグローバルに行うものの2種類があるが、それについては後述する。

<br>
<br>

### 3. バックエンド環境の構築
任意の場所に開発用のディレクトリを作成する。今回は「React」というフォルダーを作成し、さらにそこへ「back」というフォルダーを作成する。
- CUIで「back」ディレクトリに行き、そこで`yarn init -y`をコマンドで実行する。それにより、そのディレクトリをNodeのバックエンド開発環境として初期化する。
- コマンド実行後、nodeのパッケージを管理する「package.json」が、以下の内容で生成される。`name`の欄は、ディレクトリ名に準ずる。

```JSON
{
  "name": "back",
  "version": "1.0.0",
  "main": "index.js",
  "license": ""
}
```
- 次に、NodeモジュールとしてTypescriptをインストールする。CUIで`yarn add typescript`を実行すると、package.jsonに「dependencies」という項目が追加され、その下に「typescript」が追加される。

```JSON
{
  "name": "back",
  "version": "1.0.0",
  "main": "index.js",
  "license": "",
  "dependencies": {             ←ここにパッケージ情報が追加されていく。
    "typescript": "^5.1.6"
  }
}
```
- 同時に、backディレクトリに「node_modules」というフォルダが新たに作成される。これは、インストールしたNodeのモジュールの設定ファイルを格納するフォルダであり、この時点では中にTypescriptのファイルのみが追加されている。

- 最後に、Typescriptの初期設定を行う。CUIを開き、`npx tsc --init`を実行する。すると、「tsconfig.json」というファイルが生成される。これはTypescriptの設定ファイルで、Javascriptへコンパイルする際のモジュールのインポート方法などに関わる。以上で、バックエンドの環境構築が完了する。

<br>
<br>

<details><summary>モジュールのインストールについて</summary><div>

---

<br>

- 上記のように、yarnを用いてモジュールをインストールする際は、`yarn add モジュール名`をコマンドで実行する。

- この時、`yarn global add モジュール名` のようにグローバル指定オプションをつけると、yarn自身をインストールした時のようにグローバルモジュールとして使用可能になる。
- モジュールをグローバル化すると、全てのディレクトリでそのモジュールが使用可能になる一方で、そのモジュールは単一のバージョンしか使用できなくなる。
- 実際の開発においては、複数のモジュール間の相性の問題を考慮し、意図的にモジュールのバージョンを使い分けることがある。
    - 例えば、モジュールA、B、Cの3つがあったとして、Bはバージョン1のAとしか動かないが、Cはバージョン2のAとしか動かないという事があるかも知れない。その場合、Aをグローバルインストールしていると、どちらか一方の環境でしかAを使えなくなるため、厄介である。
- そのため、上記のyarnやこれより先の課題で登場する「PM2」や「AWS CDK」など、基本的にシステム全体で使うことが想定されるモジュールのみをグローバルインストールし、それ以外は個別の環境にインストールするというのがセオリーである。
- また、yarnとnpmは別のディレクトリでモジュールを管理するため、デフォルトではyarnでインストールしたグローバルモジュールがCUI上で実行できないことがある。その場合は、yarnが管理しているディレクトリパスをプログラム実行環境変数に登録する必要がある。

<br>

 Windowsの場合：

 - コマンドで`yarn global bin`を実行し、出てきたパスをコピーする。
 - 検索バーから「システム環境変数の編集」を検索・表示し、「環境変数」をクリックする。
 - ユーザー環境変数、もしくはシステム環境変数のどちらかで「Path」を選択し、「編集」をクリックする。
 - 「新規」をクリックし、コピーしたパスを張り付けて「OK」をクリックする。 

<br>

Ubuntuの場合：

- ターミナルで`yarn global bin`を実行し、出てきたパスをコピーする。
- ホームディレクトリ直下の「.bashrc」ファイルを開く。　
- 末尾に以下の文字列を追記し、保存する。
```
export PATH="$PATH:出てきたパス"
```

---
</div></details>

<br>
<br>

### 4. フロントエンド環境の構築

ターミナルを開き、「React」ディレクトリに移動する。そこで`npx create-react-app front --template typescript`を実行する。
- これにより「front」というフォルダーが生成され、そこにReactを使用する上で必要となるモジュールが自動でインストールされる。またpackage.jsonやtsconfig.jsonも自動生成される。
- `npx`コマンドは`npm`の派生形で、「モジュールをインストールせずに一度だけ実行したい」時に使用する。
- また、今回はオプションで`--template typescript`を指定している。これはReactによる開発で「tsxファイル」を使用できるようにする為である。(後述)
- 最後に、frontディレクトリでCUIを起動し、`npm start` を実行する。localhost:3000でReactのデモ画面が起動すれば、フロントエンドの環境構築が完了する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/64920cc0-a66d-4dbb-9fff-4a4f5aaa178b)


<br>
<br>

### 5. API形式のアプリ開発
__i. [乱数生成アプリ](https://github.com/yuki-hakozaki/SE_Learning/tree/main/%E8%AA%B2%E9%A1%8C5/%E4%B9%B1%E6%95%B0%E7%94%9F%E6%88%90%E3%82%A2%E3%83%97%E3%83%AA)__

APIとは「Application Programming Interface」の略称であり、一般的にはソフトウェア間の通信を容易にするためのツールやプロトコルを指す。アプリ開発の文脈で言えば、APIはWeb APIを指すことが多い。これは、フロント・サーバー間でデータをやり取りするためのインターフェースであり、データ形式にはJSONやXMLが一般的に用いられる。

- 概念の理解のため、まずは簡単な例として乱数生成アプリを作成する。4.で作成した開発環境は一旦使わない。
- 適当な場所に「number」というフォルダーを作成し、そこで`yarn init -y`を実行する。
- 続けて、`yarn add express`を実行する。expressはWebアプリ作成のためのフレームワークであり、Pythonで言う所のFlaskに相当する。
- 同じ階層で、バックエンド、フロントエンドとして以下の2つのコードを作成し、保存する。

<details><summary>index.js(バックエンド)</summary><div>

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
- アプリがlocalhost:3000で起動するので、アクセスする。生成ボタンを押すと、ランダムに数字が表示される。
- このアプリでは、フロントからリクエストを受けたサーバーが乱数を生成し、それをJSONデータに変換してフロントエンドに返す仕組みとなっている。
- ブラウザのコンソール(F12キー)を開き、「ネットワーク」をタブを選択して生成ボタンを押すと、「random」という名のファイルが生成される。それをクリックし、右側の「Responce/応答」タブを表示すると、現在の乱数が保存されているJSONデータを閲覧することが出来る。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/3b44b532-4dc9-4db7-b9b5-c56c4c0fbb5d)

---




<br>

__ii. [Todoアプリ(React未使用)](https://github.com/yuki-hakozaki/SE_Learning/tree/main/%E8%AA%B2%E9%A1%8C5/API%E5%BD%A2%E5%BC%8F%E3%81%AETodo%E3%82%A2%E3%83%97%E3%83%AA(React%E6%9C%AA%E4%BD%BF%E7%94%A8))__

次に、実際にAPI形式のTodoアプリを作成する。

- 適当な場所に「Todo_API」というフォルダーを作成し、そこで`yarn init -y`を実行する。
- モジュールとして、`express`, `multer`, `uuid`, `typescript`をインストールし、`npx tsc --init`を実行する。
- 続けて、`@types/express`, `@types/multer`, `@types/uuid` をインストールする。これは各モジュールのTypescriptにおける型定義であり、TypescriptからJavascriptにコンパイルする際に必要となる。本番環境では使用しない(サーバーはJavascriptで稼働する)ため、`--dev`オプションをつけてインストールする。例：`yarn add @types/express --dev`
- 「Web」というフォルダーを作成し、その中にフロントエンドとして「index.html」ファイルを作成。以下のコードを記述する。


<details><summary>index.html(フロントエンド)</summary><div>

  ```HTML
  <!DOCTYPE html>
  <html lang="ja">
  <head>
      <meta charset="UTF-8">
      <title>TODOリスト</title>
  <body>
      <h1>TODO List</h1>
      <div>
          <ul id="todo-container"></ul>
          <input id="new-todo-item-title"><button id="new-todo-item-add-button">Add</button>
      </div>

      <script>
          // APIからTODOリストを取得して描画する関数
          async function fetchTodoList() {
              // 非同期関数 fetchTodoListを定義
              return fetch('./api/v1/list') 
              // fetch関数を使って、指定されたURL（'./api/v1/list'）にリクエスト。メソッドの指定が無い場合はGETでアクセスする。
                  .then((response) => response.json()) 
              // アクセスに成功すると、サーバーが現在のTodoリストをJSON形式で返してくるので、それをJSONとして解析する。
                  .then((todoList) => {
                      renderTodoList(todoList);
              // 引数todoListでrenderTodoList関数を呼び出し、前の行で受け取ったJSONデータを画面に描画
                  })
          }

      // TODOリストを描画する機能
          function renderTodoList(todoList) {
          // renderTodoList関数を引数todoListで定義。todoListは、サーバーから送られてきたタスク一覧のJSON。
              const todoContainer = document.querySelector('#todo-container');  
              //IDが"todo-container"であるHTML要素を取得(<ul id="todo-container"></ul>つまりタスクリスト)し、todoContainer変数に格納

              const deleteButtonList = todoContainer.querySelectorAll('.delete-button');
              // 表示されている全てのタスク削除ボタンを選択し、deleteButtonListとして定義
              deleteButtonList.forEach((button) => button.removeEventListener('click', deleteButtonListener));
              // 削除ボタンと「deleteButtonListener」関数の紐づけを解除する。
  
              const checkboxList = todoContainer.querySelectorAll('.checkbox');
              // 表示されているすべてのチェックボックスを選択し、checkboxListとして定義
              checkboxList.forEach((checkbox) => checkbox.removeEventListener('change', checkboxListener));
              // チェックボックスと「checkboxListener」関数の紐づけを解除する。
    
              todoContainer.innerHTML = '';
              // todoContainer(タスクリスト)の中身を空にする。ここまでのメソッドで、以前のtodoListを一旦消去する。

              // サーバーから送られてきたtodoListを元に、HTMLを(再)構築する。
              for(const item of todoList) { 
                  // todoList内のアイテムを定義
                  const li = document.createElement('li');               // ここではリスト<li>を作成

                  const label = document.createElement('label');         // 同様に、<label>を作成

                  const checkbox = document.createElement('input');      // 同様に、<input>を作成
                  checkbox.classList.add('checkbox');                    // <input>にclass='checkbox'を付与
                  checkbox.type = 'checkbox';                            // <input>にtype="checkbox"を付与。これによりチェックボックスを表示。
                  checkbox.checked = item.done;                          // チェックボックスの状態と、タスクのdoneプロパティを関連付ける。チェックが入っている場合はtrue。
                  checkbox.dataset.id = item.id;                         // チェックボックスとタスクのidを関連付ける。
                  checkbox.addEventListener('change', checkboxListener); // チェックボックスにイベントリスナーを登録する。チェックボックスが押され、状態が変化すると、checkboxListener関数が実行される

                  const text = new Text(item.title);                     // タスク内容をテキストとして定義

                  const deleteButton = document.createElement('button'); // 削除ボタンの為の<button>を作成
                  deleteButton.innerText = 'Delete';                     // ボタンの内部テキストを`Delete`に設定
                  deleteButton.classList.add('delete-button');           // ボタンにclass="delete-button"を付与
                  deleteButton.dataset.id = item.id;                     // ボタンとタスクのidを関連付ける。
                  deleteButton.addEventListener('click', deleteButtonListener); // ボタンにイベントリスナーを登録する。ボタンを押すとdeleteButtonListener関数が実行される。

                  label.appendChild(checkbox);
                  label.appendChild(text);
                  label.appendChild(deleteButton);
                  // ラベルタグ内部にチェックボックス、タスク内容、削除ボタンを従属させる


                  li.appendChild(label);
                  // リストタグに先ほどのラベルを追加する


                  todoContainer.appendChild(li);
                  // TODOリストにリスト要素を追加する
              }
          }        

          // チェックボックスが押され、値が変わったときに呼ばれる関数
          function checkboxListener(event) {
          //checkboxListener関数を引数eventで定義
              const checkbox = event.currentTarget;
              //event.currentTargetは、イベントが発生した要素、つまりチェックボックスそのものを指す。
              const id = checkbox.dataset.id;
              //checkbox.dataset.idはitem.idなので、変更されたチェックボックスのidを取得しidとして定義

              const body = new FormData();
              //定数 body という名前で FormDataを作成
              body.append('done', checkbox.checked.toString());
              //bodyに`done`というキーでcheckbox.checkedの値を文字列で挿入する。
              //checkbox.checkedは、アイテムのdoneプロパティ(item.done)。ただしこの引数はブール型なので、文字列型に変換する。
              //初めはitem.doneはfalseで生成されるが、チェックボックスが押された時点でitem.doneはtrueになる。


              fetch(`./api/v1/item/${id}`, { method: 'PUT', body })
              //指定されたIDを有するURLに対して、bodyをPUTで送信する。
                  .then(() => fetchTodoList());
                  //リクエストが成功したら、fetchTodoList関数実行し、最新のTODOリストを再取得して表示を更新する
          }

          // Deleteボタンを押したときに呼ばれる関数
          function deleteButtonListener(event) { 
          //deleteButtonListener関数を引数eventで定義
              const button = event.currentTarget;
              //event.currentTargetは、イベントが発生した要素、ここでは削除ボタンを表す。
              const id = button.dataset.id;
              //削除ボタンが押されたアイテムのitem.idを参照し、idとして定義

              fetch(`./api/v1/item/${id}`, { method: 'DELETE' })
              // DELETEメソッドでサーバーにアクセス
                  .then(() => fetchTodoList());
                  // 削除後にリスト更新
          }

          // Addボタンを押した際の機能
          async function postNewTodoItem(todoItem) {
          // 非同期関数 postNewTodoItemを定義する。引数todoItemだが、ここにはnewTodoAddButtonで取得したテキストボックスの内容(title)が代入される。

              const body = new FormData(); 
              //定数 body という名前で FormDataを作成。
              //FormData...サーバーにデータを送信する際に使用するオブジェクト。ユーザーが入力するフォームデータや、任意のデータをサーバーに送信可能。
              body.append('title', todoItem.title);
              //bodyに`title`というキーでtodoItemの値を挿入する。todoItemはテキストボックスの内容である。'title', todoItem.titleという表記は、todoItemの値は'title'というキーに紐づくことを意味する。
              return fetch('./api/v1/add', { 
                  method: 'POST', 
                  body
              //./api/v1/addのURLに対して、POSTでリクエストしbodyを送信する。
              // ただし、ここではbodyプロパティを”body”という変数で定義したために、例外的に変数を直接プロパティとして使用している。
              // 例えば、const foo = new FormData();　foo.append('title', todoItem.title);とした場合は、method: 'POST', body: 'foo'と書く必要がある。
              // この省略は、他のHTTPリクエストにおいても同様である。
              }).then((response) => response.json()); 
              //送信が成功したら、サーバーから送られてきたレスポンスをJSON形式で受け取る。
          }

          const newTodoItemTitleInput = document.querySelector('#new-todo-item-title');
          // 定数 newTodoItemTitleInput を定義。document.querySelectorは、HTMLのタグや、その中で定義されるクラス、idを参照し、
          // その要素を取得する構文である。ここではidが'new-todo-item-title'である要素を取得するので、
          // HTMLの<input>、すなわちタスク登録用テキストボックスとその内容を取得し、newTodoItemTitleInputに代入する。        

          const newTodoAddButton = document.querySelector('#new-todo-item-add-button');
          // 分かりにくいが、アプリの機能はここからスタートする。
          // 定数 newTodoAddButton を定義。idが'new-todo-item-add-button'である要素、つまりHTMLのAddボタンを要素として取得し、newTodoAddButton定数に代入する。
          // ただし、new-todo-item-add-buttonそのものはボタンであり、そのままでは機能を有さないので、下のaddEventListenerで機能を定義する。

          newTodoAddButton.addEventListener('click', (event) => {
              const title = newTodoItemTitleInput.value;
          // newTodoAddButtonに対し、addEventListenerで機能を追加する。今回は、Addボタンをクリックしたときに関数eventを実行する。
          // eventでは、まず定数 title に　newTodoItemTitleInputの内容(value)を代入する。            


              if(title) {
                  postNewTodoItem({title}).then((item) => fetchTodoList());
              // 内容が空欄でなければ、titleを引数としてpostNewTodoItem関数を実行する。関数が実行成功したら、fetchTodoList関数を実行し、更新されたリストを表示する。                
              }
          });

          // 初回データ読み込み
          fetchTodoList();
      </script>
  </body>
  </html>
  ```
  </div></details>

<br>

- 1つ上の階層に戻り、バックエンドとして「index.ts」ファイルを作成し、以下のコードを記述する。
- このコードは、JavascriptではなくTypescriptであり、拡張子も.jsではなく.tsとなっている。書き方はほぼJavascriptと同じだが、`interface TodoItem`の行で型指定を行う点が異なる。型指定を行うことで、エラーの早期発見や可読性・メンテナンス性の向上につながる。<br>
<details><summary>index.ts(バックエンド)</summary><div>

  ```Typescript

  import express, { Request, Response } from 'express'; // expressモジュールを読み込む
  import multer from 'multer'; // multerモジュールを読み込む
  import { v4 as uuid } from 'uuid'; // v4バージョン(ランダムID生成)でuuidモジュールを読み込む。

  const app = express(); // expressアプリを生成する
  app.use(multer().none()); // multerの使用宣言。ブラウザから送信されたデータを解釈する
  app.use(express.static('web')); // webフォルダの中身を公開する
  // リクエストとレスポンスの処理過程に必要となるモジュールは、app.useによる宣言が必要になる。

  interface TodoItem { // 各引数の型指定を行う。
      id: string;
      title: string;
      done: boolean;
  }

  const todoList: TodoItem[] = []; 
  // 定数 todoList を 型指定 TodoItem に従って定義


  app.get('/api/v1/list', (req: Request, res: Response) => {
  // http://localhost:3000/api/v1/list にアクセスしてきたときの処理。現在のTodoリストを渡す。
      res.json(todoList);
          // todoListをJSON形式で送信する
  });


  app.post('/api/v1/add', (req: Request, res: Response) => {
      // http://localhost:3000/api/v1/add にデータを伴ってアクセスしてきたときの処理。
      // テキストボックスの内容に固有idとdoneステータスを付与し、todoアイテムを作成する。その後、アイテムをリストに追加する。

      const todoData = req.body;
      // 変数todoDataにreq.body(HTTPリクエストのbodyデータのみ)を代入。.body指定することで主要なデータのみを取得する。
      // 指定なしだとメタデータなど余分な情報も含まれる。
      // ちなみにこのbodyは、フロント側でconstしたbodyとは異なる概念であるので注意。
      const todoTitle = todoData.title;
      //todoData(req.body)の中から、さらにtitleキーに紐づくデータ(タスクの内容)のみを抽出する。
      //このtitleは、フロント側の.append('title', todoItem.title);で定義したtitleと同じもの。    

      const id = uuid();
      // 各タスクごとに固有のidを生成する    

      const todoItem: TodoItem = {
      // 定数todoItemをリストとして定義し、型指定TodoItemに従って作成する。内容は、id、テキスト内容、状態の3つ。
          id,
          title: todoTitle,
          done: false,
      };
      
      todoList.push(todoItem);
      // 作成したtodoItemをtodoListに追加する。
      console.log('Add: ' + JSON.stringify(todoItem));
      // コンソールに追加した内容を出力する
      res.json(todoItem);
      // 追加した項目をJSON形式でクライアントに返す
  });


  app.delete('/api/v1/item/:id', (req: Request, res: Response) => {
  // http://localhost:3000/api/v1/item/:id にDELETEで送信してきたときに項目を削除する。:idの部分にはIDが入る
  // 例えば、http://localhost:3000/api/v1/item/cc7cf63c-ccaf-4401-a611-f19daec0f74eにDELETEメソッドでアクセスすると、
  // idがcc7cf63c-ccaf-4401-a611-f19daec0f74eのものが削除される。
      const index = todoList.findIndex((item) => item.id === req.params.id);
      // .findIndexメソッドにより、URLの:idと同じIDを持つ行をtodoListから検索。flaskのilocと似ている。
      if (index >= 0) {
      // 項目が見つかった場合の処理(見つからなかった場合は-1を返すので、0以上となっている)        
          const deleted = todoList.splice(index, 1);
          // .spliceメソッドにより、todoListのindexの位置にある項目を1つ削除。
          // ここでは、deletedを定義するだけでなく、その先の処理も実行している。つまりdeletedをどこかで呼び出さなくとも、ここで項目の削除が行われる。
          console.log('Delete: ' + JSON.stringify(deleted[0]));
          // 削除した項目をコンソールで表示
      }
      // ステータスコード200:OKを送信
      res.sendStatus(200);
  });

  app.put('/api/v1/item/:id', (req: Request, res: Response) => {
  // http://localhost:3000/api/v1/item/:id にPUTで送信してきたときに項目を編集する。:idの部分にはIDが入る
      const index = todoList.findIndex((item) => item.id === req.params.id);
      // DELETE同様に、URLの:idと同じIDを持つ行をtodoListから検索
      if (index >= 0) {
          const item = todoList[index];
          // 項目が見つかった場合、URLと同じidを持つ行のデータを取得し、引数itemに代入する        
          if (req.body.done) {
              item.done = req.body.done === 'true';
          // フロントから送られてきた'req.body.done'プロパティと、'true'を厳密に評価する。(左からではない)
          // もしreq.body.doneがtrueだった場合、item.doneもtrueになり、その状態がサーバー側でも保存される。
          // 仮にチェックボックスが外れ、req.body.doneがfalseになった場合は、item.doneもfalseになる。            
          }
          console.log('Edit: ' + JSON.stringify(item));
          // 編集後の項目をコンソールに出力
      }
      // レスポンスとしてHTTPステータスコード200を送信
      res.sendStatus(200);
  });

  app.listen(3000, () => console.log('Listening on port 3000'));
  // サーバーをローカルホストのポート3000で起動。

  ```

  </div></details>

<br>

- 実際にこのファイルを用いてサーバーを起動する際には、jsファイルにコンパイルし、Javascriptとして実行する必要がある。ターミナルを開き、`npx tsc index.ts`を実行すると、.tsファイルを.jsファイルへコンパイルできる。

<br>

<details><summary>コンパイルエラーが起きた場合</summary><div>
<br>

- 上記コマンドを実行する際、恐らく高確率で`This module is declared with 'export =', and can only be used with a default import when using the 'esModuleInterop' flag.`というエラーが発生する。多くの記事では、これはtsconfig.jsonの`esModuleInterop`フラグをTrueにすることで解決できると記されているが、何故かこの環境では既に当該項目がTrueになっているにも関わらず上記エラーが頻出した。その場合は、一次的な解決策として`tsc`コマンド実行時に直接`esModuleInterop`フラグを指定することでコンパイルできる。しかし、根本的な原因は不明。例：`npx tsc --esModuleInterop index.ts`
</div></details>

<br>

- 最後に、`node index.js`を実行する。ターミナル画面に`Listening on port 3000`が表示されればサーバーの起動に成功しており、ブラウザからlocalhost:3000にアクセスすることでアプリを起動できる。

<br>


<br>

---

<br>

__iii. [Todoアプリ(React使用)](https://github.com/yuki-hakozaki/SE_Learning/tree/main/%E8%AA%B2%E9%A1%8C5/API%E5%BD%A2%E5%BC%8F%E3%81%AETodo%E3%82%A2%E3%83%97%E3%83%AA(React))__

続いて、Reactを使用して上記のアプリを再構成する。Reactの特徴は、フロントエンドの機能をいくつかのコンポーネント(構成部分)に分割し、それを入れ子構造にして使う事が出来る点にある。それにより、コードの開発単位を機能ごとにブロック化することができ、可読性や保守性の向上に繋がる。
- 「開発環境の構築」で作成した「front」のpackage.jsonに、`multer`, `uuid`, `cors`, `sqlite3`を`yarn add`でインストールする。
- `React/front/src`フォルダを開き、「App.tsx」「index.tsx」「reportWebVitals.ts」以外のフォルダを削除する(それら以外は、今回は使用しない)。
- 「index.tsx」を開き、`import './index.css';`の行を削除する。index.cssは削除したため、この行を削除しないとインポートエラーが起こる。
- srcフォルダの中に新たに「Todolist.tsx」「TodoItem.tsx」「NewTodoItemForm.tsx」ファイルを作成する。
- 下記の4つのコードを記述する。これらは、ii.のindex.htmlを機能ごとに4つのコンポーネントに分割したものである。「App.tsx」に関しては、既存のものを上書きする。

<details><summary>App.tsx：<p>&nbsp;&nbsp;&nbsp;&nbsp;各URLのエンドポイントにそれぞれのメソッドでリクエストする機能、および各ボタン、チェックボックスを押した際の処理</summary><div>

```tsx
import React, { useState, useEffect } from 'react';
import ReactDOM from 'react-dom';
import TodoList from './TodoList';
import NewTodoItemForm from './NewTodoItemForm';
// 初めに、使用するモジュールと子コンポーネントをインポートする。

interface TodoItem {
  id: number;
  title: string;
  done: boolean;
}
// Typescriptの機能に基づき、オブジェクトに対して型指定を行う。

const App = (): JSX.Element => {
  // メインコンポーネントである"App"を定義

  const [todoList, setTodoList] = useState<TodoItem[]>([]);
  // useStateを用いて、変数todoListを定義。初期値は空欄で、型はTodoItemに従う。そのため、この変数はid, title, doneの3要素を持つ。
  // setTodoListは、todoListを更新するための関数であり、別のブロックでsetTodoListが実行されると、その結果は自動的にtodoListへ格納される。
  // useStateの構文は、形式的にconst [変数名, set変数名] = useState()という形をとる。

  useEffect(() => {
    fetchTodoList();
  }, []);
  // useEffectは、useStateが完了した後に実行される関数を定義する。この場合はfetchTodoListを実行する。
  // ただし、ここでは第二引数(useEffectを実行するトリガー変数)が空欄なので、全体で1回しか実行されない。
  // 例えば第二引数に[todoList]と入力すると、todoListが変化するたびにuseEffectが実行されるようになる。

  const fetchTodoList = (): void => {
  // fetchTodoList関数を定義  
  // voidはその関数が戻り値を返さないことを宣言する型。何らかの処理や別の関数を同時に実行したい時などに使われる。
    fetch('http://localhost:3001/api/v1/list')
    // fetch関数を使って、指定されたURL（'./api/v1/list'）にリクエスト。メソッドは指定が無いのでデフォルトのGET
      .then((response) => response.json())
      // アクセスに成功すると、サーバーが現在のTodoリストをJSON形式で返してくるので、それをJSONとして解析する。
      .then((data) => setTodoList(data))
      // 引数dataでuseState内のsetTodoList関数を呼び出し、前の行で受け取ったJSONデータをtodoListに代入して再表示する。
      .catch((error) => console.error('Error fetching todo list:', error));
      // JSONの取得に失敗した場合は、エラーログを表示
  };

  const addTodoItem = (title: string): void => {
  // addTodoItem関数を定義
    fetch('http://localhost:3001/api/v1/add', {
      method: 'POST',
      // './api/v1/add'にPOSTでリクエスト。
      body: JSON.stringify({ title }),
      // リクエストボディとして、JSONデータ中のtitle要素を指定。titleはNewTodoItemFormコンポーネントで定義されている。
      headers: { 'Content-Type': 'application/json' },
      // リクエストヘッダーとして、Content-TypeをJSONに指定。index.htmlではFormDataで行っていたもの。
    })
      .then((response) => response.json())
      //送信が成功したら、サーバーから送られてきたレスポンスをJSON形式で受け取る。
      .then((data) => {
        setTodoList([...todoList, data]);
        // 取得したJSONを既存のtodoListに結合し、setTodoList関数を実行してtodoListを再表示する。
        // 仮に、ここで.then((data) => setTodoList(data))とすると、todoListが上書きされてしまい、新しいタスクしか表示されない。
        // "..."はJavascriptの結合演算子で、配列やオブジェクトを結合する機能を持つ。これを忘れると、タスク描画がずれる可能性がある。
      })
      .catch((error) => console.error('Error adding todo item:', error));
  };

  const updateTodoItem = (id: number, done: boolean): void => {
  // updateTodoItem関数を定義
    fetch(`http://localhost:3001/api/v1/item/${id}`, {
    // './api/v1/item/${id}'にPUTでリクエスト。idは各タスク固有のidで、元はバックエンドのuuidで付与されたもの。
      method: 'PUT',
      // メソッドはPUT。
      body: JSON.stringify({ done }),
      // リクエストボディとして、JSONデータ中のdone要素を指定。doneは初めバックエンドでfalseを与えられているが、
      // ここより下のhandleCheckboxChange関数にて反転処理が行われているため、元のdoneから反転した値がサーバーへ送られる。
      headers: { 'Content-Type': 'application/json' },
    })
      .then(() => fetchTodoList())
      // fetchTodoList関数を実行し、サーバーから最新のTodoリストを読み込む。
      .catch((error) => console.error('Error updating todo item:', error));
  };

  const deleteTodoItem = (id: number): void => {
  // deleteTodoItem関数を定義
    fetch(`http://localhost:3001/api/v1/item/${id}`, { method: 'DELETE' })
    // './api/v1/item/${id}'にDELETEでリクエスト。
      .then(() => fetchTodoList())
      // fetchTodoList関数を実行し、サーバーから最新のTodoリストを読み込む。
      .catch((error) => console.error('Error deleting todo item:', error));
  };

  const handleCheckboxChange = (id: number): void => {
  // handleCheckboxChange関数を定義
    const updatedTodoList = todoList.map((item) => {
    // updatedTodoList変数を定義。.mapは、配列データの各要素に対して関数を実行し、その結果を新しい配列として返すメソッド。
    // ここではtodoList内の各item(itemの1単位はJSON区切り、つまりid, title, done)に対し、以下のif文を実行する。
      if (item.id === id) {
      // 参照したitemのidとチェックボックスが押されたタスクのidが同じだった場合
        return { ...item, done: !item.done };
      // そのitemのdoneプロパティを反転して上書きする。
      // ここで”...”を抜かすと、既存のitemはそのままに、その外側に新たにdone要素を作成してしまうので注意。
      }
      return item;
      // 戻り値として、更新したitemをtodoListに返す。
    });
    setTodoList(updatedTodoList);
    // setTodoList関数を使い、更新したitemでtodolistを再表示する。
    updateTodoItem(id, updatedTodoList.find((item) => item.id === id)?.done || false);
    // updateTodoItem関数を実行。初めのidはチェックボックスが押されたタスクのidで、
    // その次でupdatedTodoList(更新されたtodoList)の各itemの中から、チェックボックスが押されたタスクのidと一致するitem.idを持つものを探す。
    // 同じidを持つitemが見つかったら、そのitemのdoneプロパティ(上の処理で反転している)を取得して関数を実行。
    // 最後に、item.idと提示したidが一致するものが見つからなかった場合、updateTodoItemのdoneが未定義になりエラーを吐くので、
    // updateTodoItemを実行しない(falseにする)ようにしている。このコードでは起こりえないが、例えば本番環境で複数のユーザーが
    // データベースを操作したり、ネットワークの遅延などでサーバーとフロントの整合性が合わなくなった場合に起こりえる。
  };

  const handleDeleteButtonClick = (id: number): void => {
  // handleDeleteButtonClick関数を定義。
    const updatedTodoList = todoList.filter((item) => item.id !== id);
    // .filterは、配列データの中で特定の条件に合致する要素にのみ関数を実行し、新しい配列を返すメソッド。.mapの条件付きバージョン。
    // ここでは、削除ボタンが押されたタスクのidと一致しないタスク、つまり削除したいタスク以外の全てを選択している。
    setTodoList(updatedTodoList);
    // setTodoList関数により、削除ボタンを押したタスクを覗いたtodoListを再表示する。
    deleteTodoItem(id);
    // 上記のsetTodoListを実行した段階では、データベース側にまだ削除したいタスクのデータが残っているので、
    // deleteTodoItem関数を実行し、サーバー側のデータ削除も行う。
  };

  const postNewTodoItem = (title: string): void => {
  // postNewTodoItem関数を定義
    addTodoItem(title);
  // 引数titleでaddTodoItem関数を実行する。
  };

  return (
  // App.tsxのメインのレンダリング要素
    <div>
      <h1>TODO List</h1>
      <TodoList
      // TodoList.tsxで定義したTodoList関数を実行。各タスクのリストを表示する。
      // ここで、App → TodoList → TodoItemという関数の入れ子構造による描画が行われており、これがReactで特徴的な「ネスト機能」である。
        todoList={todoList}
        onCheckboxChange={handleCheckboxChange}
        onDeleteButtonClick={handleDeleteButtonClick}
        // 関数内の変数に具体的な値を与える。
      />
      <NewTodoItemForm
      // NewTodoItemForm.tsxで定義したNewTodoItemForm関数を実行。テキストボックスとAddボタンを描画する。
       onAddButtonClick={postNewTodoItem}
      // 関数内の変数に具体的な値を与える。
      />
    </div>
  );
};

// ReactDOM.render(<App />, document.getElementById('root'));

// 上のコードはReactアプリケーションをブラウザ上にレンダリングするための一文だが、
// index.jsの7～11行目で同じ機能を果たしているので、無くても正しく動作する。年のためコメントに残しておく。

export default App;

```

</div></details>

<br>


<details><summary>TodoItem.tsx：<p>&nbsp;&nbsp;&nbsp;&nbsp;renderTodoList関数のうち、createElementによるHTMLタグの生成とクラスの付与に関する部分</summary><div>

```tsx
import React, { useState } from 'react';

interface TodoItemProps {
// 型指定TodoItemProps
    id: number;
    title: string;
    done: boolean;
    // 3つは、引数に対する型指定。
    onCheckboxChange: (id: number) => void;
    onDeleteButtonClick: (id: number) => void;
    // この2つは、関数に対する型指定。引数はnumber型を取り、値は何も返さない。
    }
    
    
    function TodoItem({ id, title, done, onCheckboxChange, onDeleteButtonClick }: TodoItemProps) {
    // 関数 TodoItemを型指定TodoItemPropsに従って定義。
    return (
    // 戻り値として以下のHTML(厳密にはHTMLのようなマークアップ)の表示を返す。ここではチェックボックス、タスクの内容、Deleteボタンを描画する。
    // doneやtitleの具体的な値やonCheckboxChangeなどの関数の内容は、この関数のエクスポート先であるTodoList.tsxで与えられる。
    <li>
    <label>
    <input
    type="checkbox"
    className="checkbox"
    checked={done}
    // doneの値に基づいてチェック状態を決める。trueの場合にチェック。
    onChange={() => onCheckboxChange(id)}
    // このチェックボックスの値が変化した際、idを引数にonCheckboxChange関数を実行する。
    />
    {title}
    <button
    className="delete-button"
    onClick={() => onDeleteButtonClick(id)}
    // このボタンがクリックされた際、idを引数にonDeleteButtonClick関数を実行する。
    >
    Delete
    </button>
    </label>
    </li>
    );
    }
    
    export default TodoItem;
```
</div></details>
<br>


<details><summary>TodoList.tsx：<p>&nbsp;&nbsp;&nbsp;&nbsp;renderTodoList関数のうち、appendchildによるHTMLタグの連結とforループによる繰り返しに関する部分</summary><div>

```tsx
import React, { useState } from 'react';
import TodoItem from './TodoItem';

interface Todo {
// 型指定Todo
id: number;
title: string;
done: boolean;
}

interface TodoListProps {
// 型指定TodoListProps
todoList: Todo[];
// todoListは、型指定Todoのようなデータセットを有するという宣言
// このtodoList引数は、App.tsxのuseStateメソッドの所で定義されている。
onCheckboxChange: (id: number) => void;
onDeleteButtonClick: (id: number) => void;
}


function TodoList({ todoList, onCheckboxChange, onDeleteButtonClick }: TodoListProps) {
// TodoList関数を型指定TodoListPropsに従って定義
return (
<ul id="todo-container">
{todoList.map((item) => (
// todoListの中にあるitem(すなわちid, title, doneという一区切り)の数だけ、以下のHTMLを表示する。
// ここでは、TodoItem.tsxで定義したTodoItem関数(チェックボックス、タスクの内容、Deleteボタンを描画)をitemの数だけ描画する。
<TodoItem
       key={item.id}
       id={item.id}
       title={item.title}
       done={item.done}
       onCheckboxChange={onCheckboxChange}
       onDeleteButtonClick={onDeleteButtonClick}
      // TodoItem関数に具体的な値を与える。
      // onCheckboxChangeとonDeleteButtonClickの具体的な内容は、この関数のエクスポート先であるApp.tsxで与えられる
      // keyというプロパティは、Reactライブラリが内部的にリストを一意に識別するために使用するもので、コード内では直接使用されない。
     />
))}
</ul>
);
}

export default TodoList;
```
</div></details>
<br>

<details><summary>NewTodoItemForm.tsx：<p>&nbsp;&nbsp;&nbsp;&nbsp;postNewTodoItem関数の機能</summary><div>

```tsx
import React, { useState } from 'react';

interface NewTodoItemFormProps {
// 型指定NewTodoItemFormProps 
onAddButtonClick: (title: string) => void;
}


function NewTodoItemForm({ onAddButtonClick }: NewTodoItemFormProps) {
// 関数NewTodoItemFormを型指定NewTodoItemFormPropsに従って定義
const [title, setTitle] = useState('');
// useStateメソッドで変数titleを定義。初期値は空欄。

const handleAddButtonClick = () => {
// 関数handleAddButtonClickを定義
if (title) {
// タイトル(下のHTMLのテキストボックスの中)に何らかの値が含まれている場合の条件分岐。
// 今回は何の文字列でも受け付けているが、例えば"if (title.includes('特定の文字')) {"とすると、特定の文字が入力された時の条件分岐を作成できる。
onAddButtonClick(title);
// onAddButtonClick関数をtitleを引数に実行。関数の中身はApp.tsxにて"postNewTodoItem"を与えられている。
// "postNewTodoItem"の中身は”addTodoItem”なので、ここでは最終的にaddTodoItemが実行される。
setTitle('');
// タスクデータの送信とデータベース登録が終わったら、テキストボックスの中を空欄に戻す。
}
};

return (
<div>
<input
type="text"
id="new-todo-item-title"
value={title}
onChange={(e) => setTitle(e.target.value)}
// (e)はイベントオブジェクト、つまりテキストボックスを指す。
// テキストボックスに変化が生じた場合(文字を入力した場合)、変数titleをボックスの内容で書き換える。
// ボックスに入力された文字を1つずつ認識し、title変数に代入している。
/>
<button id="new-todo-item-add-button" onClick={handleAddButtonClick}>
Add
</button>
</div>
);
}
// Addボタンをクリックした時、handleAddButtonClick関数を実行する。

export default NewTodoItemForm;
```
</div></details>

<br>

- それぞれのコードを記述したのち、Frontディレクトリで`npm start`を実行する。すると、Reactによるフロントサーバーの起動が自動で行われ、既定のブラウザでアプリが起動、ii.で作成したアプリと同じ画面が開かれる。

<br>

<details><summary>JSXとTSXについて</summary><div>

---
JSXはJavaScriptの拡張構文であり、主にReactでフロントエンドを作成する際に使用される。TSXはJSXのTypescript版であり、型指定のできるJSXである。通常のフロントエンドは、HTMLの中に"script"タグを埋め込み、その中にJavascriptを記述するのが一般的だが、JSXでは反対にJavascript関数の実行結果としてHTMLライクなコード(厳密にはXML)を出力する。
<details><summary>例：HTML</summary><div>

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Text Adder</title>
</head>
<body>
    <input type="text" id="inputText">
    <button onclick="addText()">Add</button>
    <div id="output"></div>

    <script>
        function addText() {
            const inputElem = document.getElementById("inputText");
            const outputElem = document.getElementById("output");
            outputElem.textContent = inputElem.value;
        }
    </script>
</body>
</html>
```
</div></details>

<details><summary>例：JSX</summary><div>

```JSX
import React, { useState } from 'react';

function App() {
  const [text, setText] = useState('');
  const [output, setOutput] = useState('');

  const handleAddClick = () => {
    setOutput(text);
  }

  return (
    <div className="App">
      <input 
        type="text" 
        value={text} 
        onChange={(e) => setText(e.target.value)}
      />
      <button onClick={handleAddClick}>Add</button>
      <div>{output}</div>
    </div>
  );
}

export default App;

```
</div></details>

<br>

- 上記2つのコードの出力結果は同じスタイルと機能を有するが、前者はHTML→Javascriptという方向性なのに対し、後者はJavascript→HTMLという方向性であることが分かる。(JSXのコードは[Reactのチュートリアルページ](https://ja.react.dev/learn)でシミュレートできる。)

- JSXおよびTSXを使用すると、「そのJavascriptがHTMLのどこで機能するか」が分かりやすくなり、またその機能と描画を関数として丸ごと外部へエクスポートできる。これがReactの高い可読性および保守性の本質である。

---

</div></details>

<br>


今回はフロントとバックエンドが分離されているので、この時点ではアプリの機能はまだ実装されていない。タスクの登録や削除といった機能を利用するには、バックエンド側のサーバーを別途立てる必要がある。
- 「back」のpackage.jsonに`cors`, `express`, `multer`, `path`, `sqlite3`, `uuid`を`yarn add`でインストールする。
- モジュールの型定義ファイルとして、`@types/cors`, `@types/express`, `@types/multer`, `@types/node`, `@types/uuid`を`yarn add`でインストールする。
- 「server.ts」というファイルを作成し、以下のコードを記述する。機能はii.におけるindex.tsとほぼ同じだが、データベースファイルにタスクデータを保管する機能を追加しているので、アプリを再起動してもタスクデータが失われないようになっている。
<details><summary>server.ts</summary><div>

```typescript
import express, { Request, Response } from 'express';// expressモジュールを読み込む
import multer from 'multer';// multerモジュールを読み込む
import cors from 'cors';// corsモジュールを読み込む。
import { v4 as uuid } from 'uuid';// v4バージョン(ランダムID生成)でuuidモジュールを読み込む。
import bodyParser from 'body-parser';// body-parserモジュールを読み込む。HTTPリクエストのボディからパラメータを取り出す。
import sqlite3 from 'sqlite3';// sqlite3モジュールを読み込む。データベースの作成と操作を行う。
import path from 'path';// pathモジュールを読み込む。

const app = express();// expressアプリを生成する
app.use(multer().none());// multerの使用宣言。ブラウザから送信されたデータを解釈する
//app.use(express.static('web')); 静的ファイルの読込み行。React版では必要ない。
app.use(cors());// corsの使用宣言。corsはクロスオリジンリソースシェアの略で、サーバーとフロントのドメインやポート番号が異なる場合でもリソースを共有するためのもの。
app.use(bodyParser.json());// bodyParserをJSONに対して使用宣言。

const dbPath = path.resolve(__dirname, 'db.sqlite');
// データベースファイルを参照する絶対パスを生成。__dirnameはこのファイルが格納されているディレクトリを示す。

const db = new sqlite3.Database(dbPath);
// db.sqliteファイルにアクセス、または存在しない場合は作成する。

// テーブルの作成
db.serialize(() => {
// .serializeメソッドは、通常同時に実行されるSQL文を1つずつ実行するためのもの。ここでは1つしか実行していないので必須ではないが、
// もし将来的に複数のSQLを追加し、それを順番に実行するような必要性が生じた場合に便利なメソッド。
  db.run('CREATE TABLE IF NOT EXISTS todos (id TEXT, title TEXT, done INTEGER)');
  // totosテーブルの作成を行うSQL
});


app.get('/api/v1/list', (req: Request, res: Response) => {
// http://localhost:3001/api/v1/list にアクセスしてきたときの処理。現在のtodoリストを返す。

  db.all('SELECT id, title, done FROM todos', (err, rows) => {
  // データベースのtodosテーブルから全てのid, title, doneカラムを取得する。
  // db.allメソッドは、SQLを実行した際の戻り値が必要な時に使用する。反対に、db.runはただSQLを実行するだけで、戻り値を返さない。
    if (err) {
      console.error(err);
      res.sendStatus(500);
    // 取得に失敗した場合、エラーコードを返す。
    } else {
      res.json(rows);
    // 取得に成功した場合、各行をJSONで表示しレスポンスとしてフロントに渡す。
    }
  });
});


app.post('/api/v1/add', (req: Request<any, any, { title: string }>, res: Response) => {
// http://localhost:3001/api/v1/add にデータを伴ってアクセスしてきた時の処理。データベースファイルにタスクを追加する。
  const todoData = req.body;
  // 変数todoDataにreq.body(HTTPリクエストのbodyデータのみ)を代入。.body指定することで主要なデータのみを取得する。
  const todoTitle = todoData.title;
  //todoData(req.body)の中から、title要素のみを抽出。
  const id = uuid();
  // uuidにより、各タスクごとに固有のidを生成する。
  const done = false;
  //doneプロパティの初期値はfalseに指定。

  db.run('INSERT INTO todos (id, title, done) VALUES (?, ?, ?)', [id, todoTitle, done], (err) => {
  // タスクデータをデータベースに新しい行として追加。それぞれの値は上で定義した変数を使用する。
    if (err) {
      console.error(err);
      res.sendStatus(500);
    } else {
      const todoItem = { id, title: todoTitle, done };
      // 追加に成功したら、フロントから送られてきたtitleにidとdoneプロパティを追加し、todoItemとして定義。
      console.log('Add: ' + JSON.stringify(todoItem));
      // コンソールにてタスク追加をした旨を表示
      res.json(todoItem);
      // todoItemをレスポンスとしてフロントに渡す。
    }
  });
});



app.delete('/api/v1/item/:id', (req: Request<{ id: string }>, res: Response) => {
// http://localhost:3001/api/v1/item/:id にDELETEで送信してきたときの処理。指定されたidを持つ行をデータベースから削除する。
  const id = req.params.id;
  // HTTPリクエスト中のタスクのidを抽出

  db.run('DELETE FROM todos WHERE id = ?', [id], (err) => {
  // 送られてきたidを持つ行をWHEREで選択し、削除
    if (err) {
      console.error(err);
      res.sendStatus(500);
    } else {
      console.log('Delete: ' + id);
      // 削除に成功したら、その旨をコンソールに表示。
      res.sendStatus(200);
      // 成功ステータスを返す。タスクの描画の削除はフロント側のhandleDeleteButtonClickで行われているので、サーバー側から返すデータはない。
    }
  });
});


app.put('/api/v1/item/:id', (req: Request<{ id: string }, any, { done: boolean }>, res: Response) => {
// http://localhost:3001/api/v1/item/:id にPUTで送信してきたときの処理。指定されたidを持つ行のdoneパラメーターを反転する。
  const id = req.params.id;
  // HTTPリクエスト中のタスクのidを抽出
  const done = req.body.done === true ? 1 : 0;
  // HTTPリクエスト中のdoneプロパティ(req.body.done、フロントから送られてきたJSONのdoneプロパティ)を取得し、判定する。
  // "条件" ? "真の時の出力" : "偽の時の出力"という構文で条件判定を行っている。
  // SQLはブール型を1がture、0がfalseと認識するので、req.body.doneがtrueだった場合、const doneは1となりtrueになる。

  db.run('UPDATE todos SET done = ? WHERE id = ?', [done, id], (err) => {
  // 送られてきたidを持つ行をWHEREで選択し、新しいdone値を代入する。
    if (err) {
      console.error(err);
      res.sendStatus(500);
    } else {
      console.log('Edit: ' + id);
      // 代入に成功したら、その旨をコンソールに表示。
      res.sendStatus(200);
      // 成功ステータス。JSON内データの反転はフロントのhandleCheckboxChangeで行われており、ここではその反転したデータをデータベースに上書きするのみ。
    }
  });
});

// ポート3001でサーバを立てる
app.listen(3001, () => console.log('Listening on port 3001'));

```
</div></details>

<br>

- `npx tsc --esModuleInterop server.ts`を実行し、tsファイルをjsファイルにコンパイルする。その後、`tsc server.js`を実行すると、バックエンド側のサーバーが起動する。
- その後ブラウザのアプリを操作すると、タスクの登録や削除などの機能が使えるようになっていることが確認できる。これにより、Reactを用いたアプリの作成が完了した。



<br>
<br>


## メモ
- CMSのフロントエンドにはReactが使われている。
- Node.jsはJavaScriptをバックエンドで実行するための環境であるが、CMSにおいてバックエンドはFlaskで構築されているため、Node.jsはReactを用いたフロントエンド構築のみに使用されていることになる。


## 参考サイト
- Node.jsとExpressでWeb APIを作ってみよう(https://sbfl.net/blog/2018/08/25/nodejs-express-webapi/)
  - Reactを使わないTodoアプリのコードは、このサイトのコードを改変したものを使用している。


<br>

## 次のステップ
[ステップ6：AnsibleとPM2を用いたデプロイ設定の自動化](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%976%EF%BC%9AAnsible%E3%81%A8PM2%E3%82%92%E7%94%A8%E3%81%84%E3%81%9F%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E8%A8%AD%E5%AE%9A%E3%81%AE%E8%87%AA%E5%8B%95%E5%8C%96)