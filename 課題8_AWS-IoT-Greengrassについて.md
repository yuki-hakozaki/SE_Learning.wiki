## 8回目課題内容
- AWS IoT Core および Greengrassについて理解する。

<br>

## 課題の狙い
CMSv1はAWS IoT Greengrassによってデプロイ管理やバージョンアップが行われている。このページでは、Greengrassを用いたデプロイについての基本的な概念と操作方法について習得し、CMSv1の継続的なメンテナンスのための基礎知識を学ぶ。

<br>

## AWS IoT Core と Greengrassについて
AWS IoT Coreは、IoT機器とAWSを接続するための環境を提供するサービスである。IoT Coreを使用することで、複数のデバイスをAWS上で一元管理し、安全なデータ収集、送受信を行うことができる。
<p>
AWS Greengrassは IoT Coreの機能の1つであり、IoT Core の管理下にあるデバイスに対し、AWS上からアプリケーションの構築とデプロイを行う機能を提供している。

- デバイスでGreengrassを利用するには、Greengrassソフトウェアをインストールし、デバイスを「コアデバイス」として登録する必要がある。
- コアデバイス上で実行されるプログラムは、「コンポーネント」という単位でGreengrass上で管理される。
- CMSv1はこのGreengrassの仕組みを利用し、AWS上からローカルのデバイスにコンポーネントをデプロイすることでアプリケーション構築を行っている。
- 上記含め、Greengrassで使用される用語について以下のセクションから説明する。


<br>
<br>

## 用語解説
### コアデバイス
- コアデバイスとは「Greengrassソフトウェアをインストールしたマシン」を指す言葉である。CMSv1も、Greengrassにおけるコアデバイスである。

- CMSv1のような物理的なマシンだけでなく、EC2インスタンスのような仮想マシンもコアデバイスとして設定することができる。
- マシンのコアデバイス化は、AWSマネジメントコンソール上で「1つのCoreデバイスをセットアップ」の手順を進めることで行う。非常に簡単に説明すると、以下の通りである。
```
任意のPCでマネジメントコンソールにログイン
    ↓
「1つのCoreデバイスをセットアップ」にて、コアデバイス化したいマシンのOSと、Greengrass上での識別名を入力
    ↓
インストールコマンドが発行される
    ↓
コマンドをコアデバイス化したいマシンのCUIで実行(マシン上で直接実行するか、SSHやAnsibleなどでリモート実行)
```
- コアデバイスの設定は、後述するAWS公式ハンズオンの[3.1 Greengrassのセットアップ](https://catalog.us-east-1.prod.workshops.aws/workshops/5ecc2416-f956-4273-b729-d0d30556013f/ja-JP/chapter3-greengrasssetup/10-step1)で実操作を行う。

<br>
<br>

### コンポーネント
- コンポーネントとは、コアデバイス上で動作するプログラムの単位である。
- コンポーネントは「アーティファクト」と「レシピ」の2つの要素から成り、アーティファクトは実際に動作するプログラムの本体、レシピはそれを実行するにあたって必要な設定やスクリプトが記述されているJSONまたはYAMLファイルである。
    <details><summary>開発環境のディレクトリ構成の一例と、最も簡単なアーティファクトとレシピの例</summary><div>

     ```
    // 開発環境のディレクトリ構成の一例


    親ディレクトリ(任意の名前)
    │
    ├ artifacts
    │   │
    │   ├ com.example.component1　(任意の名前のコンポーネント名を記述。Javaの慣習にならい、逆ドメイン表記にするのが一般的。)
    │   │       ├ 1.0.0　(バージョニングフォルダ。バージョン違いの物を作成した場合は、物理的にフォルダを分けるかGitなどで管理する)
    │   │       │   └ Program1.py
    │   │       │
    │   │       └ 1.5.0
    │   │           └ Program1.py
    │   │
    │   ├ com.example.component2
    │   │       └ 1.0.0
    │   …           └ Program2.py
    │
    └ recipes
        ├ com.example.component1.json (コンポーネント名と同じにするのが通例)
        ├ com.example.component2.json
        ├　...
    ```

    ```python
    # アーティファクト
    # Program1.py

    print("Hello, World!")
    ```

    ```json
    # レシピ

    {
    "RecipeFormatVersion": "2020-01-25",
    "ComponentName": "com.example.HelloWorldPython", // コンポーネントの名前。Javaの慣習にならい、逆ドメイン表記にするのが一般的。
    "ComponentVersion": "1.0.0", // コンポーネントのバージョン。任意に設定する。
    "ComponentDescription": "A simple Hello World Python component.", // コンポーネントの説明
    "ComponentPublisher": "Example Publisher",// コンポーネントの作成者。任意に設定する。
    "ComponentDependencies": {},
    "ComponentConfiguration": {
        "DefaultConfiguration": {}
    },
    "Manifests": [
        {
        "Platform": {
            "os": "linux"
        },
        "Artifacts": [
            {
            "Uri": "file:Program1.py" //デプロイするプログラム(アーティファクト)のファイルURL。基本的にはS3のURLを指定する。ローカルデプロイの場合は必要ない。
            }
        ],
        "Lifecycle": {
            "Run": {
            "Script": "python3 Program1.py" //アーティファクトを実行するためのスクリプト。
            }
        }
        }
    ]
    }

    ```

    </div></details>

- 上記の例ではアーティファクトは単一のファイルだが、アプリケーションのように複数のファイルが動作するようなプログラムの場合は、ファイルをzip化することでプログラム全体をデプロイすることができる。

    


<br>
<br>

### コンポーネントのデプロイ
- コンポーネントのデプロイは、ローカルからマージする方法とAWS経由で行う方法の2つがある。<p>
    - ローカルからマージする場合は、アーティファクトとレシピのディレクトリ、およびマージしたいコンポーネントの名前とバージョンを指定し、コマンドを実行する。
    - 具体的には、以下のようなコマンドを実行する。

    ```python
    sudo /greengrass/v2/bin/greengrass-cli deployment create \
    --recipeDir /path/to/your/recipes \        # レシピが存在するディレクトリパスを指定
    --artifactDir /path/to/your/artifacts \    # アーティファクトが存在するディレクトリパスを指定
    --merge "com.example.Component1=1.0.0" \   # マージしたいコンポーネントとそのバージョンを指定　
    --merge "com.example.Component2=2.0.0" \   # 複数のコンポーネントをデプロイしたい場合は、列挙する
    --merge "com.example.Component3=3.0.0"
    ```

    - 上記コマンドは、Greengrass CLIによって実行されるため、コアデバイス上で実行する必要がある。<p>
    - 開発環境とデプロイ先のコアデバイスが同じ場合は、上記コマンドをコアデバイス上でそのまま実行すれば良い。<p>
    - CMS開発含め、通常は開発環境とデプロイ先は別であることが多い。そのような場合は、SCPコマンドでファイルを転送したのち、SSH接続で遠隔でコマンドを実行する。<p>
    - デプロイが実行される仕組みは、以下の通りである。<p>
        - recipesディレクトリ内の全てのjsonをスキャンし、ComponentNameおよびComponentVersionパラメーターを参照する。
        - --merge オプションで指定したコンポーネント名、バージョンと一致するパラメーターを持つjsonレシピを見つけたら、次にartifactsディレクトリを検索し、指定したコンポーネント名とバージョンを有するフォルダーを探す。
        - フォルダーが見つかったら、その中にあるアーティファクトファイルとレシピをパッケージ化し、コアデバイスにデプロイする。

    <br>

    - 後述するAWSハンズオンの[4.2 コンポーネントの実行とテスト](https://catalog.us-east-1.prod.workshops.aws/workshops/5ecc2416-f956-4273-b729-d0d30556013f/ja-JP/chapter4-createfirstcomp/20-step2)にて実操作を行う。

    <br>

    ---

    <br>

    - AWS経由でデプロイする場合は、コンポーネント設定をAWS上に作成したのち、マネジメントコンソールからデプロイ操作を実行する。<p>
        - まず、アーティファクトを予め任意のS3バケットにアップロードしておき、レシピの"Artifacts"パラメーターにそのURIを記述する。
        - 次に、レシピの内容をAWSに登録する。以下のようなコマンドを実行し、ローカルのjsonファイルの内容をAWSに反映させる。
            - もしくは、マネジメントコンソールのGreengrass → コンポーネント → コンポーネント作成から直接jsonを入力することもできる。

    <br>


    ```python
    aws greengrassv2 create-component-version --inline-recipe fileb://com.example.Component1.json

    # レシピがあるディレクトリで実行されることを想定している
    ```

    - 上記コマンドは、AWS CLIによって実行されるため、AWS CLIをインストールしているマシンであれば実行できる。(aws configureによる認証登録が必要)

    <br>

    - コマンドの実行に成功すると、新たなコンポーネント設定がGreengras上に作成される。
        - コンポーネントの名前とバージョンは、レシピ内のComponentNameおよびComponentVersionパラメーターの値が反映される。

    <br>

    - その後は、マネジメントコンソール上でAWS IoTのGreengrasデバイス→デプロイを開き、手順に従って新たなデプロイ設定を作成することでコアデバイスへのデプロイが実行できる。
        - この時、コアデバイスをグループ化しておくと、複数のコアデバイスに対してまとめてデプロイを実行できる。

    <br>

    - 後述するハンズオンの[4.3 カスタムコンポーネントのパブリッシュ](https://catalog.us-east-1.prod.workshops.aws/workshops/5ecc2416-f956-4273-b729-d0d30556013f/ja-JP/chapter4-createfirstcomp/30-step3)にて実操作を行う。


<br>
<br>

### カスタムコンポーネントとパブリックコンポーネント

- コンポーネントには、「カスタムコンポーネント」と「パブリックコンポーネント」がある。<p>
- カスタムコンポーネントは、アーティファクトとレシピを開発者が自ら作成するコンポーネントである。<p>
- パブリックコンポーネントはAWSが作成した既存のコンポーネントであり、Greengrassの基幹システムや他のサービスとの連携するための機能が用意されている。<p>
    - aws.greengrass.Nucleus：Greengrass V2の基幹となるコンポーネント
    - aws.greengrass.Cli：コアデバイス上でコンポーネントのデプロイメントや管理を行うためのCLIツール
    - aws.greengrass.LogManager：コアデバイス上で生成されるログの管理と転送を自動化するコンポーネント
    - …など

- CMSを含め、Greengrassを利用した開発は基本的にカスタムコンポーネントの開発・保守が中心となる。<p>




<br>
<br>

## 実施環境、ツール
- Windows 10 x64 OS または Ubuntu 22.04.2 OS
- AWS マネジメントコンソール

<br>

## 実施内容
今回は、コアデバイスへのデプロイ機能について[公式ハンズオン](https://catalog.us-east-1.prod.workshops.aws/workshops/5ecc2416-f956-4273-b729-d0d30556013f/ja-JP)の流れに沿って実施する。実操作はハンズオンを参照し、その中で情報が不足していたり、古くなっている部分について補足・解説する。なお、セクション5以降の手順については、CMSにおいて利用していないので割愛する。

<br>
<br>

### 2 ハンズオン環境のセットアップ
このセクションでは、主に以下の2つを実行する。
- コアデバイスとして使用する仮想マシン「Cloud9」の立ち上げ
- Cloud9上で使用するIAMユーザーの作成と、AWS認証情報の登録

<br>
<br>

### 2.1 Cloud9 環境の作成
- 「Cloud9」は、AWSクラウドベースの統合開発環境(簡単に言えばVSCodeのようなもの)である。ベースはEC2インスタンス、つまり仮想マシンであるため、コアデバイスとして使用できる。インスタンスの立ち上げは、ハンズオンの手順に従いCloudFormationのスタックテンプレートを実行することで自動で行われる。<p>
- GreengrassV2WorkshopスタックのステータスがCREATE_COMPLETEになったら、インスタンスの立ち上げが完了。出力タブのURLからCloud9を起動できる。また、サービス一覧からEC2を選択すると、インスタンスが1つ起動していることが確認できる。

<br>
<br>

### 2.2 AWS CLI のクレデンシャル
- 「AWS CLI のクレデンシャルを設定するオプション」では、オプションAを選択する。ここではハンズオン用のテストIAMユーザーを新たに作成し、その情報を`aws configure`コマンドによってCloud9に登録する操作を行う。ここで作成するユーザーは、ハンズオン終了後に削除する必要があるので、分かりやすい名前にする。(デフォルトではworkshop_user_delete_later)<p>
    - 1.の二段目「アクセスキー - プログラムによるアクセス」というチェックボックスは、2024年1月時点で消失している。代わりに「AWS マネジメントコンソールへのユーザーアクセスを提供する - オプション」というチェックボックスが存在しているが、これはどちらでもよい。

    - 5.の`AWS の認証情報を設定するために必要な情報が含まれている CSV ファイルをダウンロードします。`の部分は、アクセスキーおよびシークレットアクセスキーの取得を意味している。「ユーザー→ユーザー名→セキュリティ認証情報→アクセスキー」の順にクリックし、アクセスキーを手動で作成する必要がある。

<br>

- 「Greengrass の Service Role を作成する」では、そのアカウントIDのAWS Greengrassが他のAWSサービス(S3やLambdaなど)にアクセスできるように権限設定をしている。具体的には、「Greengrass_ServiceRole」という名前のロールを作成し、ここに「AWSGreengrassResourceAccessRolePolicy」というAWS公式ポリシーを付与している。このポリシーが具体的に何のサービスへのアクセスを許可しているかは、IAM → ポリシーで名前を検索し表示することで確認できる。<p>
    - ハンズオン終了後にロールを解除する場合は「AWS IoT→設定→ロールをデタッチ(最下部)」を選択する必要がある。ロールそのものを削除する必要性は不明だが、ハンズオンには削除する記述は無いので、ハンズオン終了後も一旦残したままでよい。


<br>
<br>

### 3. Greengrassのセットアップ
### 3.1 Greengrassのセットアップ
- このセクションでは、Cloud9をコアデバイスとして登録する。ドキュメントの内容に従って、コアデバイス名、モノのグループ名、OSを指定し、発行されたインストールコマンドをCloud9のターミナル上で実行すると、GreengrassソフトウェアがCloud9にインストールされる。その後、AWSがCloud9をコアデバイスとして自動で認識し、マネジメントコンソールのGreengrassコアデバイスの画面から確認できるようになる。

<br>
<br>

### 3.2 IAMのセットアップ
- このセクションでは、コアデバイスが使用するIAMポリシーを「workshop_s3_iot_gg_policy」という名前で新たに作成し、「GreengrassV2TokenExchangeRole」というロールにアタッチする。具体的には、S3の操作、iotサービスの操作、Greengrassの操作を許可している。<p>
    - 現行のバージョンではデフォルトのJSONは4行ではなく11行あるが、いずれにせよ既存のJSONを削除してペーストすれば問題ない。

- この「GreengrassV2TokenExchangeRole」というロールは、一番初めにコアデバイスをセットアップした時に自動的に作成されるロールである。

<br>
<br>

### 4. コンポーネントの作成
### 4.1 コンポーネントの作成
- このセクションでは、実際にアーティファクトとレシピを作成する。<p>
- 以下のコマンドで、artifactsフォルダと.pyファイルを作成している。親ディレクトリ名は「GreengrassCore」となっているが、厳密にこれである必要はなく、何でもよい。

    ```python
    mkdir -p ~/environment/GreengrassCore/artifacts/com.example.HelloWorld/1.0.0 && touch ~/environment/GreengrassCore/artifacts/com.example.HelloWorld/1.0.0/hello_world.py
    ```

<br>

- 同様に、以下のコマンドでrecipesフォルダと.jsonファイルを作成している。

    ```python
    mkdir -p ~/environment/GreengrassCore/recipes && touch ~/environment/GreengrassCore/recipes/com.example.HelloWorld-1.0.0.json
    ```

<br>

- 最終的なディレクトリ構成は以下のようになる。
    ```
    GreengrassCore
    │
    ├ artifacts
    │   │
    │   └ com.example.HelloWorld
    │       └ 1.0.0
    │            └ hello_world.py
    │
    └ recipes
        └ com.example.HelloWorld-1.0.0.json
    ```
- アーティファクトとレシピの内容については、簡単なHello_Worldプログラムであるため割愛する。

<br>
<br>

### 4.2 コンポーネントの実行とテスト

- このセクションでは、デプロイ操作のうち「ローカルからのデプロイ」を行っている。
    - CMSのバックエンド開発では、コード作成 → ローカルデプロイ → 機能確認 という操作を繰り返して開発することになるので、重要。

- 3.で実行する以下のコマンドで、ローカルデプロイを行っている。
    - 1行目：デプロイコマンド
    - 2-3行目：レシピおよびアーティファクトディレクトリの指定
    - 4行目：デプロイを行う(既に存在する場合はマージする)コンポーネントとそのバージョンの指定
  ```python
  sudo /greengrass/v2/bin/greengrass-cli deployment create \
    --recipeDir ~/environment/GreengrassCore/recipes \
    --artifactDir ~/environment/GreengrassCore/artifacts \
    --merge "com.example.HelloWorld=1.0.0"
  ```
- 上記のように、アーティファクトとレシピが格納されているディレクトリは明示的に指定できるので、今回は両方ともGreengrassCoreディレクトリ内に存在するが、厳密に同じ階層にある必要はない。<p>

- デプロイ先は、マシンの`/greengrass/v2/packages/artifacts`および`recipes`である。編集した`~/environment/GreengrassCore`以下のコードが動いている訳ではない点に注意。<p>

- ハンズオンの手順に従いコンポーネントの起動およびメッセージの表示に成功したら、Cloud9で上記のディレクトリを開き、コンポーネントがデプロイされていることを確認する。

<br>
<br>

### 4.3 カスタムコンポーネントのパブリッシュ
- このセクションでは、デプロイ操作のうち「リモートからのデプロイ」を行っている。
    - CMSでは、主に開発が完了したバージョンのコンポーネントをAWS上に登録し、複数の端末に同時にデプロイする、という時に使用する。<p>

- S3バケットの作成、レシピの修正、アーティファクトのアップロードについては解説省略。
- 以下のコマンドにより、ローカルで作成したコンポーネントをGreengrassに登録する。
```python
cd /home/ubuntu/environment/GreengrassCore/recipes && aws greengrassv2 create-component-version  --inline-recipe fileb://com.example.HelloWorld-1.0.0.json --region $AWS_DEFAULT_REGION
```
- コマンド実行後、マネジメントコンソール上の「コンポーネント→マイコンポーネント」を開くと、作成したコンポーネントが登録されていることが確認できる。
- 「コンポーネントのクラウドからのデプロイ」では、マネジメントコンソール上からリモートデプロイを実行する。アーティファクトは同じものを流用しているので、リモートデプロイが成功したかどうかは、`/greengrass/v2/packages/recipes`を確認し、リモートデプロイ用のjsonに置き換わっているかどうかで確認できる。


<br>
<br>

### 5. Pub / Sub IPC
- このセクションでは、「pubsub」という仕組みを用いてコンポーネント間の通信を行う機能を実装している。
- pubsubは、「メッセージの発行(パブリッシュ)と購読(サブスクライブ)という仕組みを用いて、システムやコンポーネント間で非同期に通信を行う」通信モデルである。
- 詳細な定義と解説は他のドキュメントを参照。([参考サイト1](https://future-architect.github.io/articles/20230613a/)、[参考サイト2](https://laboratory.kiyono-co.jp/69/gcp/))
- Greengrassの文脈におけるpubsubは、「他のコンポーネントの動作をトリガーとして、別のコンポーネントを動作させる」仕組みと考えることができる。
    - CMSにおけるユースケースを見た方が理解しやすいと思うので、CMSの開発実践ドキュメントで原理コードと共に詳しく説明する予定。

<br>
<br>

### 5.1 パブリッシャーの実装
- ここでは、pubsubのうちパブリッシャー側のコンポーネントを新たに作成し、デプロイする。
- dummy_sensor.py はセンサーデータ測定を模倣したコードであり、平均と標準偏差から乱数を生み出している。
- example_publisher.py では、DummySensorクラスを使用してセンサーデータを生成し、それをJSONメッセージとしてmy/topicというトピックに発行している。発行は1秒おきにループするようになっている。

<br>
<br>

### 5.2 サブスクライバーの実装
- ここでは、pubsubのうちサブスクライバー側のコンポーネントを新たに作成し、デプロイする。
- example_subscriber.pyでは、my/topicにメッセージが発行された時、StreamHandlerクラスのon_stream_eventメソッドを実行し、受信したメッセージをログファイルに出力する。
- ハンズオンでは単にメッセージのやり取りをしているだけだが、実際のユースケースではon_stream_eventに様々なメソッドを適用することで、「メッセージの受信をトリガーにして特定の機能を実行する」という実装を行うことができる。<p>
- 重要な点は、パブリッシャーは「メッセージを送る」以上の事をしないし、サブスクライバーは「メッセージを受け取り、特定の動作を実行する」以上の事をしない、という点である。そのため、仮にパブリッシャー側でメッセージ送信に失敗したとしても、そのエラーがサブスクライバー側に波及することはなく、反対にサブスクライバー側でメッセージの受信に失敗しても、パブリッシャー側がエラーになることはない。これが「疎に連携」の意味する所である。<p>
- CMSでは多数のコンポーネントが動作しており、それぞれがpubsubシステムによって疎に連携している。仮にこれが、pubsubを使わない密な連携システムになっていると、どこか1つのコンポーネントがエラーを起こした場合、それが他のコンポーネントに波及し、システム全体がダウンする可能性が高まる。それを避けるための冗長性を持たせたシステムが、pubsubである。

<br>
<br>

### 片付け作業

- 基本的には、ハンズオンの「後片付け」に従えば問題ない。削除するべき項目は以下の通り。<p>
    - 新しく作成したIAMユーザー：
        - デフォルトではworkshop_user_delete_later<p>
    - コアデバイス設定：
        - 登録したコアデバイス、モノの設定、ポリシーを削除<p>
    - S3バケット：
        - 中身を空にしてからでないとバケットそのものを削除することができないので、空にする<p>
    - Cloud9：
        - これは「GreengrassV2Workshop」スタックを削除することで、自動で削除される。
