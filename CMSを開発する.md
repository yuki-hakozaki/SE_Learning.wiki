## 内容
これまでの情報を活用し、実際にCMSを開発する。

<br>

## 実施環境・準備物・ツール

- Mac PC macOS sonoma 14.1.2
    - python3 3.9.6　(pyenv)
    - Node　v18.18.1 (nodenv)


<p>

- AWSアカウント
    - 3324~ で始まるアカウントは、CMS開発用アカウント(α版)
    - 5675~ で始まるアカウントは、Mi-MAP開発環境アカウント(β版)
    - 7473~ で始まるアカウントは、Mi-MAP本番環境アカウント(正式版)

<p>

- CMSv1
    - 今回は「feature/cmsunite」ブランチのコンポーネントをインストールしたものを使用する。

<br>

## 実施内容
- 今回は「RGBセンサーのLED点灯テスト機能」を実装する。
- 開発していくソースコードは、主に`cts-sensor/greengrass/components`の中にある。
- 中でも、「frontend_cms」にはフロントエンドのコードが、「artifacts」の中にはバックエンド(正しくはコンポーネントのアーティファクト)が存在する。
- その他、common系のフォルダには、各種設定ファイルが格納されており、一部を改変する。

<br>

## フロントエンド開発
- CMSのフロントエンドにはReactが使用されており、基本的には.tsxを使用して開発していく。
- 通常、新たに開発したコンポーネントを検証するには、そのつどローカルデプロイを実行する必要があるが、フロントエンドに限っては、既に起動しているCMSのコンポーネントを借りることで、デプロイせずとも即座に変更点を確認することができる。(詳細はオリジン間リソース共有、CORSを参照。)

<br>

### 準備
1. デプロイが完了しているCMSを起動し、任意のLANに接続する。
1. 開発環境のMacを同じLANに接続する。ここでMacのブラウザからCMSのアプリが開けるかを確認すると良い。
1. `cts-sensor/greengrass/components/artifacts/com.chitose-bio.cms.Web`コンポーネントを開き、.envファイルを作成、以下を記述しローカルデプロイする。<p>
    - これはCORSを許可するための環境変数である。現在のリポジトリには既に存在するかも知れないので、その場合は新規作成不要。
    ```
    CORS_ORIGINS=http://localhost:3001
    ```

    <br>

1. `cts-sensor/greengrass/components/frontend_cms`でCUIを開き、以下を実行する。<p>
    ```
    REACT_APP_API_HOST=http://192.168.n.n:5000 PORT=3001 yarn start
    ```
    - IPアドレスは実際のものに合わせる。「PORT=」のポート番号は、.envで許可した番号と同じである必要がある。
1. ブラウザでCMSのアプリが起動すれば成功。稀にブラウザのキャッシュが原因でロード画面のまま変化しない場合があるので、その場合はプライベートウィンドウからアクセスするとよい。

<br>
<br>

### 開発
「設定」のタブに図のようなUIを作成する。
- 開発前<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/7127020b-bba3-40b1-9db3-70bb387b099f)

- 開発後<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/5ef8e4c0-4cb1-44e9-b88f-95580a1a8848)



