## 本課題内容

前回同様、Todoアプリの作成を通してアプリケーション開発の手法や流れについて理解を深める。

<p>

今回は、アプリ内部で動作するコードについて、具体的に触れながら開発を進める。また、前回のTodoアプリは基本的な構成からやや外れていた(例：HTML内にJavascriptが使用されている、SQLが使用されていないなど)ため、一から新しくアプリを作成する。

<p>

なお、今回はコード内にSQL文が含まれているが、SQLの扱い方については[ステップ4](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%974%EF%BC%9ASQL%E3%82%92%E5%AD%A6%E7%BF%92%E3%81%99%E3%82%8B)に詳しいため、先にそちらを学習してもよい。

<br>
<br>

## 実施環境、ツール
- Windows10 x64 OS　または　Ubuntu 22.04.2 OS
- Visual Studio Code 1.80.1 (以下、VScodeと表記する)
- Python 3.11.4 64 bit
    - Flask 2.2.3
    - sqlite3 3.42.0
- DB Browser for SQLite　3.12.2　(必須ではないが、使うと分かりやすい)

<br>
<br>

## 到達目標
- Flask(Python), SQL, HTML, CSSそれぞれの機能と記述方法について理解する。

<br>
<br>

## 実施内容
前回作成したTodoアプリの要件をここに再掲する。
- ブラウザでタスクを入力し、サーバーに送信する
- サーバーは入力を受け取り、タスクは未完了ステータスでデータベースに保存する
- 登録されたタスクはブラウザに一覧表示される
- 完了ボタンを押下すると、タスクは完了ステータスになる
- 削除ボタンを押下すると、タスクは削除される

<p>

加えて、以下の要件を追加する：
- HTML内にJavascriptを使用しない
- SQL言語を使用してデータベース処理を行う


<br>
<br>

### 1. プロジェクトファイルを作成する
- 前回同様、任意のディレクトリに適当な名前のファイル(todo2など)を作成し、VScodeのウィンドウにドラッグする。その後、以下の構成でファイルとフォルダを作成する。

    <p>

    - todo直下に「app.py」ファイルと「static」「templates」フォルダを作成
    - staticフォルダ内に「style.css」ファイルを作成
    - templatesフォルダ内に「index.html」および「edit.html」ファイルを作成

<p>

![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/30d1c7ed-855c-4527-b89e-d49eda9cf045)


<br>

### 2. HTMLコードを記述する
- まずはフロントエンドのHTMLを作成する。以下のコードをindex.htmlに記述する。

    - ページタイトルを設定し、cssを読み込む
    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>タスクリスト</title>
        <!--文字コードを指定。titleは題字-->

        <link rel="stylesheet" type="text/css" href="{{ url_for('static', filename='style.css') }}">
        <!--hrefでプロジェクトファイル中のstatic/style.cssを指定し読み込む。Python側のurl_forとは異なる機能なので注意-->
    </head>
    ```

    <br>

    - 題字とタスク登録ボタンを表示する

    ```html
    <body>
        <h1>タスクリスト</h1>
        <form method="post" action="/">
    <!-- method="post" とすることで、app.pyの"@app.route('/', methods=['GET', 'POST'])" のPOST側の処理を呼び出す。actionは、処理を実行するURLで、ここではルートディレクトリ(つまりホームページ)。-->

            <input type="text" name="task">
            <input type="submit" value="登録">
    <!--ここでテキスト入力フォームとタスク登録ボタンを設置する。-->

    <!--input type= xxx のxxxには様々な型が入る。textの場合はテキスト入力フォーム、submitの場合はフォーム送信ボタン。それ以外にも沢山あり、例えばbuttonとするとボタンに、checkboxとするとチェックボックスになる。name=taskのtaskはフォームの名前で、app.pyのrequest.form['task']に対応する。-->

    <!--なお、" / "のURLにmethod="get"した際の処理はここにはないが、「HTMLを開く」操作自体がルートディレクトリにGETリクエストでアクセスする事なので、開いた時点でPythonのGET側の処理が自動的に実行される。-->
        </form>
    ```
    <br>

    - 登録したタスクを並べて表示する
    ```html
        {% for row in rows %}
    <!-- "for row in rows"は、jinja2モジュールによるforループ。rowはデータベースにおける行で、行分だけループして出力する。Jinja2ではfor XX in XXsという構文になっており、ループ用の特別な変数によりループ回数を管理する。-->

            <div class="task-container">
    <!--class=によって、出力するテキストボックスの書式をcssのtask-containerから読み込む-->
                <form method="post" action="/complete/{{ row[0] }}">
    <!--row[0]は、データベースから取得したとある行の0番列の値(pandasと同じく1列目は0と考える)で、今回の場合はタスクID-->

                    <div class="task-text {% if row[2] == 1 %}completed{% endif %}">
                        {{ row[1] }}
                    </div>
    <!--row[1]は、ある行の1番列の値。ここではタスク内容。そのため、ここでタスク内容を表示する。row[2]も同様で、ここではタスクの状態。{{ row[1] }}の上に「row[2]が1の時、classの末尾にcompletedがつき、cssの設定から打消し文字読み込まれる」というif文がついておりこれによりタスクの状態によって表示を変化させる。-->

                    <input type="hidden" name="completed" value="{{ row[2] }}">
                    <input type="hidden" name="task" value="{{ row[1] }}">
    <!--サーバーにタスクの名前と状態のデータを送り返す。type=hiddenなのでWeb上では見えない。-->

                    <input type="submit" value="{% if row[2] == 1 %}未完了{% else %}完了{% endif %}">
                </form>
    <!--完了ボタンを設置。押すと上のaction="/completeの記述によって、app.pyの/@app.route('/complete/<int:id>', methods=['POST'])の処理を呼び出す。タスクの状態によって完了ボタンのテキストを「完了」または「未完了」に変える。-->
    ```
    <br>

    - 編集ボタンと削除ボタンを配置する

    ```html          
                <form method="get" action="/edit/{{ row[0] }}">
                    <input type="submit" value="編集">
                </form>
    <!--編集ボタンを設置。押すとapp.pyの@app.route('/edit/<int:id>', methods=['GET', 'POST'])のGET側の処理を呼び出す。それにより、edit.htmlに画面が遷移する-->
                
                <form method="post" action="/delete/{{ row[0] }}" onsubmit="return confirm('削除しますか？');">
                    <input type="submit" value="削除">
                </form>
    <!--削除ボタンを設置。押すとapp.pyの@app.route('/delete/<int:id>', methods=['POST'])処理を呼び出す。onsubmitはJavaScriptの機能だが、そこまで複雑でないので採用。-->
                
            </div>
        {% endfor %}
    </body>
    </html>
    <!--forループを終了し、bodyとhtmlのタグを閉じる-->
    ```
- 以上のコードを記述した段階でindex.htmlを開くと、以下のような画面がブラウザで現れる。これにより、フロントエンドの基本骨子は完成した。

    <p>

    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/9a05d305-81da-4ddd-a461-0e071eac8707)


---

<p>

- 次に、edit.htmlを記述する。このページは、既に登録したタスクを後から編集する際のページとなる。
    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>タスク編集</title>
    </head>
    <body>
        <h1>タスク編集</h1>
        <form method="post">
            <input type="text" name="task" value="{{ task }}">
            <input type="submit" value="更新">
    <!--ここで更新ボタンを設置。index.htmlのタスク登録で入力したタスクの値を新たなvalueで上書きする。-->

    <!--formの所にaction="特定のURL"が記述されていない場合、そのページの処理を自動で読み込む。ここではedit.htmlなので、@app.route('/edit/<int:id>', methods=['GET', 'POST'])のPOST側の処理を読み込んでいる。-->
        </form>
    </body>
    </html>
    ```
- 以上のコードを記述した段階でedit.htmlを開くと、以下のような画面がブラウザで現れる。これにより、タスク編集画面が完成した。

    <p>

    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/128f882d-a2a0-439d-93c6-6cb7650e36b4)


<br>
<br>

### 3. Pythonコードを記述する
- 続いて、アプリのバックエンドにあたるapp.pyにコードを記述していく。

    <p>

    - モジュールをインポートする

    ```python
    from flask import Flask, render_template, request, redirect, url_for
    import sqlite3

    app = Flask(__name__)
    ```
- 初めの2行で、Flaskとsqlite3をインポートする。Flaskの後ろに続くオプションは、それぞれ以下の機能を提供する。
    - render_templateは、template内のhtmlをレンダリング(表示)する機能
    - requestは、ブラウザから送られてくるHTTPリクエストにアクセスする機能
    - redirectは、何らかの処理を行った後にURLの特定のエンドポイントにアクセスする機能
    - url_forは、リダイレクト先のURLを動的に生成する機能

<br>

 - データベースファイルを作成し、新たにテーブル(表)を作成する
    ```python
    conn = sqlite3.connect('data.db', check_same_thread=False)
    # SQlite3を使い、data.dbというデータベースに接続。ない場合はapp.pyと同じ階層に作成。

    with conn:
        cur = conn.cursor()
    #カーソルオブジェクト(データベースに対してクエリを発行するために使用されるオブジェクト)を生成。python上でSQL文を実行するための定型文。

        cur.execute('CREATE TABLE IF NOT EXISTS todos (id INTEGER PRIMARY KEY, task TEXT, completed INTEGER DEFAULT 0)')
    #executeでSQL文を実行する。まず、生成したdata.dbファイルにtodosというテーブルを作成する。次に、データカラム(エクセルでいう所の列名)を順次作成する。("カラム名" "型" "オプション")という形式で記述し、カラムごとにコンマで区切る。

    #1個目のカラムはidで、整数型かつprimay key指定。2個目はtaskで、テキスト型を指定。3個目はcompletedで、整数型かつデフォルトは0を指定。
    ```
- DB Browser for SQLiteをインストールしている場合は、この時点で一度app.pyを保存し、エクスプローラーから実行する。すると、app.pyと同じ階層にdata.dbが生成されるので、これをDB Browser for SQLiteで開く。ソフトが起動し、「データベース構造」からtodosというテーブルが、「データ閲覧」からそれぞれ「id」「task」「completed」というカラムがtodosテーブル内に生成されていることが分かる。

    <p>

    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/5743a31a-3b03-49d9-bb24-6878ae6e9a20)<p>
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/3d7ae69d-3d63-448f-8ec2-badcb54b220a)



<br>
<br>

- ホームページにアクセスした際の処理を記述する
    ```python
    @app.route('/', methods=['GET', 'POST'])
    #" / "というURLにアクセスした際の処理を登録する。method=はHTTPのリクエストで、今回はGETまたはPOSTにより異なる処理を実装する。

    def index():
    #indexという関数を定義する。これにより、そのURL(ここでは" / "つまりホームページ)にアクセスした際に、これより以下の処理を実行する。

        if request.method == 'POST':
            task = request.form['task']
    # POSTリクエストで" / "にアクセスした場合(つまり、index.htmlのタスク登録ボタンを押したとき)、テキスト入力フォームに記された内容を、引数"task"に代入する。

            with conn:
                cur = conn.cursor()
                cur.execute('INSERT INTO todos (task) VALUES (?)', (task,))
    # 次に、取得してきた"task"をデータベースに代入する。'INSERT INTO `テーブル名` (`カラム名`) VALUES (`具体的な値`)という形式で、カラムに値を追加できる。

    # 通常、`具体的な値`の所には、数字なりテキストなりを記述するが、ここでは(？)になっている。これは、その後に ,(`引数`)と記述することで、任意の引数、ここでは"task"を値として使うためである。

    #また、IDはPrimary Key設定されているので自動で連番生成され、completedはデフォルトが0で自動生成されるのでここで入力する必要はない。

            return redirect(url_for('index'))
    # カラムへの追加処理が完了したのち、ホームページへリダイレクトする。url_for()は、その関数に対応するURLにリダイレクトする機能である。上記の場合、関数indexは" / "で定義されているため、ホームページにリダイレクトすることができる。

    #return redirect("/")のように直接URLを記述する事もできるが、コード保守の観点から好ましくない。

        else:
            with conn:
                cur = conn.cursor()
                cur.execute('SELECT * FROM todos')
                rows = cur.fetchall()
    # リクエストが POST以外、即ちGETの場合、データベースから全てのタスクを取得し表示する。シンプルにホームページにアクセスした際の処理はこちらになる。

    # `SELECT * FROM todos`で、todosテーブルの全ての行を取得し、fetch allで引数rowsに代入する。

            return render_template('index.html', rows=rows)
    #index.htmlにおいて、dbの全ての行をレンダリングする。rows=rowsの記述を消すと登録タスクが表示されない。=の左側にあるrowsは、index.html内の{% for row in rows %}であり、=の右側にあるrowsは、すぐ上のコードでデータベースの行データを代入したrowsである。これにより、ホームページにアクセスした際に登録されている全てのタスクを表示する。
    ```


-  完了ボタンを押した際の処理を記述する
    ```python
    @app.route('/complete/<int:id>', methods=['POST'])
    # 完了ボタンを押した際、すなわち"/complete/"タスクID" のURLにPOSTでアクセスした際の処理を記述する。

    def complete(id):
        completed = int(request.form.get('completed', 0))
    #index.htmlの'completed'の名がつくタグの値、すなわち<input type="hidden" name="completed" value="{{ row[2] }}">のrow[2]を整数型で取得し、引数"conpleted"に代入する。もしcompletedが存在しない場合は、デフォルトで0を取得する。

        with conn:
            cur = conn.cursor()
            cur.execute('UPDATE todos SET completed=? WHERE id=?', (1 - completed, id))
    #todosテーブル内のcompleted値を反転させる。具体的には、?の値を1 - completed(このcompletedは、上でrow2を代入した引数)で置き換えており、仮にrow2が0であった場合は1-0=1、1であった場合は1-1=0となる。このような仕組みで状態が反転する。

        return redirect(url_for('index'))
    # 関数indexに紐づくURLにリダイレクトする。すなわち" / "のページを表示する。
    ```

<br>

- 更新または編集ボタンを押した際の処理を記述する
    ```python
    @app.route('/edit/<int:id>', methods=['GET', 'POST'])
    def edit(id):
        if request.method == 'POST':
            task = request.form['task']
            with conn:
                cur = conn.cursor()
                cur.execute('UPDATE todos SET task=? WHERE id=?', (task, id))
            return redirect(url_for('index'))
    # edit.htmlの更新ボタンを押した際、テキスト入力フォームに記された内容を、引数"task"に代入し、データベースに代入する。その後、関数indexに紐づくURLにリダイレクトする。動きとしてはタスク登録ボタンと同じ。

        else:
            with conn:
                cur = conn.cursor()
                cur.execute('SELECT * FROM todos WHERE id=?', (id,))
                row = cur.fetchone()
            return render_template('edit.html', id=id, task=row[1])

    # index.htmlの編集ボタンを押した際、そのタスク情報をid情報から選択(SELECT)して引数"row"に代入する。そして、edit.htmlに遷移し、value={{task}}にrow[1]を渡してページを表示する。id=idは無くても正常動作した。またtask=row[1]が無い場合でも動作するが、元のタスク内容が表示されない。
    ```
<br>

- 削除ボタンを押した際の処理を記述する
    ```python
    @app.route('/delete/<int:id>', methods=['POST'])
    def delete(id):
        with conn:
            cur = conn.cursor()
            cur.execute('DELETE FROM todos WHERE id=?', (id,))
        return redirect(url_for('index'))

    # index.htmlの削除ボタンを押した際、そのタスクを削除し、"/" ページを再表示する。
    ```

- アプリを起動するための定型文を記述する
    ```python
    if __name__ == '__main__':
        app.run(debug=True)
    ```

    <br>

### 4. CSSを記述する
- staticファイル内のstyle.cssに、以下の内容を記述する。
    ```css
    .task-container {
        display: flex;
        align-items: center;
        margin-bottom: 10px;
    }

    .task-text {
        margin-right: 10px;
        padding: 5px;
        border: 1px solid #ccc;
        border-radius: 5px;
    }

    .completed {
        text-decoration: line-through;
    }

    form {
        margin: 0;
        padding: 0;
        display: flex;
        align-items: center;
    }
    form > input[type="submit"] {
        margin-left: 10px;
        padding: 5px;
        border: 1px solid #ccc;
        border-radius: 5px;
        cursor: pointer;
    }
    form > input[type="submit"]:hover {
        background-color: #eee;
    }
    ```
- 各設定は、HTMLの`class=`によって読み込まれる。  
    - padding, border, margin は、いずれもテキストやボタンの余白を指定するプロパティだが、以下の図が分かりやすい。
    
    <p>

    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/3717768f-6a7a-4271-bf32-2e485fb4590e)

- CSSに関しては、[Web上でHTMLとCSSをシミュレートするサイト](https://liveweave.com/)があるので、[プロパティ一覧](https://web-designer.cman.jp/css_ref/abc_list/)を見ながら色々な設定を試すと理解に近づく。

<br>

### 5. コードを実行する
- 全てのコードの記述が終わったら、VScode上でapp.pyの画面をアクティブにしF5を押すか、またはエクスプローラー上で直接app.pyを実行する.
その後、localhost:5000にアクセスし、アプリの起動が確認出来たら成功。

    <p>

    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/8d5562c6-5d51-47eb-a4db-e17a82b0c4d4)


<br>
<br>

## メモ
- CMSのバックエンドにはFlaskが使用されている。
- フロントエンドに関しては、ステップ5で学習するReactと呼ばれるライブラリを使用している。

## 参考サイト
- Flask学習ブログ
(https://www.learning-nao.com/?cat=170)
- CSSファイルの記述方法について
(https://web-designer.cman.jp/css_ref/function_list/)
-	HTMLの記述方法について
(https://developer.mozilla.org/ja/docs/Web/HTML)
- 	SQLite入門
(https://www.javadrive.jp/sqlite/)<p>
上記4つはとても重要。

<br>

- 	Flaskの簡単な使い方
(https://qiita.com/zaburo/items/5091041a5afb2a7dffc8)
- 	初心者向けのFlask解説ブログ
(https://www.nblog09.com/w/category/it-programming/python/framework/flask/)
- 	Flask入門
(https://www.python.ambitious-engineer.com/archives/1630)　 
- 	【SQL】CREATE TABLE をわかりやすく３分で解説
(https://it-biz.online/it-skills/create-table/)

<br>

## 次のステップ
[ステップ3：作成したアプリをAWSのEC2にデプロイする](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%973%EF%BC%9A%E4%BD%9C%E6%88%90%E3%81%97%E3%81%9F%E3%82%A2%E3%83%97%E3%83%AA%E3%82%92AWS%E3%81%AEEC2%E3%81%AB%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E3%81%99%E3%82%8B)


