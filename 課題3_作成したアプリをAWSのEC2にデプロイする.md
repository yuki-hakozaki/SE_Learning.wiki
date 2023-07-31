## 3回目課題内容
課題2で作成したアプリをAWSのEC2へデプロイする。 


## 課題の狙い
作成したアプリをローカルから本番環境のサーバーへデプロイする方法を学ぶ。また、その過程でSHH接続の仕組みについて理解する。


## 実施環境、ツール
- Windows10 x64 OS　または　Ubuntu 22.04.2 OS
- Visual Studio Code 1.80.1 
- Python 3.11.4 64 bit
- Google Chrome 115.0.5790.110　(その他、ネット接続ができる任意のブラウザでも可)

## 実施内容


### 1. EC2インスタンスの作成および設定
AWSにログインし、「EC2」を選択する。一覧にない場合は、「全てのサービスを表示」から選択できる。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/c104915c-9473-43cc-9c18-1dc2a9ce287b)



- インスタンスを起動する
 
    - 名前は任意のものでOK
    - OSは、「Amazon Linux 2023」を指定
    - インスタンスタイプは、「t2.micro」を指定<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/fe222a1a-6ef4-4c1f-bc8e-21bf3f694616)

    - キーペア(ログイン)の項目で、「新しいキーペアの作成」を選択する。別ウィンドウで設定画面が開くので、任意の名前を入力し、タイプは「RSA」、プライベートキーファイル形式は「.pem」に指定し「キーペアを作成」を押す。その後、.pemファイルがダウンロードされる。これは後にSHH接続を行う際に必要となるので、適切な場所に保管し、無くさないように注意する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/0ecdc971-ddaf-44f1-98a0-e9dbbb61ce3a)

    - ネットワーク設定において、「セキュリティグループを作成する」を選択し、「任意の場所(0.0.0.0/0)からのSSHトラフィックを許可する」および「インターネットからのHTTPS/HTTPトラフィックを許可」にそれぞれチェックをつける<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/aed2bd74-afd0-4e10-be63-089c85c3f681)

    - 残りの設定はデフォルトで、インスタンスを起動する<p>

<br>

- EC2にSSH接続する
    - シェルまたはターミナルを起動し、.pemファイルが存在するディレクトリに移動する
    - コマンドで`ssh -i "ダウンロードしたキーペア名" EC2のパブリック IPv4 DNS`と入力し実行する。パブリック IPv4 DNSは、インスタンスのIDをクリックすると表示される「インスタンス概要」の画面右辺りで確認できる。成功すると、接続を確認する文字が出るので、「yes」を入力する。
        - 例：`ssh -i "learning-key.pem" ec2-user@ec2-43-206-111-50.ap-northeast-1.compute.amazonaws.com`<p>
        - Ubuntuの場合は、sudo権限で実行する。また、.pemファイルの実行権限が広すぎる場合、セキュリティエラーにより接続できないことがあるので、`sudo chmod 600 キーペア名.pem`を実行し、実行権限を狭める。
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/27ac4c7f-108b-426e-8c5a-d73714da40c8)
    - 接続すると、以下のような画面が表示される。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/ad7357d3-1439-4a41-bdb4-b43a9e2d2e89)



<br>

- Amazon Linuxの環境を最新にする
    - 続けて、接続したターミナルで`sudo yum -y update` および `sudo yum -y install gcc openssl-devel bzip2-devel libffi-devel` および `sudo yum install python3`を実行し、Amazon LinuxとPythonをアップデート/インストールする。<p>

<br>

- Pythonの仮想環境を構築する
    - ホームディレクトリで`python3 -m venv myapp`を実行する。すると、ホームディレクトリに「myapp」というファイルが生成され、そこにPythonの仮想環境ファイルが格納される。myappは任意の名前に変更できる。<p>

<br>

- 仮想環境の起動とFlaskの導入
    - lsコマンドなどで仮想環境フォルダが作成されていることを確認したら、`source myapp/bin/activate`を実行する。ターミナルユーザー名の先頭に(myapp)の表示が出ていれば、仮想環境の起動に成功。
    - `pip install --upgrade`を実行し、pipを最新化する。
    - `pip list`を実行し、Flaskがインストールされていないことを確認。
    - `pip install flask`を実行し、Flaskをインストールする。
    - 再び`pip list`を実行し、Flaskがインストール去れたことを確認 (Jinja2などのFlaskに必要な他のモジュールもインストールされる)。

<br> 

### 2. アプリの起動と外部からのアクセス
- 任意の場所にアプリを移動する
    - EC2へ接続しているCUIとは別のCUIを起動し、.pemファイルが存在する階層へ移動したのち、`scp -r -i {pem_file} {local_directory} {user}@{ec2_public_dns}:{remote_path}`を実行する。成功すると、EC2側へ指定したファイルが移動する。ファイルの格納場所はmkdirなどで予め作成しておく。<p>
        - 例：`scp -r -i key.pem "アプリフォルダーまでの絶対パス" ec2-user@ec2-nn-nn-nn-nn.us-east-2.compute.amazonaws.com:EC2側の保存先パス`<p>
        - Ubuntuで `WARNING: UNPROTECTED PRIVATE KEY FILE!` の表示が出た場合は、`sudo chmod 600 キーペア名.pem`を実行し、実行権限を狭める。

<br>

- app.pyを編集する
    - アプリ起動時にホストIPとポートを指定するため、app.pyの末尾のコードを以下のように編集する。これにより、任意のIPアドレスからポート5000を使ってアプリにアクセスできるようになる。

    ```python
    if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug = False)
    ```
<br>

- EC2のセキュリティグループを編集する
    - EC2を開いているウィンドウに戻り、インスタンスIDからインスタンス概要を開く。
    - セキュリティのタブから、セキュリティグループ(launch-wizard-*と表示されている)をクリック。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/e11af1ff-d0db-449c-9653-c02657bf60e2)


    - 画面右の「インバウンドルールの編集」をクリックする。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/754f1bc4-a0a9-4ad5-97cc-315c7b23e535)

    - ルール追加をクリックし、タイプを「カスタムTCP」、ポート範囲を「5000」、ソースを「Anywhere-IPv4」に設定してルールを保存する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/7612ca68-b531-45a7-9329-9bedfc16d4cb)


<br>

- アプリの起動とアクセス
    - EC2へリモート接続しているCUIにて、仮想環境が起動されていることを確認してから、app.pyがある階層に移動し「python3 app.py」を実行する。エラーが出ず、以下のような表示がCUI上に表示されていれば、アプリの起動に成功。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/aa2e4fc6-19df-41e1-bd81-602223723b99)


    - インスタンス概要で「自動的に割り当てられたIPアドレス」の番号をコピーし、それをブラウザのURL欄にペースト、末尾でポート5000を指定してアクセスする。<p>例：192.168.11.1:5000<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/f10a8134-e853-4c7c-9303-9c1f5eed201e)<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/7b0ddc39-3298-49ff-88b1-f670123b84ec)<p>

        - 特定環境の場合、パソコン側でプロキシ設定をしていないとアクセスが出来ない場合がある。例として、京大環境の場合ではプロキシ設定を行わなければ上記アプリにアクセスできなかった。プロキシ設定は、PCの全体設定かブラウザーの設定から行える。


<br>
<br>
<br>
-- 以下、筥崎が最初に取り組んだ際の所感 --

## 学習したこと、理解できたこと
- EC2インスタンスの立ち上げとSSH接続

## 残課題
- なし

## 検討事項
- なし

## 所感、メモ
- 京大環境でCMSv1がアップデートできない問題は、上記のプロキシ設定が関連している可能性がある。筐体のラズパイ上でプロキシを設定すれば、京大環境でも自動アップデートが出来るかもしれない。
- インスタンスを閉じるときは「インスタンスを停止」を選択する。「インスタンスを終了」を押してしまうとそのインスタンスは消えてしまうので注意。

## 参考サイト
- EC2上のLinuxインスタンスへのFlask環境導入について<br>
(https://laboratory.kazuuu.net/aws-beginner-creates-flask-environment-on-amazon-ec2-linux-instance/)<br>
(https://newtechnologylifestyle.net/amazon-awsec2-flask/)
- Flaskの扱いについて
(https://www.tohoho-web.com/ex/flask.html)
- Wi-fiルーターの設定について
(https://24wireless.info/how-to-open-wifi-config)
- 京大ネットワークのプロキシ設定
(https://www.iimc.kyoto-u.ac.jp/ja/services/network/external/proxy.html)
