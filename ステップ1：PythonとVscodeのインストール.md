## 本課題内容
Webアプリケーション開発の手法やその流れについて理解するため、ローカル端末にPythonとVScodeをインストールし、開発環境を準備する。その後、実際にWebアプリを構築し、動作させる。

<br>
<br>

## 実施環境、ツール
- Windows10 x64 OS　または　Ubuntu 22.04.2 OS
- Visual Studio Code 1.80.1 (以下、VScodeと表記する)
- Python 3.11.4 64 bit

<br>
<br>

## 到達目標
- VScodeの使い方について理解する。

<br>
<br>

## 実施内容
今回の課題では、以下の要件を満たす簡単なTodoアプリを構築し、その過程でPythonやVScodeの使い方について学ぶ。
- ブラウザでタスクを入力し、サーバーに送信する
- サーバーは入力を受け取り、タスクを未完了ステータスでデータベースに保存する
- 登録されたタスクはブラウザに一覧表示される
- 完了ボタンを押下すると、タスクは完了ステータスになる
- 削除ボタンを押下すると、タスクは削除される

<br>
<br>



### 1. pythonをインストールする  
 - __windows__  
Pythonの公式サイト"https://www.python.org/" にアクセスし、Downloadsのタブをマウスオーバーすると「Download for Windows」の表示が出るので、そのすぐ下にあるボタン(ドキュメント作成時点ではPython 3.11.4)をクリックする。インストーラーが自動でダウンロードされるので、それを起動しウィンドウの指示に従ってPythonをインストールする。その後、コマンドプロンプトで`pip --version` を実行し、パッケージマネージャーであるpipもインストールされていることを確認する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/b802e395-ebb5-48be-8e5f-fc353e6222ce)

<br>

 - __Ubuntu__  
 Linux系OSの場合、Pythonはデフォルトでインストールされていることが多い。しかし、OSによっては古いPythonがインストールされていたり、Python自体のアップデートにより最新版ではなくなる可能性があるため、初めに手動でPythonをアップデートする。ターミナル画面を開き、`sudo apt install python3`を実行する。その後、`python3 --version`をコマンドで実行し、最新版のpythonがインストールされていれば成功。<p>
 同様に、`sudo apt install python3-pipPython`を実行し、パッケージマネージャーであるpipのインストールも行う。これはPythonに付随してインストールされていることが多いが、稀にそうでないことがある。コマンド実行後、`pip --version`でpipのインストールが確認できれば成功。<p>
---
<br>

### 2. VScodeをインストールする  

VScodeはマイクロソフトが開発したコードエディタである。Windows、macOS、LinuxそれぞれのOSで利用可能であり、基本的なプログラミング言語であればほとんどがサポートされている。また豊富な拡張機能が提供されており、本質はコードエディタでありながら簡易的な統合開発環境としても利用することができる。


VScodeの公式サイト"https://code.visualstudio.com/" にアクセスすると、現在使用しているOSに対応するダウンロードボタンが表示されるので、ボタンをクリックするとページが自動で遷移する。その後、インストーラーがダウンロードされるので、それを起動し画面の指示に従ってVScodeをインストールする。Ubuntuにおいて、「アーカイブマネージャー」と「ソフトウェアのインストール」の選択画面が出た場合は、「ソフトウェアのインストール」を選択する。<p>

- Windowsの場合<p>

![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/150a58ad-9fc0-4543-b9df-adba19315497)

<br>

- Ubuntuの場合<p>

![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/d3990a67-f809-40c1-9139-92716af7c9a8)


VScodeをインストール、起動した後、Pythonの拡張機能を有効にする。左サイドバーのExtensionを選択し、検索バーで「python」と入力すると一覧に表れるので、installをクリックする(Microsoftの認証マークがついているものを選ぶのが確実)。これにより、構文の校閲機能やVScode上でのPythonサーバーの起動などが行えるようになる。また、同様に検索バーで「Japanese language pack」と入力すると、VScodeを日本語化する拡張機能がインストールできるので、任意で導入する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/6d1f1a53-5c30-4dbe-8826-e6424a0d2fe9)

---
<br>



### 3. Webアプリ作成用フレームワークをインストールする
Webアプリ用フレームワークとして、今回は「[Flask](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/)」を使用する。Flaskはシンプルで軽量なWebアプリケーションフレームワークであり、URLへのルーティングやリクエスト処理など、Web APIを提供するための基本的な機能がサポートされている。

<p>

CUIを起動し、`pip install flask SQLAlchemy flask-sqlalchemy`実行する。実行後、`pip list`を実行し、Flask、SQLAlchemy、flask-sqlalchemyのインストールが確認できる。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/82067cec-91eb-46e6-9d66-00eef5e3b74b)

---
<br>



### 4. プロジェクトファイルを作成する
任意のディレクトリに適当な名前のファイル(例としてtodo)を作成し、VScodeのウィンドウにドラッグする。その後、以下の構成でファイルとフォルダを作成する。
- todo直下に「main.py」ファイルと「static」「templates」フォルダを作成
- staticフォルダ内に「css」フォルダを作成し、中に「style.css」ファイルを作成
- templatesフォルダ内に「index.html」ファイルを作成<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/59ba9fe5-2f21-4cee-b48d-94a5d65d2796)


Flaskフレームワークの場合、「プロジェクトファイル直下にpyファイルを作成」「pyファイルと同じ階層にtemplatesフォルダを作成し、その中にhtmlファイルを作成」というルールがある。この位置関係は変更できず、例えばtemplatesの中にpyファイルを配置してしまうとエラーになるので、注意する。一方、static内のcssファイルはhtmlのコード内で読込先を指定できるので、配置上の制約はない。<p>

---
<br>


### 5. pythonおよびhtmlコードを記述し、アプリを起動する
[課題1リポジトリのステップ1](https://github.com/yuki-hakozaki/SE_Learning/tree/main/%E8%AA%B2%E9%A1%8C1/%E3%82%B9%E3%83%86%E3%83%83%E3%83%971)に格納されている「main.py」、「index.html」、「style.css」のコードをコピーし、それぞれVScode上でペーストする。その後、main.pyのコードをVScodeで表示した状態で「F5」、もしくは画面上部の実行タブから「デバッグの開始」を押す。画面下部のターミナルで`Running on http://localhost:8001` という表記が出ていれば、Flaskを用いたサーバーの起動に成功している。<p>

次に、任意のインターネットブラウザを開き、URL欄に"http://localhost:8001" と入力してアクセスすると、アプリが表示される。この段階では、テキストボックスに文字を入力し、エンターキーを押すとタスクが登録されるという機能しかないので、コードに追記を行っていくつかの機能を追加していく。<p>

---
<br>


### 6. VScodeを用いてコードに追記を行う
アプリの課題要件を満たすため、コードに追記をしていく。まずは、アプリに「削除ボタン」と「変更ボタン」、およびその処理を追加する。
- 「main.py」の33行目、app.runの直前に以下のコードを追記する。このコードにより、データベース上でのタスクの削除および変更処理を実装できる。<p>

```python
@app.route('/update', methods=["POST"])
def update():
    id = request.form["id"]
    text = request.form["text"]
    task = Task.query.filter_by(id=id).first()
    task.text = text
    db.session.commit()
    return redirect(url_for('index'))

@app.route('/delete', methods=["POST"])
def delete():
    id = request.form["id"]
    task = Task.query.filter_by(id=id).first()
    db.session.delete(task)
    db.session.commit()
    return redirect(url_for('index'))
```
<br>

- 「index.html」の26行目と27行目、/td>と/tr間に、以下のコードを追記する。これにより、Webページ上に「削除ボタン」と「変更ボタン」を表示する。<p>

```html
<td class="td_update_txt" id="update_txt_{{task.id}}">
    <input type="text" class="txt_update" name="update_txt" task_id="{{ task.id }}" value="{{ task.text }}">
</td>
<td class="button"><button type="button" name="btn_update" value="{{ task.id }}">変更</button></td>
<td class="button"><button type="button" name="btn_delete" value="{{ task.id }}">削除</button></td>
```
<br>

- 「index.html」の29行目と30行目、/tableと/formの間に以下のコードを追記する。これにより、タスクのテキストとidをサーバー側へ送る。<p>

```html
<input type="hidden" name="id" id="id">
<input type="hidden" name="text" id="text">
```
<br>

- 「index.html」のscript　/scriptで囲まれた部分に、以下のコードを追記する。これにより、Webページ上でのタスクの削除や変更処理を実行できる。このコードはJavascriptであり、$マークと;で囲まれる部分が1つのブロックとなっているので、ペーストする位置に注意する。<p>

```Javascript
    $('button[name="btn_update"]').click(function() {
    var id = $(this).val();
    if ($('#update_txt_' + id).is(':visible')) {
      $('#update_txt_' + id).hide();
      $('#task_' + id).show();
      $(this).text('変更');
    } else {
      $('#update_txt_' + id).show();
      $('#task_' + id).hide();
      $(this).text('戻す');
    }
    });
    $('input[name="update_txt"]').keydown(function(e) {
          if (e.keyCode == 13) {
            var id = $(this).attr("task_id");
            $('#id').val(id);
            var text = $(this).val();
            $('#text').val(text)
            $('form[name="f"]').attr('action', '/update');
            $('form[name="f"]').submit();
          }
    });
```
<br>
上記の追記が完了したら、もう一度アプリを起動し、「localhost:8001」にアクセスする。タスクを登録すると、出力されたテキストボックスの右側に削除ボタンと変更ボタンが追加されている。

---
<br>
次に、アプリに完了ボタンとその処理を追加する。  

- 「main.py」に以下のコードを追記する。これにより、サーバー上でタスクの状態を1に変化させる。(このアプリでは、0か1でタスク状態を管理している)
```python
@app.route('/completion', methods=["POST"])
def completion():
    id = request.form["id"]
    task = Task.query.filter_by(id=id).first()
    task.status = 1
    db.session.commit()
    return redirect(url_for('index'))
```
<br>

- 「index.html」の24、25行目の間、id=”task_{{task.id}}”とtask_id="{{task.id}}">{{ task.text }}の間に以下のコードを追記する。これにより、タスク状態が1の時にテキストボックスが緑色に変化する。#で始まる16進数の6桁の数字はカラーコードであり、これを変更することで各タスク状態の時のテキストボックスの色を任意で変更することができる。カラーコードはWeb上で検索することで参照できる。
```html
style="{% if task.status == 1 %}background-color:#98FB98;{% else %}background-color:#FFFFFF;{% endif %}"
```
<br>

- 「index.html」のボタンを表示するコードの部分に、以下のコードを追記する。これにより、Webページ上に完了ボタンを表示する。
```html
<td class="button"><button type="button" name="btn_completion" value="{{ task.id }}">完了</button></td>
```
<br>

- 「index.html」のJavascriptを記述する部分に、以下のコードを記述する。これにより、Webページ上でタスクの状態を反転する。
```javascript
    $('button[name="btn_completion"]').click(function() {
      var id = $(this).val();
      $('#id').val(id);
      $('form[name="f"]').attr('action', '/completion');
      $('form[name="f"]').submit();
    });
```
<br>
追記が完了したら、再びアプリを起動し、localhost:8001にアクセスする。テキストボックスの右側に、削除、変更に加えて「完了」ボタンが追加されており、押すとテキストボックスが緑色に変化する。これにより、要件を満たすアプリを作成することができた。<p>

![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/63a248b6-4115-406d-84ab-1216241b5925)



## 参考サイト
https://myafu-python.com/work/todo/

<br>

## 次のステップ
[ステップ2：Webアプリ作成の練習](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%972%EF%BC%9AWeb%E3%82%A2%E3%83%97%E3%83%AA%E4%BD%9C%E6%88%90%E3%81%AE%E7%B7%B4%E7%BF%92)



