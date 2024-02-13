## 実施環境・準備物・ツール
- Windows 10 バージョン22H2
    - SDカードのフォーマットやラズパイOSの書き込みに使用するが、同様の操作はMacでも可能なので、Macでの方法を知っている場合は必ずしも必須ではない。

<p>

- Mac PC macOS sonoma 14.1.2
    - 有線LANケーブルおよびコネクターを用意しておくと良い。

<p>

- AWSアカウント
    - 3324~ で始まるアカウントは、CMS開発用アカウント(α版)
    - 5675~ で始まるアカウントは、Mi-MAP開発環境アカウント(β版)
    - 7473~ で始まるアカウントは、Mi-MAP本番環境アカウント(正式版)
    - CMS開発に携わる場合は、上記全てを所持していた方が良い。

<p>

- 64GB Micro SDカード

<br>

## 実施内容
### SDカードのフォーマット(Windows)
- 1つ下のセクションで実施する、Raspberry Pi ImagerでのOS書き込み時にSDカードは自動フォーマットされるが、念のため手動でのフォーマットとパーティション統合を行う。
- その際、SDカード内のデータは全て消去されるので、新品のSDカードや、バックアップ済みでデータが消えても良いSDカードなどを使用する。

<br>

1. SDカードをPCに挿入後、Windowsボタンを右クリックし、「ディスクの管理」を開く。
1. SDカードのディスク領域が認識されていることを確認する。図の場合、ディスク1として認識されており、Dドライブが割り当てられている。<p>
  <img src="https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/356b6017-f70a-458d-803f-5b36a250c563" width="50%"><p>
1. それぞれのパーティションをクリックし、右クリック→「ボリュームの削除」を実行する。これを全てのパーティションについて実行し、以下の図のように全てのボリュームが「未割り当て」になればOK。<p>
    - ただし、図におけるディスク0はWindowsのシステムファイルなので、こちらのパーティションは絶対に削除してはいけない。<p>
    <img src="https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/f90951b5-ff7d-4459-9fd7-376bf95deb66" width="50%">


<br>
<br>

### SDカードへのカスタムイメージの書き込み(Windows or Mac)

1. ラズベリーパイ公式サイトから、[Raspberry Pi Imager](https://www.raspberrypi.com/software/)をダウンロード、インストールする。インストーラーはOSに合ったものを使用する。
1. [Googleドライブ](https://drive.google.com/drive/folders/1_vZ87XZKNcgRoXOR7rBd06Je8Z8kn6wG)から、ラズベリーパイOSのカスタムイメージ「image_2023-01-11-cms.img.xz」をダウンロードする。
1. Raspberry Pi Imagerを起動し、左の「デバイスを選択」ボタンをクリックする。デバイスの候補がいくつか現れるが、最上部の「No filtering」を選択する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/945edd2b-e8b2-444e-acde-f1b87820c147)<p>
1. 真ん中の「OS」ボタンをクリックする。最下部の「Use custom」という項目をクリックし、上記でダウンロードしたカスタムイメージを選択する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/c271eda5-9452-4316-94a9-599b6db67944)<p>
1. 右の「ストレージを選択」ボタンをクリックする。フォーマットしたSDカードが認識されている事を確認し、選択する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/a947c5fd-391b-489d-9159-9a014fbd26c0)<p>
1. デバイス、OS、ストレージを全て選択すると、「次へ」ボタンがアクティブになるので、クリックする。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/a6263a1c-13dd-43c3-b80a-351aa22f5193)<p>
1. OSをカスタマイズするかどうかを尋ねられるので、「いいえ」を選択する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/95d3280b-faf6-4c43-9fa4-188c30336d62)<p>
1. ディスクの中身が削除される旨の警告が出るので、「はい」をクリックすると、書き込みが始まる。プログレスバーが進行し、「書き込みが正常に終了しました」のウィンドウが表示されれば、書き込みに成功。<p>
    - Windowsの場合、この後に「ドライブ○○を使うにはフォーマットする必要があります。フォーマットしますか？」というポップアップが出ることがあるが、これには従わずにキャンセルし、そのままSDカードを取り外す。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/281216f4-b0c4-4e64-b4e9-82bdebaae1d9)<p>

<br>

### Macのセットアップ
1. Homebrewをインストールする。HomebrewはMacやLinuxなどで使われるパッケージマネージャーである。[Homebrewの公式サイト](https://brew.sh/)にアクセスし、インストールコマンドをコピーしてそのままターミナルで実行する。<p>
![image-11](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/6f9443db-1700-4d73-9f90-72d4aed19978)<p>

1. Homebrewを用いてpyenvをインストールする。pyenvはPythonのバージョン管理ツールで、ユーザーレベルで複数のバージョンのPythonをインストールしたり、切り替えたりすることができる。
    ```
    brew install pyenv
    ```
    - pyenvのインストール後、任意のバージョンのPythonをインストールする。マニュアル作成時点では3.8.5をインストールしたが、その時点で適切なバージョンをインストールする。
    ```
    pyenv install 3.8.5
    ```
    <details><summary>備忘録</summary><div><br>

    - インストール可能なPythonバージョンの一覧表示
    ```
    pyenv install --list
    ```

    - インストール済のPythonバージョンの一覧表示
    ```
    pyenv versions
    ```
    - システム全体のPythonバージョンの切り替え
    ```
    pyenv global 3.x.x
    ```
    - 特定のディレクトリで特定のバージョンのPythonを使用。この場合、そのディレクトリに.python-versionファイルが作成される。
    ```
    pyenv local 3.x.x
    ```
    </div></details><br><br>

1. (任意)GitHubデスクトップをインストールする。詳細は[GitとGitHubについて](https://github.com/yuki-hakozaki/SE_Learning/wiki/Git%E3%81%A8GitHub%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)の「GitHub Desktopのインストールと使い方」を参照。ただし、CMS開発に関するリポジトリ(cts-sensor)をGithubデスクトップ経由でクローンすると、ブランチ切り替え時に原因不明のエラーが発生することがあるので、ここでは非推奨。
1. chitose-aiの「[cts-sensor](https://github.com/chitose-ai/cts-sensor)」リポジトリをローカルにクローンする。
1. cts-sensorディレクトリ直下で`pip install .`をターミナルで実行する。これにより、pyproject.toml によって定義されている依存パッケージがインストールされる。
1. ansible --versionをターミナルで実行し、Ansibleがインストールされていることを確認する。その後、Ansibleのモジュールをインストールする。テンプレートファイルは`cts-sensor/setup/device/ansible/requirements.yml`を指定する。
    ```
    ansible --version　
    ansible-galaxy install -r /cts-sensor/setup/device/ansible/requirements.yml
    ```
    <br><br>
1. Homebrewを用いてnodenvをインストールする。nodenvはNode.jsのバージョン管理ツールである。(CMSのフロントエンド開発に使用するので、単にデプロイ作業を実行する場合は不要)
    ```
    brew install nodenv
    ```
    - nodenvのインストール後、任意のバージョンのNode.jsをインストールする。マニュアル時点では18.18.1。
    ```
    nodenv install 18.18.1
    ```
    - その後、yarnをグローバルインストールする。
    ```
    npm install -g yarn
    ```
    - yarnをインストールしたのち、`cts-sensor/greengrass/components/frontend_cms`および`frontend_cmsrgb`を開く。package.jsonがあるので、Nodeモジュールをインストールする。
    ```
    yarn install
    ```

    <details><summary>備忘録</summary><div><br>

    - インストール可能なNodeバージョンの一覧表示
    ```
    nodenv install --list
    ```

    - インストール済のNodeバージョンの一覧表示
    ```
    nodenv versions
    ```
    - システム全体のNodeバージョンの切り替え
    ```
    nodenv global 3.x.x
    ```
    - 特定のディレクトリで特定のバージョンのNodeを使用。この場合、そのディレクトリに.node-versionファイルが作成される。
    ```
    nodenv local 3.x.x
    ```
    </div></details><br><br>
1. AWS CLI をインストールする。[AWSの公式サイト](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html)にアクセスし、macOSのタブから任意の方法でインストールする(ユーザー権限を気にしないのであれば、Command line installer - All usersが一番楽かと思われる)。

    <br>

1. 使用するAWSアカウントのリージョンとアクセスキーの設定を行う。ターミナルで`aws configure`(プロファイル名を指定する場合は、`aws configure --profile "任意のプロファイル名"`)を実行し、以下の情報を入力する。
    - AWS Access Key ID：AWSサービスにアクセスするためのアクセスキー。
    - AWS Secret Access Key：アクセスキーIDに関連付けられたシークレットアクセスキー。パスワードのようなもの。
    - Default region name：使用するリージョン。東京であればap-northeast-1を入力する。
    - Default output format：AWS CLIからの出力フォーマット。json、yaml、text、tableから選択可。<p>
        - アクセスキーを持っていない場合は、ブラウザからAWSマネジメントコンソールにログインし、IAMサービスの「ユーザー」にアクセスする。その後、自らのアカウント名をクリックし、セキュリティ認証情報のタブから「アクセスキーを作成」ボタンをクリックし、手順に従ってアクセスキーを作成する。なお、シークレットアクセスキーは一度表示したら再表示されないので、csvをダウンロードしたり、適切な場所にメモをして保管する。キー生成の権限がない場合は、権限を有する人に作成して頂く。

<br>
<br>


### デプロイ設定ファイルのセットアップ
- 設定ファイルを作る
    - `cts-sensor/setup/device/.teams/`をGUIで開く。.teamsはGUIでは隠しフォルダになっているので、'command + Shift + .(カンマ)' を入力して見れるようにしておく。
    - 中にexampleというテンプレートフォルダがあるので、それを同じ階層に丸ごとコピー。
    - コピーしたら、フォルダ名を変更。これは会社名またはAWSアカウントに準ずるグループの名前にする。例：chitose-mimap
    - フォルダの中には、`inventory.yml`, `vars.yml`という2つのファイルと、`things`フォルダがあり、thingsの中には`cms--example-thing1.yml`というファイルがある。

<br>

- cms--example-thing1.ymlについて
    - まずこのファイル名そのものを、CMSに設定したい任意のホスト名に変更する。
      - 例：cms--chitose-practice1.yml など。現在はcms--chitose-cmsv1"日付"であることが多い。<p>
    - 次にファイルを開き、`type`の部分にインストールしたいCMSのモデルを入力する。現在想定されている変数は「cms」「cmsrgb」「cls」「cmsunite」の4つ(これは将来的にcmsuniteに統合される)。
    - `host`と`thing_name`については、ファイル名と同一にする。例えば、ファイル名をcms--chitose-practice1に変更したのであれば、それを記述する。
    - `app_user_password`および`admin_user_password`は、ラズパイにログインする際のパスワードになる。特に変更が無ければchitose2021のままでよい。
    - `enable_connect_to_aws`は、本番環境でMi-MAPとの連携を想定している場合はtrue、そうでない場合はfalseにする。開発環境においてはどちらでも問題ない。
    - `dev_thing`は、開発モードでセットアップする場合はtrue、本番モードでセットアップする場合はfalseに設定する。
        - trueの場合、パブリックコンポーネントのみがインストールされる。CMSアプリを起動するには、後述のローカルデプロイによりカスタムコンポーネントを手動でデプロイする必要がある。
        - falseの場合、カスタムコンポーネントとパブリックコンポーネントの両方がインストールされるので、デプロイ完了後すぐにCMSのアプリを起動することができる。

<br>

- inventory.ymlについて
    - hosts:の下にあるcms--example-thing1、およびその下のcms--example-thing1.localを、thingsファイル内で設定したホスト名と同じにする。上記の例でいうと、cms--chitose-practice1に変更したのであれば、それを記述する。

<br>

- vars.ymlについて
    - ggc_account_idは、デプロイに使用するAWSアカウントのIDを入力する。
	    - 3324~ で始まるアカウントは、CMS開発用アカウント(α版)
	    - 5675~ で始まるアカウントは、Mi-MAP開発環境アカウント(β版)
	    - 7473~ で始まるアカウントは、Mi-MAP本番環境アカウント(正式版)

    <br>

    - ggc_install_profileは、aws configure設定時に入力したプロファイル名を記述する。特にプロファイル名を指定しなかった場合はdefault、名前を指定した場合はそれを記述する。
        - プロファイル名を忘れた場合は、`~/.aws/`にあるconfigファイルを確認する。

    <br>

    - s3_bucket_nameは、使用するAWSアカウントに基づいて以下のように入力する。
	    - 3324~ (α版)の場合、cms.chitose.dev
	    - 5675~ (β版)の場合、cms.chitose.mimap.dev
	    - 7473~ (正式版)の場合、cms.chitose.mimap<p>

    <br>

    - リージョンやその他の設定は、デフォルトでOK。

<br>
<br>

### MacとCMSの接続、およびセットアップ
1. CMSにキーボード、マウス、ディスプレイを接続する。
1. 天板を開き、カスタムイメージをインストールしたSDカードをCMSの筐体に差し込み、電源をつける。何回か再起動したのちに、ラズパイのデスクトップ画面が起動する。
    - SDカードの挿入口は図の通りである。<p>
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/4947b233-2b60-4f9c-b9e2-209c35d5e222)

1. Macが接続しているWi-fiと同じWi-fiにCMSを接続させる。この時、ロケーション設定をしないとWi-fiがオンにならないので、設定する。
    - ラズパイのスタートメニューから「preferences」→「Raspberry Pi Configuration」を開く。
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/9d54774a-5538-4361-b239-d280550f5e4c)
    - 「Localisation」タブの一番下の「Set WLAN Country」をクリックし、countryを「JP Japan」に設定する。
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/6fdf7582-b314-49ae-bf61-dbf9f02c7186)
    - 右上のネットワークアイコンから任意のWi-fiに接続する。
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/9f6bb944-d75d-4167-8c10-9ed444a0c5bf)




1. MacとCMSを有線LANケーブルで接続する。
1. Mac側でSSH鍵を生成し、ラズパイに転送したのち、SSH接続を試みる。
    - 接続時にパスワードを求められた時は、この時点でのラズパイのデフォルトパスワードである`raspberry`を入力する。
    ```
    鍵の生成
    ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_任意の名前

    鍵の転送
    ssh-copy-id -i ~/.ssh/id_rsa_任意の名前 pi@raspberrypi.local

    SSH接続
    ssh -i ~/.ssh/id_rsa_任意の名前 pi@raspberrypi.local
    ```
1. Mac側の`cts-sensor/setup/device`でターミナルを開き、デプロイを実行する。team-nameにはプレイブックを格納したフォルダ名を、device-nameには自らが設定したCMSのデバイス名を記述する。
    ```
    python3 deploy.py execute [team-name] [device-name] 

    例：
    python3 deploy.py execute chitose-mimap cms--chitose-cmsv1220612-practice
    ```
1. ラズパイが何度か再起動したのち、コンポーネントのインストールが完了する。<p>
    - AWSマネジメントコンソールを開き、IoT Core → Greengrassデバイス → コアデバイスを開き、自分が指定した名前のデバイス名が正常に登録されているかを確認する。

    ![image-12](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/89498a22-8782-4251-a5ac-a65200df7ee9)
    - デプロイ中に`greengrass : Get Credentials`について以下のようなエラーが出た場合は、IAMの「ユーザーグループ」において、「CMSDeviceSetUpGroup」に自分のユーザーを追加する。
      ```
      User: arn:aws:iam::332479865586:user/"ユーザー名" is not authorized to perform: sts:AssumeRole on resource:
      ```
    - その他、京大学内LAN内など、ファイヤーウォールの厳しい特定のネットワーク上でデプロイすると失敗する事がある。

    <br>
    <br>

1. Greengrassデバイス → デプロイの項目から、自分が指定した名前のデバイス名に対し正常にデプロイが行われたかを確認する。<p>
      - 2024年2月時点では、図のように「CMSv1」「CMSv1RGB」「CLSv1」「CMSv1Unite」と、およびその末尾に「Dev」がついた7つのデプロイ設定が存在する(この時点ではCLSv1の正式版はまだ開発完了していないので、CLSv1のDevなし版は存在しない)。
      ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/d69e57f1-7177-4535-bd39-11210ac3f342)
      - デプロイ設定ファイル (cms--example-thing1.yml) の「type」と「dev-thing」に入力した変数によって、どのデプロイ設定によってコンポーネントがインストールされるか決まる。

      - 例として、`host: cms`および`dev-thing: true`に設定した場合は、「CMSを開発モードでデプロイ」したことになるので、「CMSv1_Deploy_Dev」の項目を確認する。デプロイに成功している場合、自分が指定した名前のデバイス名が登録されている。<p>
      ![image-14](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/818da68c-6c64-418d-9421-5d10d5066424)
      - 同様に、`host: cmsunite`および`dev-thing: false`に設定した場合は、「CMSUniteを本番モードでデプロイ」したことになるので、「CMSv1Unite_Deploy」を確認する。

    <br>




<br>
<br>

### カスタムコンポーネントのローカルデプロイ
※このセクションは、CMSを`dev-thing: false`でデプロイした場合は不要である。

1. cts-sensor/greengrassディレクトリで、以下のコマンドを実行する。IPアドレスは、CMSの前面に表示されているものを入力する。
    ```
    python -m deploy (cms または cmsrgb または cmsunite または cls) local merge --host={ip_addr} --password={cms_admin_password} --profile={aws_profile}

    例：
    python -m deploy cmsrgb local merge --host=192.168.2.2 --password=chitose2021 --profile=chitose-cms-dev
    ```
2. 問題が発生せずにデプロイが完了した場合、最後にCompletedの文字が表示される。
    - エラーが発生した場合は、CMS内の`greengrass/v2/logs/greengrass.log`を確認し、エラーの内容を読み取って対処する。(対処不能な場合は、四方さんか筥崎まで)
    - これまでにあったエラーとしては、「LAN内のファイヤーウォールが厳しく、ローカルIP間の通信が制限されていた」「LAN内のDNSサーバーが古かった」等がある。

<br>
<br>

### CMSの起動
 
- CMSとPCを同じLANに接続した状態で、ブラウザから「192.168.n.n:5000 (nにはCMSの実際のローカルIPを入力)」、もしくはCMS本体のブラウザから「localhost:5000」にアクセスする。CMSのアプリケーションが起動したら、セットアップ完了。
  - なお、CMS本体内の`/greengrass/v2/packages`内を確認すると、各コンポーネントがデプロイされていることが確認できる。



<br>
<br>
<br>

<details><summary>メモ(修正後、削除する)</summary><div>

<p>

- `greengrass : Get Credentials`エラーについて、以前暫IAMロールの信頼関係JSONに直接アカウント名を記述することで解決したが、これは自動生成されたファイルに手動で権限を追加しているので、対処法として好ましくない。いずれ修正する必要がある。


    ![image-15](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/4a4d6360-65c9-4519-8efd-c3982f5d0c28)<p>


</div></details>