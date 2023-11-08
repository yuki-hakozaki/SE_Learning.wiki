## 4回目課題内容
提示された内容に従ってSQLを実行し、データを取得する。


## 課題の狙い
SQLの記述および実行方法を習得し、データベースの操作や管理方法について学ぶ。問題文は、リポジトリの[課題_SQLの学習.pdf](https://github.com/yuki-hakozaki/SE_Learning/blob/branch1/%E8%AA%B2%E9%A1%8C4/%E8%AA%B2%E9%A1%8C_SQL%E3%81%AE%E5%AD%A6%E7%BF%92.pdf)を参照。


## 実施環境、ツール
- Windows10 x64 OS　または　Ubuntu 22.04.2 OS
- Visual Studio Code 1.80.1 
- DB Browser for SQLite　3.12.2

## 実施内容


### 1. DB Browser for SQLiteのインストール
課題2にてDB Browser for SQLiteをインストールしていない場合は、これをインストールする。
- windowsの場合
    - 公式サイト(https://sqlitebrowser.org/dl/) にアクセスし、インストーラーをダウンロードして画面の指示に従ってインストールする。ビット数は使用するWindowsのOSのものに合わせる。

<br>

- Ubuntuの場合
    - ターミナルで`sudo apt install sqlitebrowser -y`と入力する。

<br>

### 2. データベースの作成
- DB Browser for SQLiteを起動し、左上の「新しいデータベース」をクリックする。ファイルを保存するディレクトリに行き、任意の名前で新しくdb(データベース)ファイルを作成する。拡張子はいくつかあるが「.db」でよい。

- ファイルを作成すると、別ウィンドウで「テーブルの定義を編集」という画面が出るので、課題要件に従ってテーブルを作成する。
    - 例としてテーブル1を作成する。名前は`teachers`であるため、それを「テーブル」の欄に入力する。<p>

    - 次に、カラム名として`teacher_id`と`name`の2つを指定されているため、「追加」ボタンを2回押し、それぞれのカラム名に変更する。`teacher_id`は、`int型`および`主キー(Primary key)`指定されているので、「データ型」のプルダウンを「INTEGER」に変更し、「PK」のチェックボックスを選択する。`name`は`vachar型`を指定されているが、sqliteは`vacher型`をサポートしていないので、`text型`で代用する。<p>
    - `vacher型`と`text型`は、どちらも文字列を格納するためのデータ型だが、`vacher型`は格納する文字数を指定することができる。そのため、特に文字数に制約が無い場合はどちらを使っても良い。<p>
    - `主キー`は、あるデータに紐づく固有の番号である。これはデータがテーブルに追加される際に自動で付与され、何らかの操作によって変更されることがない。それにより、仮に全く同一の文字列のデータ(例えば、社員名簿における同姓同名の人物名など)がデータベースに記録されたとしても、プライマリーキーを参照することでその違いを判別することができる。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/b5c255d6-690f-4645-8cdf-d70c5bf936d4)<p>

- 同じ要領で、テーブル2～4を作成する。
    - 外部キー指定は、右端のオプションから選択できる。例えば、テーブル2の`teacher_id`は、`teachers`テーブルのものを外部キーとして選択する。外部キー設定した後は、他の外部キー領域をダブルクリックしないと設定が反映されないので注意。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/e35bca6d-2d3f-49b0-8423-4f1574c68150)



- 次に、作成したテーブルにデータを入力していく。「データ閲覧」のタブから「新しいレコードを現在のテーブルに挿入」をクリックする。
    - 何をどれくらい入力するかについては自由だが、最小要件は問題を見ると分かる。求められるデータ数は、teachersおよびclassesは共に2件、studentsは4件、gradesは8件のため、「1つのクラスに1人の教師、2人の生徒、2つの科目」を「2クラス分」用意すれば「8通りの成績」が出力される。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/b28e9030-155c-4508-954f-e712a62da2eb)

<details><summary>テーブルの一例</summary><div>

![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/6a8335ec-8551-40ac-ae2e-6e430fcde092)<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/7070d3ee-41af-49a4-85e0-dd570d9c8051)<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/ee1ca229-d595-44d0-b244-d964bd264358)<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/4870735c-3696-4a15-9534-6eac0f9a561b)<p>



</div></details>


<br>

### 3. sqlite3のインストール
SQLを実行するため、sqlite3をインストールする。
- Windowsの場合
    - sqlite3の公式サイト(https://www.sqlite.org/download.html) に行き、「Precompiled Binaries for Windows」の「A bundle of command-line tools」と表示されているものを探す。それをクリックするとzipファイルがインストールされるので、任意の場所で解凍する。中身はexeファイルなので、そのまま実行可能である。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/31c326a8-d275-4b0d-8845-fb888365efae)

- Ubuntuの場合
    - ターミナルを開き、`sudo apt install sqlite3`を実行する。インストールできたかどうかを確認するには、`sqlite3 --version`を実行する。

<br>

### 4. SQLの実行
sqlite3を起動し、作成したデータベースファイルを読み込む。
- Windowsの場合、ダウンロードしたexeファイルにデータベースファイルをドラッグして起動する。
- Ubuntuの場合、ターミナルを起動し`sqlite3`を入力して実行する。その後、`.open`と入力した後に、データベースファイルをターミナル画面にドラッグしてエンターを押す。


起動後に`.table`と入力し、作成したテーブルのカラム名が表示されれば読み込みに成功。

<br>

---

 __問0. 基本__

<details><summary></summary><div>

 ```SQL
 SELECT name FROM teachers;
 SELECT * FROM teachers;
 .mode column
 ```
 - `SELECT カラム名1, カラム名2, ... FROM テーブル名;`　で指定テーブルにおけるカラムのデータを取得する。
 - カラム名を*にする事で、全てのカラムのデータを取得する。
 - 文末を;で閉じることで実行される。またSQLの予約語は大文字で書くことが通例となっているが、小文字でも実行は出来る。
 - 起動直後に、`.mode column` を実行しておくと、出力結果が見やすくなる。
 - 実行文はターミナルに直接打ち込んでも良いが、VScodeで記述すると予約語やブロックをハイライトしてくれるので、VScodeに書いたものをコピペする方がやりやすい。

</div></details>

<br>

__問1. クラス名とそれに紐づく先⽣の名前を取得してください。__

<details><summary>回答</summary><div>

```SQL
SELECT classes.class_name, teachers.name FROM classes
INNER JOIN teachers ON  classes.teacher_id = teachers.teacher_id;
```
- `JOIN`コマンドにより、同一の名前のカラムを連結して2つのテーブルを結合する事が出来る。
    - 例：`JOIN "テーブル2" ON  "テーブル1.カラム1 = "テーブル2.カラム1";`

<p>

- テーブルの結合により、引用元のテーブルが複数になる場合は、`SELECT "テーブル1.カラム1" FROM "テーブル1"`のように、カラムの前にテーブル名を記述すると分かりやすい(テーブル名が無くても実行はできる)。
- 例えば`SELECT classes.class_name, teachers.name FROM classes, teachers`のように、`JOIN`を行わず別々にテーブルを指定してカラムを表示すると、クラス名と教師名が紐づかずに出力されてしまう。

</div></details>

<br>
<br>

__問2. 指定された先⽣が受け持つ⽣徒の名前⼀覧をすべて取得してください。__

<details><summary>回答</summary><div>

```SQL
 SELECT teachers.name, students.name, classes.class_name FROM students 
 INNER JOIN classes ON students.class_id =  classes.class_id
 INNER JOIN teachers ON teachers.teacher_id = classes.teacher_id
 WHERE teachers.name = 'Andrew';
```
- `teachers.name`, `classes.class_name`は、確認出力のため、無くても良い。
- `JOIN`を繰り返すことで、2つ以上のテーブルを結合できる。
- `WHERE`構文により、`SELECT`で取得するデータの条件を指定できる。上記の場合、`teachers.name = 'Andrew'`に紐づくデータのみを出力する。教師名を変えることで、出力されるデータも変わることを確認する。
- 引用データはシングルクォートで囲む。ダブルクォートだとエラーになる。

</div></details>

<br>
<br>

__問3. 指定した科⽬でstore70以上の⽣徒の名前⼀覧をすべて取得してください。__

<details><summary>回答</summary><div>

```SQL
 SELECT students.name, grades.grade_id, grades.subject, grades.score FROM grades 
 INNER JOIN students ON grades.student_id = students.student_id 
 WHERE grades.subject = 'Math' AND grades.score >= 70;
```
- `WHERE`で指定する条件は、`AND`により複数指定が可能。上記の場合、科目が`Math`かつスコア70以上を指定している。
</div></details>

<br>
<br>

__問4. 最大のscoreをとった⽣徒を受け持つ先⽣を取得してください。__

<details><summary>回答</summary><div>

```SQL
 SELECT teachers.name, students.name, SUM(grades.score) FROM teachers
 INNER JOIN classes ON teachers.teacher_id = classes.teacher_id 
 INNER JOIN students ON classes.class_id = students.class_id 
 INNER JOIN grades ON students.student_id = grades.student_id 
 GROUP BY grades.student_id
 HAVING SUM(grades.score) = (SELECT MAX(total_score) FROM 
             ( SELECT SUM(grades.score) AS total_score
               FROM teachers
               INNER JOIN classes ON teachers.teacher_id = classes.teacher_id 
               INNER JOIN students ON classes.class_id = students.class_id 
               INNER JOIN grades ON students.student_id = grades.student_id 
               GROUP BY grades.student_id));
```
- 1行目：<p>`SUM`関数により、()内のカラムの合計値を取得することができる。従って、`SUM(grades.score)`は、全てのスコアを合計したものを出力する。
- 5行目：<p>`GROUP BY`構文により、指定したカラムに基づいてグループ化し、値を分割して出力できる。今回は`grades.student_id`についてグループ化したので、生徒IDごとにデータが出力される。それにより、`SUM(grades.score)`は各生徒ごとの合計点になる。
- 6行目：<p>`HAVNG`構文により、`GROUP BY`処理後に出力するデータについて条件設定をすることが出来る。今回は、「合計点が最大の生徒」となるように指定したい。しかし、`HAVING SUM(grades.score) = MAX(SUM(grades.score));`としたい所だが、関数の中に関数を重ねて使用することは出来ない。この場合は、`MAX`関数の中の`SUM(grades.score)`を別名で定義する必要がある。そのため、7行目以下で「サブクエリ」を実行している。<p>
- 7行目：<p>基本的には1~5行目の繰り返しだが、`SUM(grades.score)`をAS関数で`total_score`に別名定義している。その後、再び`grades.student_id`でグループ化することで、`total_score`は「各生徒の合計点」として使うことができる。これにより、6行目で`MAX(total_score)`と記述することで、「各生徒の合計点のうち最大のもの」を指定できる。
- SQLの関数や構文は、大まかに以下のような順序で確認される。このため、サブクエリで先に定義した`total_score`を`MAX()`に使うことができる。
    - サブクエリ ＞ FROM ＞ WHERE ＞ GROUP BY ＞ HAVING ＞ SELECT ＞ ORDER BY

</div></details>

<br>

<details><summary>失敗例</summary><div>

```SQL
 SELECT teachers.name, students.name, SUM(grades.score) AS total_score FROM teachers
 INNER JOIN classes ON teachers.teacher_id = classes.teacher_id 
 INNER JOIN students ON classes.class_id = students.class_id 
 INNER JOIN grades ON students.student_id = grades.student_id 
 GROUP BY grades.student_id
 HAVING total_score = MAX(total_score); 
```
- 上記のように、初めの`SELECT`で`total_score`を定義し、それをHAVING構文で使うことは出来ない。何故なら、`SELECT`は`HAVING`よりも優先順位が低く、`HAVING`を実行している段階では`total_score`というデータセットがまだ存在しないためである。一方で、サブクエリは全てに優先して実行されるため、回答例では`HAVING`よりも前に`total_score`が定義される。
    
</div></details>

<br>

__問5. 合計点が最⼤となるクラスのクラス名を取得してください。__

<details><summary>回答</summary><div>

```SQL
SELECT classes.class_name, classes.class_id, SUM(grades.score)
FROM classes 
JOIN grades  ON students.student_id = grades.student_id
JOIN students  ON students.class_id = classes.class_id
GROUP BY students.class_id
HAVING SUM(grades.score) = (
       SELECT MAX(class_total_score)
       FROM ( SELECT SUM(grades.score) AS class_total_score
              FROM students 
              JOIN grades  ON students.student_id = grades.student_id
              GROUP BY students.class_id));
```
- 基本的には問4.と同じだが、ここでは`SUM(grades.score)`をクラスidでグループ化したため、合計点はクラスごとにまとめられる。

</div></details>

<br>

<details><summary>ASの使い方について</summary><div>

```SQL
SELECT c.class_name, c.class_id, SUM(g.score) AS class_total_score
FROM classes AS c
JOIN grades AS g  ON s.student_id = g.student_id
JOIN students AS s  ON s.class_id = c.class_id
GROUP BY s.class_id
HAVING SUM(g.score) = (
       SELECT MAX(class_total_score)
       FROM ( SELECT s.class_id, SUM(g.score) AS class_total_score
              FROM students AS s
              JOIN grades AS g ON s.student_id = g.student_id
              GROUP BY s.class_id));
```
- コードが長くなり始めた場合、ASによる引用名の再定義を用いて、カラム指定の際の引用テーブル名を省略することができる。
- ASすらも省略可能(例えばFROM classes c や JOIN grades g でもOK)だが、そこまでやると逆に可読性が下がると感じるので、個人的には非推奨。

</div></details>

<br>
<br>
<br>
-- 以下、筥崎が最初に取り組んだ際の所感 --

## 学習したこと、理解できたこと
- データベースの作成とSQLの記述について


## 残課題
- GUIを使わずにデータベースを作成すること
    - 今回は、DB Browser for SQLiteの「テーブルの定義を編集」機能を用いてテーブルやカラムを作成したが、CUI上で`CREATE TABLE`を実行することでも同じことができる。

## 検討事項
- なし

## 所感、メモ
- どういうときにサブクエリを使用する必要があるか、という点が一番理解に時間を要した。


## 参考サイト
- SQlite入門(https://www.javadrive.jp/sqlite/)
