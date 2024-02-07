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
    - 今回は「feature/cmsunite」ブランチ、かつハッシュ値が「4bf84ba...」であるコンポーネントをインストールしたものを使用する。これはセンサーテスト実装直前のコミットである。
    - `cts-sensor`リポジトリをクローンし、`git switch feature/cmsunite`でブランチを切り替え、`git switch --detach 4bf84ba`でコミットを表示し、これをCMSにインストールする。

<br>

## 実施内容
- 今回は「RGBセンサーのLED点灯テスト機能」を実装する。
- 開発していくソースコードは、主に`cts-sensor/greengrass/components`の中にある。
- 中でも、「frontend_cms」にはフロントエンドのコードが、「artifacts」の中にはバックエンド(正しくはコンポーネントのアーティファクト)が存在する。
- その他、common系のフォルダには、各種設定ファイルが格納されており、一部を改変する。

<br>

## フロントエンド開発
- CMSのフロントエンドにはReactが使用されており、基本的には.tsxを使用して開発していく。
- 通常、新たに開発したコンポーネントを検証するには、そのつどローカルデプロイを実行する必要があるが、フロントエンドに限っては、既に起動しているCMSのコンポーネントを借りることで、デプロイせずとも即座に変更点を確認することができる。(詳細は[オリジン間リソース共有、CORS](https://zenn.dev/syo_yamamoto/articles/445ce152f05b02)を参照。)

<br>

### 準備
1. デプロイが完了しているCMSを起動し、任意のLANに接続する。
1. 開発環境のMacを同じLANに接続する。ここでMacのブラウザからCMSのアプリが開けるかを確認すると良い。
1. `cts-sensor/greengrass/components/artifacts/com.chitose-bio.cms.Web`コンポーネントを開き、.envファイルを作成、以下を記述しローカルデプロイする。<p>
    - これはCORSを許可するための環境変数である。
    ```
    CORS_ORIGINS=http://localhost:3001
    ```

    <br>

1. `cts-sensor/greengrass/components/frontend_cms`でCUIを開き、以下を実行する。<p>
    ```
    REACT_APP_API_HOST=http://192.168.n.n:5000 PORT=3001 yarn start
    ```
    - IPアドレスはCMSが実際に示す番号に合わせる。「PORT=」のポート番号は、.envで許可した番号と同じである必要がある。
1. ブラウザでCMSのアプリが起動すれば成功。稀にブラウザのキャッシュが原因でロード画面のまま変化しない場合があるので、その場合はプライベートウィンドウからアクセスするとよい。

<br>
<br>

### chakraUIについて
- CMSのUIには、[chakraUI](https://chakra-ui.com/getting-started)というReactライブラリが使用されている。これは一言で言えば、「CSSを使用しなくても、直感的かつ簡単に画一的なスタイルを有するHTMLを作成できる」ライブラリである。<p>
- 例として、以下の3つのコードを示す。<p>
    <details><summary>sample.html</summary><div>

    ```html
        <!DOCTYPE html>
        <html lang="en">
        <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Simple UI Example</title>
        <style>
        .container {
            margin: 20px;
            padding: 20px;
            border: 1px solid #ccc;
            border-radius: 8px;
        }
        .button {
            background-color: blue;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        .text {
            margin-bottom: 20px;
        }
        </style>
        </head>
        <body>

        <div class="container">
        <div class="text">サンプルテキスト</div>
        <button class="button">ボタン</button>
        </div>

        </body>
        </html>
    ```
    </div></details>

    <br>

    <details><summary>sample.tsx (chakraUIなし)</summary><div>

    ```tsx
    import React from 'react';

    export const App = () => {
    return (
        <div style={{ margin: "20px", padding: "20px", border: "1px solid #E2E8F0", borderRadius: "8px" }}>
        <p style={{ marginBottom: "20px" }}>サンプルテキスト</p>
        <button style={{ backgroundColor: "#3182CE", color: "white", padding: "8px 16px", border: "none", borderRadius: "4px", cursor: "pointer" }}>
            ボタン
        </button>
        </div>
    );
    }

    export default App;
    ```
    </div></details>

    <br>

    <details><summary>sample.tsx (chakraUIあり)</summary><div>

    ```tsx
    import React from 'react';
    import { Box, Button, Text } from '@chakra-ui/react';

    export const App = () => {
    return (
        <Box margin="20px" padding="20px" border="1px" borderColor="gray.200" borderRadius="8px">
        <Text marginBottom="20px">サンプルテキスト</Text>
        <Button colorScheme="blue">ボタン</Button>
        </Box>
    )}

    export default App;
    ```
    </div></details>

    <br>    

- 上記3つのコードそれぞれを[HTMLのプレイグラウンド](https://seleniumbase.io/w3schools/)および[chakraUIのプレイグラウンド](https://play.chakra-ui.com/playground?code=)に貼り付けてシミュレートすると、全て同じUIを表示する。しかし、chakraUIを使用した.tsxコードが最もシンプルであることが分かる。このように、Reactでフロントエンドを開発する際にchakraUIは便利である。
- 一方で、chakraUIのマークアップをHTMLにそのまま使用することはできず、React内でのみ使用可能なため、その点は注意が必要である。

<br>
<br>

### 開発
1. 「設定」のタブに図のようなUIを作成する。
    - 開発前<p>
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/7127020b-bba3-40b1-9db3-70bb387b099f)

    - 開発後(イメージ)<p>
    ![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/5ef8e4c0-4cb1-44e9-b88f-95580a1a8848)

1. `/cts-sensor/greengrass/components/frontend_cms/src/components/pages/Settings/Settings.tsx`を開き、コードを編集する。

    <details><summary>編集前のコード</summary><div>

    ```tsx
    import { Box, Container, Flex } from "@chakra-ui/react";
    import React from "react";
    import { Card } from "../../atoms/Card";
    import { MainTemplate } from "../../templates/MainTemplate";
    import { Routes, Route, Link, useLocation } from "react-router-dom";
    import { SoftwareUpdate } from "./SoftwareUpdate/SoftwareUpdate";
    import { SwitchMode } from "./SwitchMode/SwitchMode";

    type Props = {};

    const NAVI = [
    {
        label: "ソフトウェアの更新",
        to: "/settings/software_update",
    },
    {
        label: "計測モードの切替",
        to: "/settings/switch_mode",
    },
    ];

    export const Settings: React.FC<Props> = (props) => {
    const location = useLocation();
    console.log(location.pathname);
    return (
        <MainTemplate>
        <Box p="4">
            <Container maxW="container.xl">
            <Flex>
                {/* メニューが必要になったら使用する */}
                <Box width="300px">
                <Box
                    backgroundColor="white"
                    boxShadow="base"
                    rounded="md"
                    py="2"
                    px="2"
                >
                    {NAVI.map((navi, index) => (
                    <Link key={navi.to} to={navi.to}>
                        <Box
                        px="4"
                        py="4"
                        borderTop={index === 0 ? 0 : "1px"}
                        borderColor="gray.200"
                        backgroundColor={
                            navi.to === location.pathname ? "gray.50" : "inherit"
                        }
                        fontWeight={
                            navi.to === location.pathname ? "bold" : "normal"
                        }
                        >
                        {navi.label}
                        </Box>
                    </Link>
                    ))}
                </Box>
                </Box>
                <Box flex="1" ml="8">
                <Card>
                    <Routes>
                    <Route path="/software_update" element={<SoftwareUpdate />} />
                    <Route path="/switch_mode" element={<SwitchMode />} />
                    <Route path="/" element={<SoftwareUpdate />} />
                    </Routes>
                </Card>
                </Box>
            </Flex>
            </Container>
        </Box>
        </MainTemplate>
    );
    };

    ```
    </div></details>

    <br>

    <details><summary>編集後のコード</summary><div>

    ```tsx
    import { Box, Container, Flex } from "@chakra-ui/react";
    import React from "react";
    import { Card } from "../../atoms/Card";
    import { MainTemplate } from "../../templates/MainTemplate";
    import { Routes, Route, Link, useLocation } from "react-router-dom";
    import { SoftwareUpdate } from "./SoftwareUpdate/SoftwareUpdate";
    import { SwitchMode } from "./SwitchMode/SwitchMode";
    import { CheckRGB } from "./CheckRGB/CheckRGB"; // 新しいモジュールをインポートする。この時点ではまだ存在しない。

    type Props = {};

    const NAVI = [
    {
        label: "ソフトウェアの更新",
        to: "/settings/software_update",
    },
    {
        label: "実行モードの切替",
        to: "/settings/switch_mode",
    },
    {
        label: "RGBセンサーの点灯テスト",　// 項目を追加。これにより左端の選択項目が増える。
        to: "/settings/check_rgb",     // 選択項目をクリックした際のURL
    },
    ];

    export const Settings: React.FC<Props> = (props) => {
    const location = useLocation();
    return (
        <MainTemplate>
        <Box p="4">
            <Container maxW="container.xl">
            <Flex>
                {/* メニューが必要になったら使用する */}
                <Box width="300px">
                <Box
                    backgroundColor="white"
                    boxShadow="base"
                    rounded="md"
                    py="2"
                    px="2"
                >
                    {NAVI.map((navi, index) => {
                    const isCurrrent =
                        navi.to === location.pathname ||
                        (location.pathname.match(`^/settings/?$`) && index === 0);
                    return (
                        <Link key={navi.to} to={navi.to}>
                        <Box
                            px="4"
                            py="4"
                            borderTop={index === 0 ? 0 : "1px"}
                            borderColor="gray.200"
                            backgroundColor={isCurrrent ? "gray.50" : "inherit"}
                            fontWeight={isCurrrent ? "bold" : "normal"}
                        >
                            {navi.label}
                        </Box>
                        </Link>
                    );
                    })}
                </Box>
                </Box>
                <Box flex="1" ml="8">
                <Card>
                    <Routes>
                    <Route path="/software_update" element={<SoftwareUpdate />} />
                    <Route path="/switch_mode" element={<SwitchMode />} />
                    <Route path="/check_rgb" element={<CheckRGB />} />
                    /* check_rgbのURLを開くと、CheckRGB.tsxモジュールを読み込むよう追記 */
                    <Route path="/" element={<SoftwareUpdate />} />
                    </Routes>
                </Card>
                </Box>
            </Flex>
            </Container>
        </Box>
        </MainTemplate>
    );
    };
    ```
    </div></details>

    <br>

1. 次に、「Settings.tsx」と同じ階層に「CheckRGB」というフォルダーを作り、中に「CheckRGB.tsx」を作成する。

    <details><summary>CheckRGB.tsx</summary><div>

    ```tsx
    import React from "react";
    import { useMutation } from "react-query";
    import { Heading, HStack, Text, Switch } from "@chakra-ui/react";
    import { client } from "../../../../libs/api-client";

    export const CheckRGB: React.FC = () => {
    const toggleSensorMutation = useMutation((sensorState: boolean) => {
        const endpoint = sensorState
        ? "/api/sensors/rgb_light_on"
        : "/api/sensors/rgb_light_off";
        return client.post(endpoint);
    });
    //　sensorStateがTrueの時はrgb_light_on, Falseの時はrgb_light_offへPOSTリクエストを送る。

    const handleToggle = (event: React.ChangeEvent<HTMLInputElement>) => {
        toggleSensorMutation.mutate(event.target.checked);
    };
    //　toggleSensorMutationのブール値を反転させる。

    return (
        <div>
        <Heading as="h2" size="md" pb="2" mb="4" borderBottomWidth="1px">
            RGBセンサーの点灯テスト
        </Heading>
        <HStack spacing="120px">
            <Text fontSize="16px">
            右のスイッチをオンにすると、接続されているRGBセンサーが点灯します。
            <br />
            うまく点灯しない場合は、センサーとケーブルの接続状況を再確認してください。
            </Text>
            <Switch onChange={handleToggle} />
            <!--　スイッチを操作すると、handleToggle関数を呼び出す。 -->
        </HStack>
        </div>
    );
    };
    ```
    </div></details>

    <br>


1. 「localhost:3001」を開いているブラウザから、CMSの設定タブを表示する。<p>
    - 左端の選択項目に「RGBセンサーの点灯テスト」という項目が増えており、それをクリックしてテキスト、スイッチが表示されればフロントエンドの開発は完了。
    - フロントエンドのみなので、この時点でスイッチを押しても当然何も起こらない。

    <p>

    <img width="1000" alt="スクリーンショット 2024-02-05 15 59 16" src="https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/5fd9ea60-6721-4458-b698-de95c6a27aef">

<br>
<br>

## バックエンド開発
- CMSのバックエンドには、pythonのflaskが主に使用されている。
- バックエンドの動作検証には、毎回のローカルデプロイが必要となる。
- 加えて、「pubsub」という仕組みによって、各コンポーネントが疎結合している設計となっている。

<br>
<br>

### pubsubについて
- pubsubの正しい定義と解説は他のドキュメントに譲る。([参考サイト1](https://future-architect.github.io/articles/20230613a/)、[参考サイト2](https://laboratory.kiyono-co.jp/69/gcp/))、
- pubsubを簡単に説明すると、「複数の処理を緩やかに連携させつつ、連続的、または同時に実行するための手法」と考えることができる。

    <details><summary>pubsubの概念を示すデモコード</summary><div>

    ```python
    class PubSub:
        def __init__(self):
            self.subscribers = dict()
            # 空の辞書　self.subscribersを作成

        def subscribe(self, topic, callback):
        # トピックと関数を紐づける(サブスクライブする)処理
            if topic not in self.subscribers:
                self.subscribers[topic] = []
            self.subscribers[topic].append(callback)
            # 辞書が空だった場合、self.subscribersにtopic名をキーにした空のリストを作成
            # そのリストに、引数から与えられるcallback関数を追加

        def publish(self, topic, message=None):
            for callback in self.subscribers.get(topic, []):
                callback(message)
            # topicに紐づくcallback関数を全て取得し、引数messageを与えて実行する処理
            # ここではメッセージが発行されたかどうかが重要なので、messageの内容自体は空でもよい
            # 指定したtopicが存在しない場合は空のリスト[]を返す
            

    # デモメソッド:足し算
    def calculate_addition(message):
        result = 10 + 5 + 0
        print(f"Addition result: {result}")

    # デモメソッド:引き算
    def calculate_subtraction(message):
        result = 10 - 5 - 0
        print(f"Subtraction result: {result}")

    # デモメソッド:掛け算
    def calculate_multiplication(message):
        result = 10 * 5 * 0
        print(f"Multiplication result: {result}")

    # PubSubシステムのインスタンスを作成
    pubsub = PubSub()

    # トピック名を指定し、それに対するサブスクライバーとして2つのデモメソッドを登録
    pubsub.subscribe("calculation_topic", calculate_addition)
    pubsub.subscribe("calculation_topic", calculate_subtraction)
    pubsub.subscribe("calculation_topic", calculate_multiplication)

    # トピックに空のメッセージをパブリッシュして、トピックに紐づくメソッドをトリガー
    pubsub.publish("calculation_topic")
    ```
    </div></details>

    <br>

- デモコードでは、「calculation_topic」のパブリッシュがトリガーとなり、3つの計算メソッドが実行される。実際のアプリケーションでは、この計算メソッドが各種サービスを提供する機能にあたる。
- メッセージを送る側は、「メッセージを送る」以上の動作には関与せず、またメッセージを受け取る側は「メッセージを受け取る」以上の動作を期待していない。これにより、各機能が疎に連携する仕組みが実現し、仮にどこかのサービスで局所的なエラーが発生したとしても、それによりシステム全体がダウンするという可能性が低くなる。
- 下記のコードのように、pubsubを使わずにメソッドを直接呼び出す場合、各コードが密に連携してしまう。この状態でエラーハンドリングが適切に実装されていない場合、その例外が呼び出し元のコードに波及し、システム全体がダウンするリスクが高まる。

    <details><summary>pubsubを使わないコードの例</summary><div>

    ```python
    # デモメソッド:足し算
    def calculate_addition():
        result = 10 + 5
        print(f"Addition result: {result}")

    # デモメソッド:引き算
    def calculate_subtraction():
        result = 10 - 5
        print(f"Subtraction result: {result}")

    # デモメソッド:掛け算
    def calculate_multiplication():
        result = 10 * 5
        print(f"Multiplication result: {result}")

    # すべての計算メソッドを直接実行するメイン関数
    def execute_calculations():
        calculate_addition()
        calculate_subtraction()
        calculate_multiplication()

    # メイン関数を実行して、すべての計算メソッドをトリガー
    execute_calculations()
    ```
    </div></details>

    <br>

- なお上記のデモコードでは、pubsubの定義、実際のメソッド、サブスクライブ操作、パブリッシュ操作が1つのコードに収まっているが、CMSではそれぞれ分別して開発されている。

<br>
<br>

### 開発
- バックエンドで想定される流れは以下の通り。<p>
    - RGBセンサー点灯に使用する新しいトピックを作成する。(本来、トピックを作成するという概念はないが、CMSでは設計上のルールを設けている。)
    - RGBセンサーを点灯・消灯させるコードを作成する。
    - フロントエンドからのリクエストを受ける、APIエンドポイントを作成する。
    - エンドポイントへのリクエストをトリガーとして、トピックのメッセージを発行する仕組みを作成する。
    - トピックをサブスクライブし、RGBセンサーの点灯・消灯メソッドを呼び出す仕組みを作成する。
