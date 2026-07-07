## 実施環境・準備物・ツール
- Windows 10 バージョン22H2
    - SDカードのフォーマットやラズパイOSの書き込みに使用するが、同様の操作は他のOSでも可能なので、他のOSでの方法を知っている場合は必ずしも必須ではない。

<p>

- Mac PC macOS sonoma 14.1.2　または　Ubuntu 22.04.2 OS
    - 有線LANケーブルおよびコネクターを用意しておく。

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

### SDカードへのカスタムイメージの書き込み(Windows)

1. ラズベリーパイ公式サイトから、[Raspberry Pi Imager](https://www.raspberrypi.com/software/)をダウンロード、インストールする。インストーラーはOSに合ったものを使用する。
1. [Googleドライブ](https://drive.google.com/drive/folders/1_vZ87XZKNcgRoXOR7rBd06Je8Z8kn6wG)から、ラズベリーパイOSのカスタムイメージ「image_2023-01-11-cms.img.xz」をダウンロードする。
1. Raspberry Pi Imagerを起動し、左の「デバイスを選択」ボタンをクリックする。いくつか候補が現れるが、最上段の「No filtering」を選択する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/91eceaf5-1a4a-4016-8d37-571354bbf5ef)<p>
1. 中央の「OSを選択」ボタンをクリックする。最下部の「Use custom」という項目を選択し、上記でダウンロードしたカスタムイメージを選択する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/50652f10-59f9-498a-b1d6-a8fd29c0823d)<p>
1. 右の「ストレージを選択」ボタンをクリックする。フォーマットしたSDカードが認識されている事を確認し、選択する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/0a435e47-d278-4840-9034-8df8151d753b)<p>
1. デバイス、OS、ストレージ全てが選択されると、「次へ」ボタンがアクティブになるので、クリックする。その後、設定を変更するかどうかを尋ねられるので、「いいえ」を選択する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/b66b9885-5ec0-4440-b27e-2b383b163b51)<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/7817209f-3829-4acb-9484-05f440115918)<p>
1. ディスクの中身が削除される旨の警告が出るので、「はい」をクリックすると、書き込みが始まる。プログレスバーが進行し、「書き込みが正常に終了しました」のウィンドウが表示されれば、書き込みに成功。<p>
    - Windowsの場合、この後に「ドライブ○○を使うにはフォーマットする必要があります。フォーマットしますか？」というポップアップが出ることがあるが、これには従わずにキャンセルし、そのままSDカードを取り外す。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/85d7802f-8033-4fe2-b3e6-6b86c4222570)<p>


<br>    
<br>

### PCのセットアップ

これより以下の操作は、MacかUbuntuで行う。

1. Homebrewをインストールする。HomebrewはMacやLinuxなどで使われるパッケージマネージャーである。[Homebrewの公式サイト](https://brew.sh/)にアクセスし、インストールコマンドをコピーしてそのままターミナルで実行する。<p>
![image-11](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/6f9443db-1700-4d73-9f90-72d4aed19978)<p>
    - インストールコマンドの実行後、Homebrewのパス環境変数をマシンに登録するコマンド、および依存関係をインストールするコマンドが表示されるので、続けてこれをコピペして実行する。別ターミナルを開いて実行するとよい。


    - GCCのインストールは推奨コマンドだが、しなかった場合どうなるのかは未検証。(現状、インストールはしておく)<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/91ca2ea9-1efb-472d-ba8d-ee73f5daf221)

    <br>


1. Homebrewを用いてpyenvをインストールする。pyenvはPythonのバージョン管理ツールで、ユーザーレベルで複数のバージョンのPythonをインストールしたり、切り替えたりすることができる。
    ```
    brew install pyenv
    ```
    - pyenvのインストール後、任意のバージョンのPythonをインストールする。マニュアル作成時点では3.9.2をインストールするが、その時点で適切なバージョンをインストールする。
    ```
    pyenv install 3.9.2
    ```
    - その後、システム全体のPythonバージョンを切り替える。
    ```
    pyenv global 3.9.2
    ```
    <br>

    <details><summary>注意点：マシンにpythonが既にインストールされている場合</summary><div><br>

    ---

    - pyenvでは、 `pyenv global system`と実行することで、pyenv管理下にあるPythonと、マシンに既にインストールされているPythonを使い分けることもできる。

    - 一方で、pyenvを後からインストールした場合、規定のPythonの起動が優先してしまい、pyenvで指定したバージョンにPythonが切り替わらないことがある。上記の`pyenv global 3.9.2`を実行したのち、`python  --version`と`pyenv versions`を実行し、両者の表示するバージョンが同じであることを確認する。異なる場合は、以下のコードをシェルの設定ファイル(.bashrcなど)に追記し、ターミナルを再起動する。

    ```
    export PATH="$HOME/.pyenv/bin:$PATH"
    eval "$(pyenv init --path)"
    eval "$(pyenv virtualenv-init -)"
    ```

    - その後、再び`python  --version`と`pyenv versions`を実行し、バージョンが一致していればOK。
    
    <p>

    ![Screenshot from 2024-03-01 14-58-05](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/6cbfaf98-aed8-4ebe-8dd1-39e2e9bc21f9)

    ---

    </div></details><br><br>

    <details><summary>備忘録</summary><div><br>

    - インストール可能なPythonバージョンの一覧表示
    ```
    pyenv install --list
    ```

    - インストール済のPythonバージョンの一覧表示
    ```
    pyenv versions
    ```

    - 特定のディレクトリで特定のバージョンのPythonを使用。この場合、そのディレクトリに.python-versionファイルが作成される。
    ```
    pyenv local 3.x.x
    ```
    </div></details><br><br>

1. Gitをインストールする。詳細は[GitとGitHubについて](https://github.com/yuki-hakozaki/SE_Learning/wiki/Git%E3%81%A8GitHub%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参照。
    - Macの場合は`brew install git `でOK。
    - **Githubデスクトップは使用しない。** CMS開発に関するリポジトリ(cts-sensor)をGithubデスクトップ経由でクローンすると、ブランチ切り替え時に原因不明のエラーが発生し、ファイルが破損したり、Masterブランチへの移動が出来なくなったりするので、非推奨。

    <br>

1. chitose-aiの「[cts-sensor](https://github.com/chitose-ai/cts-sensor)」リポジトリをローカルにクローンする。

    <br>

1. cts-sensorディレクトリ直下で`pip install .`をターミナルで実行する。これにより、pyproject.toml によって定義されている依存パッケージがインストールされる。

    <details><summary>ModuleNotFoundError: No module named '_ctypes'というエラーが表示された場合</summary><div><p>

    ---

    - pyenvでPythonをインストールすると、実行時に上記のエラーが発生することがある。その場合は「libffi-dev」パッケージをインストールしたのち、Pythonを再インストールする。

        <br>

        i. libffi-dev パッケージのインストール

        ```
        sudo apt-get update
        sudo apt-get install -y libffi-dev
        ```

        <br>

        ii. Pythonの再インストール

        ```
        pyenv uninstall 3.9.2
        pyenv install 3.9.2
        ```

        <br>

        iii. Pythonバージョンの再設定
        ```
        pyenv global 3.9.2
        ```

        <br>

        iv. インポートの確認
        ```
        python -c "import ctypes; print(ctypes.__file__)"

        # //.pyenv/versions/3.9.2/lib/python3.9/ctypes/__init.py__ と表示されればOK。
        ```
    
    ---

    </div></details>

    <br>

1. ansible --versionをターミナルで実行し、Ansibleがインストールされていることを確認する。その後、Ansibleのモジュールをインストールする。テンプレートファイルは`cts-sensor/setup/device/ansible/requirements.yml`を指定する。
    ```
    ansible --version　
    ansible-galaxy install -r /cts-sensor/setup/device/ansible/requirements.yml
    ```
    <br><br>
1. Homebrewを用いてnodenvをインストールする。nodenvはNode.jsのバージョン管理ツールである。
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
1. AWS CLI をインストールする。[AWSの公式サイト](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html)にアクセスし、それぞれのOSのタブから任意の方法でインストールする(Macの場合、ユーザー権限を気にしないのであれば、Command line installer - All usersが一番楽かと思われる)。

    <br>

1. 使用するAWSアカウントのリージョンとアクセスキーの設定を行う。ターミナルで`aws configure`(プロファイル名を指定する場合は、`aws configure --profile "任意のプロファイル名"`)を実行し、以下の情報を入力する。
    - AWS Access Key ID：AWSサービスにアクセスするためのアクセスキー。
    - AWS Secret Access Key：アクセスキーIDに関連付けられたシークレットアクセスキー。パスワードのようなもの。
    - Default region name：使用するリージョン。東京であればap-northeast-1を入力する。
    - Default output format：AWS CLIからの出力フォーマット。json、yaml、text、tableから選択可。jsonでよい。<p>
        - ~~アクセスキーを持っていない場合は、ブラウザからAWSマネジメントコンソールにログインし、IAMサービスの「ユーザー」にアクセスする。その後、自らのアカウント名をクリックし、セキュリティ認証情報のタブから「アクセスキーを作成」ボタンをクリックし、手順に従ってアクセスキーを作成する。なお、シークレットアクセスキーは一度表示したら再表示されないので、csvをダウンロードしたり、適切な場所にメモをして保管する。キー生成の権限がない場合は、権限を有する人に作成して頂く。~~
        - 2026年現在では、CMSDeviceSetUpUserアカウントのアクセスキー、シークレットアクセスキーを使用する。ここに記載はできないので、CMSセットアップ従事者(筥崎、堀井さん、斉藤さんなど)から教えてもらう
        - Greengrassへのデプロイについては、下記の通りSSOを使用するように変更になった

<br>

[2026年7月追記]
- 2026年7月現在、ローカルデプロイについてはIdentity Centerの導入によりSingle Sign Onの仕組みを利用してデプロイする必要があるので、設定する。<p>
    - まずIdentity Centerにログインし、デプロイに使用したいアカウントの▶ボタンをクリック→AdministratorAccessのアクセスキーをクリック
    - ターミナルで`aws configure sso`を実行する。すると`SSO session name (Recommended):`という表示が出るので、任意のセッション名を入力する。
        - これはプロファイル名ではないので、何でも良い<p>

    - `SSO start URL`という表示が出たら、Identity Center認証情報の「SSOの開始URL」をターミナルにコピペして実行
    - `SSO region`は`ap-northeast-1`でよい
    - `SSO registration scopes [sso:account:access]:` はそのままEnter
    - その後、GUIなら規定のブラウザで別途Identity Centerのログインを求められるので、ユーザーID、パスワード、MFAを入力してログイン
    - ターミナルで、Admin権限が付与されているアカウントが複数存在する場合は、どのアカウントを利用するかを求められる。アルファ版の場合は「332479865586」
    - ロールについては「AdministratorAccess」を入力する
    - `CLI default client Region`は`ap-northeast-1`、`CLI default output format`は`json`でよい
    - `CLI profile name`については、使いやすいものを入力する
        - これをCMSのデプロイの際に入力することになる
    - 以上で設定完了。これらの設定は、~/.aws/configから確認できる

<br>
<br>


### デプロイ設定ファイルのセットアップ
- 設定ファイルを作る<p>
    - `cts-sensor/setup/device/.teams/`をGUIで開く。.teamsはGUIでは隠しフォルダになっているので、Macの場合は`command + Shift + .(カンマ)`、Ubuntuの場合は`Ctrl + H` を入力して見れるようにしておく。
    - 中にexampleというテンプレートフォルダがあるので、それを同じ階層に丸ごとコピー。
    - コピーしたら、フォルダ名を変更。これは会社名またはAWSアカウントに準ずるグループの名前にする。例：chitose-mimap
    - フォルダの中には、`inventory.yml`, `vars.yml`という2つのファイルと、`things`フォルダがあり、thingsの中には`cms--example-thing1.yml`というファイルがある。

<br>

- cms--example-thing1.ymlについて<p>
    - まずこのファイル名そのものを、CMSに設定したい任意のホスト名に変更する。
      - 例：cms--chitose-practice1.yml など。現在はcms--chitose-cmsv1 + "日付"であることが多い。<p>
    - 次にファイルを開き、`type`の部分にインストールしたいCMSのモデルを入力する。現在想定されている変数は「cms」「cmsrgb」「cls」「cmsunite」の4つ(これは将来的にcmsuniteに統合される)。
    - `host`と`thing_name`については、ファイル名と同一にする。例えば、ファイル名をcms--chitose-practice1に変更したのであれば、それを記述する。
    - `app_user_password`および`admin_user_password`は、ラズパイにログインする際のパスワードになる。特に変更が無ければchitose2021のままでよい。
    - `enable_connect_to_aws`は、本番環境でMi-MAPとの連携を想定している場合はtrue、そうでない場合はfalseにする。開発環境においてはどちらでも問題ない。
    - `dev_thing`は、開発モードでセットアップする場合はtrue、本番モードでセットアップする場合はfalseに設定する。<p>
        - trueの場合、パブリックコンポーネントのみがインストールされる。このモードでCMSアプリを起動するには、後述のローカルデプロイによりカスタムコンポーネントを手動でデプロイする必要がある。
        - falseの場合、カスタムコンポーネントとパブリックコンポーネントの両方がインストールされるので、デプロイ完了後すぐにCMSのアプリを起動することができる。

<br>

- inventory.ymlについて<p>
    - hosts:の下にあるcms--example-thing1、およびその下のcms--example-thing1.localを、thingsファイル内で設定したホスト名と同じにする。上記の例でいうと、cms--chitose-practice1に変更したのであれば、それを記述する。

<br>

- vars.ymlについて<p>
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

### PCとCMSの接続、およびセットアップ
1. CMSにキーボード、マウス、ディスプレイを接続する。
1. 天板を開き、カスタムイメージをインストールしたSDカードをCMSの筐体に差し込み、電源をつける。何回か再起動したのちに、ラズパイのデスクトップ画面が起動する。
    - SDカードの挿入口は図の通りである。<p>
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/4947b233-2b60-4f9c-b9e2-209c35d5e222)

1. PCが接続しているWi-fiと同じWi-fiにCMSを接続させる。この時、ロケーション設定をしないとWi-fiがオンにならないので、設定する。
    - ラズパイのスタートメニューから「preferences」→「Raspberry Pi Configuration」を開く。
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/9d54774a-5538-4361-b239-d280550f5e4c)
    - 「Localisation」タブの一番下の「Set WLAN Country」をクリックし、countryを「JP Japan」に設定する。
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/6fdf7582-b314-49ae-bf61-dbf9f02c7186)
    - 右上のネットワークアイコンから任意のWi-fiに接続する。
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/9f6bb944-d75d-4167-8c10-9ed444a0c5bf)




1. PCとCMSを有線LANケーブルで接続する。
1. PC側でSSH接続を試みる。パスワードは、ラズパイのデフォルトパスワードである`raspberry`を入力する。
    - 何回かセットアップを繰り返していると、ラズパイのホストキーが変更されたことにより[このような警告を受け](https://qiita.com/hnw/items/0eeee62ce403b8d6a23c)、接続エラーが発生することがある。その場合はPCのホームディレクトリ、`~/.ssh`にある「known_hosts」を開き、その中のraspberrypi.localに関する情報を削除する。

    <p>

    ```
    SSH接続
    ssh pi@raspberrypi.local
    ```
1. PC側の`cts-sensor/setup/device`でターミナルを開き、デプロイを実行する。team-nameにはプレイブックを格納したフォルダ名を、device-nameには自らが設定したCMSのデバイス名を記述する。
    ```
    python3 deploy.py execute [team-name] [device-name] 

    例：
    python3 deploy.py execute chitose-mimap cms--chitose-cmsv1220612-practice
    ```
1. ラズパイが何度か再起動したのち、コンポーネントのインストールが完了する。<p>
      - ## **注：この辺り情報が古くなっているので、折を見て改訂する。2026年7月**
    - AWSマネジメントコンソールを開き、IoT Core → Greengrassデバイス → コアデバイスを開き、自分が指定した名前のデバイス名が正常に登録されているかを確認する。

    ![image-12](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/89498a22-8782-4251-a5ac-a65200df7ee9)
    - デプロイ中に`greengrass : Get Credentials`について以下のようなエラーが出た場合は、IAMの「ユーザーグループ」において、「CMSDeviceSetUpGroup」に自分のユーザーを追加する。
      ```
      User: arn:aws:iam::332479865586:user/"ユーザー名" is not authorized to perform: sts:AssumeRole on resource:
      ```
    - ネットの回線状況が悪いと、AWSとの接続が途中でタイムアウトして失敗するので注意。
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

1. ssoにログインする。ターミナルで`aws sso login --profile={aws_profile}`

1. 規定のブラウザでIdentity Centerのログインを完了させる。およそ1日ごとにセッションが切れるので、つどログインし直す必要がある

1. cts-sensor/greengrassディレクトリで、以下のコマンドを実行する。IPアドレスは、CMSの前面に表示されているものを入力する。
    - 2026年7月現在では、ローカルマージでも./greengrass/.deploy-configs/{account}のフォルダとiniファイル指定を行うようになった。
    - 順番が前後するが、iniファイルの設定方法はこれより下記の「開発環境のGreengrassへのデプロイ」を参照
    ```
    python3 -m deploy (cms または cmsrgb または cmsunite または cls) local merge --account={ディレクトリ名} --env={.iniファイル名} --host={ip_addr} --password={cms_admin_password} --profile={aws_profile}

    例：
    python3 -m deploy cmsunite local merge --account=chitose --env=development --host=192.168.12.41 --password=chitose2021-ex --profile=3324_cmsalpha_idc_admin (--no-lint)

    # --no-lintはオプションで、デプロイ時の校正チェックを行わない。デプロイ工程が減るので早くデプロイできる
    ```

2. 問題が発生せずにデプロイが完了した場合、最後にCompletedの文字が表示される。
    - エラーが発生した場合は、CMS内の`greengrass/v2/logs/greengrass.log`を確認し、エラーの内容を読み取って対処する。(対処不能な場合は、四方さんか筥崎まで)

    <p>

    - これまでにあったエラーとしては以下のようなものがある：

        - LAN内のファイヤーウォールが厳しく、ローカルIP間の通信が制限されていた事によりマージに失敗 (京大)
        - LANのDNSサーバーが古く、AWSとの通信に失敗
        - 環境変数の読み込み時のパスがLinuxとMacで異なり、Macで動作するスクリプトがLinuxで動作せず、フロントエンドのビルドに失敗
          - 具体的には、Linuxではfrontend_cms内のpackage.json、build スクリプトの部分において、「"build": "sh -ac '. .env.${REACT_APP_ENV}; react-scripts build'",」となっている所を「"build": "sh -ac '. ./.env.${REACT_APP_ENV}; react-scripts build'",」　としなければならない。
        - デプロイ実行時に名前解決に失敗
          - Macで稀に起こる。これが起きた場合は、/etc/hostsを編集してローカルIPとホスト名を手動で紐づける。
          - 初回セットアップ時は「{IPアドレス} raspberrypi.local」、何らかの別のエラーでデプロイ失敗した場合は、「{IPアドレス} {Ansibleのymlで設定したホスト名}」

<br>
<br>

### CMSの起動
 
- CMSとPCを同じLANに接続した状態で、ブラウザから「{CMSのローカルIPアドレス}:5000」、もしくはCMS本体のブラウザから「localhost:5000」にアクセスする。CMSのアプリケーションが起動したら、セットアップ完了。

<p>

- CMS本体内の`/greengrass/v2/packages`内を確認すると、各コンポーネントがデプロイされていることが確認できる。



<br>
<br>
<br>

<details><summary>メモ(修正後、削除する)</summary><div>

<p>

- `greengrass : Get Credentials`エラーについて、以前IAMロールの信頼関係JSONに直接アカウント名を記述することで解決したが、これは自動生成されたファイルに手動で権限を追加しているので、対処法として好ましくない。いずれ修正する必要がある。


    ![image-15](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/4a4d6360-65c9-4519-8efd-c3982f5d0c28)<p>


</div></details>

<br>
<br>

### 開発環境のGreengrassへのデプロイ(20250515追記)

cts-sensorを開発後、現在の開発環境をGreengrassへデプロイする方法を記述する。

1. 実行ディレクトリは「./cts-sensor/greengrass」
1. 設定ファイルは「.deploy-configs」に存在する。デフォルトでは隠しファイル。
1. ファイルを開くと、中にexample-accountというフォルダーがあるので、これをコピーして各デプロイ環境に適した名前(chitoseなど)にリネームする。
1. フォルダーの中には「development.ini」と「production.ini」というファイルが存在する。これらのうち、production.iniを開き、これを編集することで各環境ごとの設定をfixする。

    <br>

    - 各パラメータの解説
        - AccountId : AWSのアカウントID。デプロイしたい環境のIDを入力する。アルファ版であれば332479865586
        - RegionName : AWSのRegion。 ap-northeast-1でよい
        - BucketName : カスタムコンポーネントが存在するバケット名。アカウントIDによって変更する。アルファ版であればcms.chitose.dev
        - AWSProfile : AWSのプロファイル名。各PCにおいて3324アカウントをaws configureで登録した際のプロファイル名を入力する。
        - Dev : 開発モードの設定。 Trueの場合はPublicコンポーネントのみDeployする。Falseの場合は現開発環境の全てのコンポーネントをDeployする。
            - 基本的にdevelopment.iniではTrue、production.iniではFalseという使い分けをしていると思われるので、ここは通常手動では変更しない。
        - Env : 動作環境名 development.iniの場合はdevelopment、production.iniの場合はproduction。ここもおそらく手動では変更しない。
        - WithMiMAP : MiMAP連携を有効にするか否か。曰く、アルファ版ではFalseで、ベータ版以降ではTrueでよい。

1. 設定を保存後、`../cts-sensor/greengrass`ディレクトリに戻り、以下のコマンドを実行する。

    ```
    python -m deploy cmsunite aws deploy_alpha_unite --account=[ディレクトリ名] --env=[.iniファイル名] --update-version=patch --with-cmscore=patch --with-cms=patch --with-cmsrgb=patch --with-cls=patch

    # example-accountをコピーしリネームしたときの名前が「chitose」なら、--account=chitose になる
    # 上記ではproduction.iniを設定変更したことを想定しているので、それに準ずる場合は--env=production.ini になる
    ```

1. デプロイが完了したら、AWSマネジメントコンソールのGreengrassを開き、デプロイ→CMSv1Unite_Deploy→コンポーネントタブを開く。カスタムコンポーネントのバージョンが、自分がデプロイしたときのタイムスタンプ(1.x.x-alpha{タイムスタンプ}という感じ)になっていれば、デプロイ成功。

## 次のステップ
[ステップ10：CMSを開発する](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%9710%EF%BC%9ACMS%E3%82%92%E9%96%8B%E7%99%BA%E3%81%99%E3%82%8B)