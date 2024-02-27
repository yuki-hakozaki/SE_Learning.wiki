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
- CMSのフロントエンドにはReactが使用されており、基本的にはTypescriptを使用して開発していく。

<p>

- コンポーネントを新たに開発した場合は、通常はそのつどデプロイを行って動作確認を行う必要がある。
    - コンポーネントの多くは、物理的なセンサーやそのライブラリ、またはGreengrassのPubSubに依存して動作しており、本体にデプロイしなければ動作確認が困難であるため。

<p>

- 一方で、フロントエンドに限っては毎回のデプロイは必要ない。
    - WebAPIを利用して、既にデプロイされているCMSのコンポーネントにアクセスすることができるため。
    - これにより、フロントエンドの動作確認は、開発環境でテスト用のサーバーを起動するだけで済み、また変更点もホットリロードにより即座に反映される。
    - この仕組みを利用するには、[オリジン間リソース共有、CORS](https://zenn.dev/syo_yamamoto/articles/445ce152f05b02)の設定が必要なので、下記の準備セクションにて設定する。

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

### ChakraUIについて
- CMSのUIには、[ChakraUI](https://chakra-ui.com/getting-started)というReactベースのUIコンポーネントライブラリが使用されている。<p>
    - ChakraUIは、UIを表示するためのエレメントがあらかじめコンポーネント化されており、UIの要素やスタイルをシンプルに記述することができる。



        <details><summary>chakraUIなしのコード例</summary><div>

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


        <details><summary>chakraUIありのコード例</summary><div>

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

    <p>

    - [プログレスバー](https://chakra-ui.com/docs/components/progress)や[ダイアログ](https://chakra-ui.com/docs/components/alert-dialog)などの視覚効果の高いUIや、[スライダー](https://chakra-ui.com/docs/components/slider)、[モーダル](https://chakra-ui.com/docs/components/modal)などのインタラクティブなUIなども簡単に実装することができる。
    - その他、UIの表示や制御に特化した[カスタムフック](https://chakra-ui.com/docs/hooks/use-boolean)も用意されている。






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
    - このコードでは、スイッチの状態によってtoggleSensorMutationの値を決定し、LEDをオンオフさせるためのリクエストを送信している。

    <br>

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
        - ブラウザコンソールのネットワークタブを開きながら操作すると、リクエストを出していることを確認できる。

    <p>

    - フロントエンドのみなので、この時点でスイッチを押してもまだ何も起こらない。

    <p>

    <img width="1000" alt="スクリーンショット 2024-02-05 15 59 16" src="https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/5fd9ea60-6721-4458-b698-de95c6a27aef">

<br>
<br>

## バックエンド開発
- CMSのバックエンドには、主にpythonが使用されている。
     - WebアプリのフレームワークとしてはFlask、コンポーネント間の連携システムには、Greengrassのpython用SDKである[AWS IoT Device SDK](https://aws.github.io/aws-iot-device-sdk-python-v2/)が使用されている。

<p>

- バックエンドの動作検証には、毎回のローカルデプロイが必要となる。
- CMSで動作するコンポーネント間の連携には、PubSubという仕組みが使われている。

<br>
<br>

### PubSubについて

- PubSubは、「メッセージの発行(パブリッシュ)と購読(サブスクライブ)という仕組みを用いて、システムやコンポーネント間で非同期に通信を行う」通信モデルである。
- 詳細や正確な定義ついては他のドキュメントに譲る。([参考サイト1](https://future-architect.github.io/articles/20230613a/)、[参考サイト2](https://laboratory.kiyono-co.jp/69/gcp/))

<p>

- 例として、CMSでは以下のような仕組みでコンポーネント同士が連携している部分がある。
    - フロントエンドからAPIエンドポイントにリクエストがあった場合、指定したトピックに空のメッセージを送る。(パブリッシャー)
    - 購読しているトピックにメッセージが送られた場合、それをトリガーにして各種メソッドを実行する。(サブスクライバー)

- トピックを介してコンポーネント間で非同期的に通信を行うことで、直接的な依存関係を持たずにセンサー機能実行の命令が伝達される。これにより、各コンポーネントの疎結合が実現でき、システム全体の保守性や拡張性を高めることができる。

<br>
<br>

### 開発
- バックエンドで想定される流れは以下の通り。<p>
    - RGBセンサー点灯に使用する新しいトピックを作成する。
        - 本来、トピックを作成するという概念はないが、CMSでは設計上のルールとして各トピックを定数として定義している。

    <p>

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
        - cmd/{package}/{component}/{target}/{action}
            - package: パッケージ名。現状はcmsかcmsrgb。
            - component: メッセージの発行元のコンポーネント。今回は「com.chitose-bio.cms.Web」から発行するので、webとなっている。
            - target: メッセージの送信先のコンポーネント。今回は「com.chitose-bio.cms.RGBSensor」で受けるので、rgbとなっている。
            - action: 実行操作。ここではlight_onかlight_offになっている。

        <p>

        - 左側の定数名は、分かりやすい範囲で自由に記述する。
        - なお、トピックそのものは単なる文字列でしかなく、本来は何らかの意味を持つ必要はない(極論、"abcdefg"などでも機能はする)。PubSubが動作する上で重要なのは、そのトピック=文字列を、パブリッシャーとサブスクライバーの間で共有していることである。

    <br>
    <br>

1. `cts-sensor/greengrass/components/artifacts/com.chitose-bio.cms.RGBSensor`を開き、「rgb_check.py」というファイルを作成する。
    - このアーティファクトディレクトリは、RGBセンサーの機能全般に関するコードが格納されている。
    - rgb_check.pyには、以下を記述する。このコードでは、LightStateの状態によってLEDのオンオフを切り替える処理を実装している。

    <p>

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
    - sensors.pyは、各種センサー機能をトリガーするAPIエンドポイントをまとめたファイルである。
    - ここでは、各エンドポイントにリクエストが送られると、指定したトピックにメッセージを送る。つまりPubSubにおけるパブリッシャーの機能が記述されている。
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
    
    - `/api/sensors/rgb_light_on`にリクエストが渡されると、`api_sensors_rgb_light_on`関数が実行される。これはcommon.pubsubモジュールの`publish_message`関数を呼び出し、1.で作成したトピック`CMD_RGB_LIGHT_CHECK_ON`に対して空のメッセージを発行している。つまり、この仕組みがPubSubにおける「パブリッシャー」の役割を果たす。
    - `/api/sensors/rgb_light_off`についても同様のことが起こる。
    - CMSにおけるPubSubは、「メッセージが発行された」という情報そのものをトリガーとしているので、メッセージ内容は空でもよい。

    <br>

    - FlaskでURLのルーティングを行う場合は、通常`@app.route("/endpointURL", methods=["POST"])`という構文を使用する。しかし、sensors.pyにはインポート文の直下に以下のような変数が定義されている。

    ```python
    bp = Blueprint("sensors", __name__, url_prefix="/api/sensors")

    # ”変数名”(bpでなくてもよい) = Blueprint("識別名",__name__, url_prefix="URLの接頭辞")　という記述ルール
    ```
    - これは[Blueprint](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/blueprints.html)と呼ばれるFlaskの機能の一つである。
    - このため、「app.route」の代わりに「bp.route」と入力すると、その先でルーティングするURLの先頭に、自動的に`url_prefix`で指定したURLが挿入されるようになる。
    - `@bp.route("/rgb_light_on", methods=["POST"])`と記述した場合は、実際には`/api/sensors/rgb_light_on`に対するルーティングを行なっていることになる。


    
    <br>
    <br>

1. `cts-sensor/greengrass/components/artifacts/com.chitose-bio.cms.RGBSensor/subscribes`を開き、「check_light_on.py」および「check_light_off.py」を作成する。
    - このディレクトリには、RGBセンサーの機能をトリガーするための、PubSubサブスクライバーの設定ファイルが格納されている。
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

    <br>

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

    - 前述の通り、パブリッシャーやサブスクライバーの機能は、「AWS IoT Device SDK v2」の[awsiot.greengrasscoreipc](https://aws.github.io/aws-iot-device-sdk-python-v2/awsiot/greengrasscoreipc.html)というモジュールによって提供されている。
    - こちらはドキュメントが英語かつ膨大なので、具体的な実装例は[Greengrasの公式ドキュメント](https://docs.aws.amazon.com/ja_jp/greengrass/v2/developerguide/ipc-publish-subscribe.html)を参照。CMSはIPCクライアントV1を使用しているので、最下部にあるV1の実装例を参照する。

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
