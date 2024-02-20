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
    - 今回は「feature/cmsunite」ブランチ、かつハッシュ値が「0ae7270...」であるコンポーネントをデプロイ済のものを使用する。これはセンサーテスト実装直前のコミットである。
    - Macのgitで`cts-sensor`リポジトリをクローンし、`git switch feature/cmsunite`でブランチを切り替え、`git switch --detach 0ae7270`でコミットを表示し、これをCMSにデプロイする。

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
<br>

### 準備
1. デプロイが完了しているCMSを起動し、任意のLANに接続する。
1. 開発環境のMacを同じLANに接続し、MacのブラウザからCMSのアプリが開けるかを確認する。
1. Macで`cts-sensor/greengrass/components/artifacts/com.chitose-bio.cms.Web`コンポーネントを開き、.envファイルを作成、以下を記述しローカルデプロイする。<p>
    - これはCORSを許可するための環境変数である。
    ```
    CORS_ORIGINS=http://localhost:3001
    ```

    <br>

1. `cts-sensor/greengrass/components/frontend_cms`でCUIを開き、以下を実行する。<p>
    ```
    REACT_APP_API_HOST=http://{CMSのローカルIP}:5000 PORT=3001 yarn start
    ```
    - IPアドレスはCMSが実際に示す番号に合わせる。「PORT=」のポート番号は、.envで許可した番号と同じである必要がある。
1. ブラウザでCMSのアプリが起動すれば成功。
    - 稀にブラウザのキャッシュが原因でロード画面のまま変化しない場合があるので、その場合はプライベートウィンドウからアクセスするとよい。
    - それでもロード画面から変化しない場合は、CMS内の`/greengrass/v2/packages/artifacts/com.chitose-bio.cms.Web`を確認し、.envファイルが存在することを確認する。存在しない場合はローカルデプロイをやり直す。

<br>
<br>

### chakraUIについて
- CMSのUIには、[chakraUI](https://chakra-ui.com/getting-started)というReactライブラリが使用されている。これは「CSSを使用しなくても、簡単に画一的なスタイルを有するHTMLを作成できる」ライブラリである。<p>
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

- 上記3つのコードそれぞれを[HTMLのプレイグラウンド](https://seleniumbase.io/w3schools/)および[chakraUIのプレイグラウンド](https://play.chakra-ui.com/playground?code=)に貼り付けてシミュレートすると、全て同じUIを表示する。しかし、chakraUIを使用した.tsxコードが最もシンプルであることが分かる。このように、Reactでフロントエンドを開発する際にchakraUIは有用となる。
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
    - 左端の選択項目に「RGBセンサーの点灯テスト」という項目が増えており、それをクリックしてテキスト、スイッチが表示されればフロントエンドの開発は完了。<p>
    - スイッチをオンにすると`/api/sensors/rgb_light_on`に、オフにすると`/api/sensors/rgb_light_off`にPOSTリクエストを送る。
        - ブラウザコンソールのネットワークタブを開きながら操作すると、リクエストを出していることを確認できる。<p>
    - フロントエンドのみなので、この時点でスイッチを押してもまだ何も起こらない。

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
- pubsubを簡単に説明すると、「メッセージの発行(パブリッシュ)と購読(サブスクライブ)という仕組みを用いて、複数のプログラムを疎に連携させる仕組み」である。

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

    # トピック名を指定し、それに対するサブスクライバーとして3つのデモメソッドを登録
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
- 下記のコードのように、pubsubを使わずにメソッドを直接呼び出す場合、各コードが密に連携してしまう。この状態で、各サービス内でエラーハンドリングが適切に実装されていない場合、その例外が呼び出し元のコードに波及し、システム全体がダウンするリスクが高まる。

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
    - RGBセンサー点灯に使用する新しいトピックを作成する。
        - 本来、トピックを作成するという概念はないが、CMSでは設計上のルールとして各トピックを環境変数として設定している。<p>
    - RGBセンサーを点灯・消灯させるコードを作成する。
    - フロントエンドからのリクエストを受ける、APIエンドポイントを作成する。
    - エンドポイントへのリクエストをトリガーとして、トピックのメッセージを発行する仕組みを作成する。
    - トピックをサブスクライブし、RGBセンサーの点灯・消灯メソッドを呼び出す仕組みを作成する。

<br>
<br>

1. `cts-sensor/greengrass/components/common_cms/constants/local_topics.py`を開き、トピックとして末尾に以下を追記する。
    ```python
    CMD_RGB_LIGHT_CHECK_ON = "cmd/cms/web/rgb/light_on"
    CMD_RGB_LIGHT_CHECK_OFF = "cmd/cms/web/rgb/light_off"
    ```
    - トピックの作成規則は以下に従う。
        - cmd/{package}/{component}/{target}/{action} <p>
            - package: パッケージ名。現状はcmsかcmsrgb。
            - component: メッセージの発行元のコンポーネント。今回は「com.chitose-bio.cms.Web」から発行するので、webとなっている。
            - target: メッセージの送信先のコンポーネント。今回は「com.chitose-bio.cms.RGBSensor」で受けるので、rgbとなっている。
            - action: 実行操作。ここではlight_onかlight_offになっている。

        <br>

        - 左側の変数名は、分かりやすい範囲で自由に記述する。
        - なお、トピックそのものは単なる文字列でしかなく、本来は何らかの意味を持つ必要はない(極論、"abcdefg"などでも機能はする)。pubsubが動作する上で重要なのは、そのトピック=文字列を、パブリッシャーとサブスクライバーの間で共有していることである。

    <br>
    <br>

1. `cts-sensor/greengrass/components/artifacts/com.chitose-bio.cms.RGBSensor`を開き、「rgb_check.py」というファイルを作成する。
    - このアーティファクトディレクトリには、RGBセンサーの機能全般に関するコードが格納されている。
    - rgb_check.pyには、以下を記述する。このファイルによって、センサーLEDの実際の点灯操作が行われる。
    <details><summary>rgb_check.py</summary><div>

    ```python
    import time
    import serial
    import configparser
    import common_cms.constants
    import logging
    from enum import Enum

    # 定数定義
    BAUD_RATE = 500000

    # 光源の強度
    LIGHT_INTENSITY_ON = 70
    LIGHT_INTENSITY_OFF = 0
    GAIN_MODE = "0"


    class LightState(Enum):
        ON = 1
        OFF = 0


    def change_light_state(state: LightState):
        config = configparser.ConfigParser()
        config.read(common_cms.constants.devices.RGB_SENSOR_CONFIG_FILE)
        value = config[common_cms.constants.devices.RGB_SENSOR_CONFIG_SECTION][
            common_cms.constants.devices.DEVICE_CONFIG_KEY_INTERFACE
        ]
        # いくつかの環境変数を経由し、RGBセンサーが接続しているUSBポート番号を取得してvalueに代入している。
        # ポート番号は、CMS本体内の/cms/devices/rgb.confに記されている。これはRGB含め、いくつかのセンサーを読み込んだ順番によってUSB0〜USB3の間で変化する。

        usb_port_name = "/dev/tty" + value
        # CMS本体の/devにあるシリアルデバイスとの接続を行うファイルを読み込む

        light_intensity = (
            LIGHT_INTENSITY_ON if state == LightState.ON else LIGHT_INTENSITY_OFF
        )
        # change_light_stateを呼び出す時の引数LightStateがONかOFFかによって、光源の強度を変える

        sensor_serial = None
        # sensor_serialの初期化

        try:
            sensor_serial = serial.Serial(usb_port_name, BAUD_RATE)
            # シリアル通信を行うための構文
            time.sleep(2)
            command = f"S,{light_intensity},{GAIN_MODE},\r".encode("utf-8")
            # センサーにコマンドを送るための構文
            sensor_serial.write(command)
            # センサーに書き込み
            time.sleep(0.5)
            response = sensor_serial.read(3).decode("utf-8")
            return response.startswith("OK")

        except Exception as e:
            logging.error(f"センサーの接続に失敗しました: {e}")
            raise
        finally:
            if sensor_serial:
                sensor_serial.close()

    ```
    </div></details>

    <br>
    <br>

1. `cts-sensor/greengrass/components/artifacts/com.chitose-bio.cms.Web/controllers/api/sensors.py`を開く。
    - sensors.pyは、各種センサー機能をトリガーするためのAPIエンドポイントをまとめたファイルである。
    - ここでは、各エンドポイントにリクエストが送られると、指定したトピックにメッセージを送る。つまりpubsubにおけるパブリッシャーの機能が記述されている。
    - フロントエンド側で、スイッチ操作により`/api/sensors/rgb_light_on`と`/api/sensors/rgb_light_off`にPOSTリクエストを送る仕組みを作成したので、それを受ける側の仕組みをここに作成する。
    - sensors.pyの末尾に以下を追記する。

    ```python
    @bp.route("/rgb_light_on", methods=["POST"])
    def api_sensors_rgb_light_on():
        common.pubsub.publish_message(
            common_cms.constants.local_topics.CMD_RGB_LIGHT_CHECK_ON, {}
        )
        return jsonify({"result": True})


    @bp.route("/rgb_light_off", methods=["POST"])
    def api_sensors_rgb_light_off():
        common.pubsub.publish_message(
            common_cms.constants.local_topics.CMD_RGB_LIGHT_CHECK_OFF, {}
        )
        return jsonify({"result": True})
    ```

    <br>
    
    - `/api/sensors/rgb_light_on`にリクエストが渡されると、`api_sensors_rgb_light_on`関数が実行される。これはcommon.pubsubモジュールの`publish_message`関数を呼び出し、1.で作成したトピック`CMD_RGB_LIGHT_CHECK_ON`に対して空のメッセージを発行している。この仕組みがpubsubにおける「パブリッシャー」の役割を果たす。
    - `/api/sensors/rgb_light_off`についても同様のことが起こる。
    - CMSにおけるpubsubは、「メッセージが発行された」という情報そのものをトリガーとしているので、メッセージ内容は空でもよい。

    <p>

    - flaskでURLのルーティングを行う場合は、通常`@app.route("/endpointURL", methods=["POST"])`という構文を使用する。しかし、sensors.pyにはインポート文の直下に以下のような変数が定義されている。

    ```python
    bp = Blueprint("sensors", __name__, url_prefix="/api/sensors")

    # ”変数名”(bpでなくてもよい) = Blueprint("識別名",__name__, url_prefix="URLの接頭辞")　という記述ルール
    ```
    - このため、「app.route」の代わりに「bp.route」と入力すると、その先でルーティングするURLの先頭に、自動的に`url_prefix`で指定したURLが挿入されるようになる。
    - そのため、`@bp.route("/rgb_light_on", methods=["POST"])`と記述した場合は、実際には`/api/sensors/rgb_light_on`に対するルーティングを行なっていることになる。


    
    <br>
    <br>

1. `cts-sensor/greengrass/components/artifacts/com.chitose-bio.cms.RGBSensor/subscribes`を開き、「check_light_on.py」および「check_light_off.py」を作成する。
    - このディレクトリには、RGBセンサーの機能を実行するためのpubsubサブスクライバーの設定ファイルが格納されている。
    - check_light_on.pyには、以下を記述する。

    <details><summary>check_light_on.py</summary><div>

    ```python
    import awsiot.greengrasscoreipc.client as client
    from awsiot.greengrasscoreipc.model import SubscriptionResponseMessage
    import logging
    import common_cms.constants
    import common.pubsub
    from rgb_check import change_light_state, LightState

    logger = logging.getLogger(__name__)


    class StreamHandler(client.SubscribeToTopicStreamHandler):
        def __init__(self):
            super().__init__()

        def on_stream_event(self, event: SubscriptionResponseMessage) -> None:
            logger.debug("on_stream_event")
            change_light_state(LightState.ON)

        def on_stream_error(self, error: Exception) -> bool:
            logger.error("on_stream_error")
            logger.error(error, exc_info=True)
            return False

        def on_stream_closed(self) -> None:
            logging.debug("{}.on_stream_closed")


    def subscribe():
        handler = StreamHandler()
        return common.pubsub.subscribe(
            topic=common_cms.constants.local_topics.CMD_RGB_LIGHT_CHECK_ON,
            handler=handler,
        )

    ```
    </div></details>

    - 初めに`StreamHandler`クラスを定義している。その中の`on_stream_event`メソッドにより、2.で作成した`rgb_check.py`の`change_light_state`メソッドが、引数`LightState.ON`で呼び出されている。<p>
    - `subscribe`関数では、`CMD_RGB_LIGHT_CHECK_ON`トピックをサブスクライブし、メッセージを待ち受ける。トピックにメッセージが送られると、インスタンス化した`StreamHandler`クラスのメソッドが実行される。<p>
    - 同様に、check_light_off.pyに以下を記述する。

    <details><summary>check_light_off.py</summary><div>

    ```python
    import awsiot.greengrasscoreipc.client as client
    from awsiot.greengrasscoreipc.model import SubscriptionResponseMessage
    import logging
    import common_cms.constants
    import common.pubsub
    from rgb_check import change_light_state, LightState

    logger = logging.getLogger(__name__)


    class StreamHandler(client.SubscribeToTopicStreamHandler):
        def __init__(self):
            super().__init__()

        def on_stream_event(self, event: SubscriptionResponseMessage) -> None:
            logger.debug("on_stream_event")
            change_light_state(LightState.OFF)

        def on_stream_error(self, error: Exception) -> bool:
            logger.error("on_stream_error")
            logger.error(error, exc_info=True)
            return False

        def on_stream_closed(self) -> None:
            logging.debug("{}.on_stream_closed")


    def subscribe():
        handler = StreamHandler()
        return common.pubsub.subscribe(
            topic=common_cms.constants.local_topics.CMD_RGB_LIGHT_CHECK_OFF,
            handler=handler,
        )
    ```
    </div></details>

    <br>

    - パブリッシャーやサブスクライバーの機能は、「AWS IoT Device SDK v2」の[awsiot.greengrasscoreipc](https://aws.github.io/aws-iot-device-sdk-python-v2/awsiot/greengrasscoreipc.html)というモジュールによって提供されている。
    - 上記はドキュメントが英語かつ膨大なので、具体的な実装例は[Greengrasの公式ドキュメント](https://docs.aws.amazon.com/ja_jp/greengrass/v2/developerguide/ipc-publish-subscribe.html)を参照。CMSはIPCクライアントV1を使用しているので、最下部にあるV1の実装例を参照する。

    <br>
    <br>

1. `cts-sensor/greengrass/components/artifacts/com.chitose-bio.cms.RGBSensor/rgb_sensor_main.py`を編集する。
    - このファイルは、RGBセンサーに関連する機能全般を管理している。
    - まず4.で作成したサブスクライバーである「check_light_on.py」および「check_light_off.py」をインポートする。
    ```python
    import subscribes.check_light_on
    import subscribes.check_light_off
    # 上記二行を、rgb_sensor_main.pyのインポート文が列挙してあるブロックのどこかに挿入する。
    ```
    - 次に、サブスクライバーを起動するための行を追加する。
    ```python
    subscribes.check_light_on.subscribe()
    subscribes.check_light_off.subscribe()
    # subscribes.change_display_gain.subscribe(sensor)の下あたりに挿入するとよい。
    ```
    - rgb_sensor_main.pyは、デプロイ後にレシピファイルによって自動で起動するように指定されているので、これまでに作成したRGBテスト機能も自動で起動する。
    - これにより、バックエンド側の実装が完了した。

<br>
<br>

## デプロイ

- すべての変更を保存し、ローカルデプロイを実行する。デプロイ完了後、CMSのアプリを起動する。

    ```python
    # 再掲：ローカルデプロイは、cts-sensor/greengrassディレクトリで、以下のコマンドを実行する。

    python -m deploy cmsunite local merge --host={ip_addr} --password={cms_admin_password} --profile={aws_profile}
    ```
- RGBセンサーをCMSに接続し、通常の手順に従って「センサーを読み込み」ボタンを押してRGBセンサーを読み込む。
- 「設定」タブから「RGBセンサーの点灯テスト」を選択し、スイッチを切り替える。RGBセンサーが点灯したら、実装完了。
