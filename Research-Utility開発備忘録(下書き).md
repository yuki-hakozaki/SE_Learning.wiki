## Research Utility開発備忘録

### Research Utilityの仕組み

- Research Utility におけるConverter、Transformerの本体は、pythonライブラリとしてインストールした「data-layer-utility」である。
- data-layer-utilityには、さらに3つのパッケージが含まれている。<p>
    - data-layer-utility
        - 本来はMiMAP環境のデータを扱うためのパッケージだが、ここでは主にS3バケットからのファイル読み込み・書き込みのためのパッケージとして使われる。<p>
    - data-science-utility
        - ConverterやTransformerを実行する関数が含まれているパッケージ。基本的には、外部のpythonファイルからこの中の関数を呼び出して各種機能を実行する。<p>
    - data-transformer
        - 個別のセンサーIDに対するTransform処理を記述したファイルが格納されているパッケージ。data-science-utility内の関数から呼び出される。なお、Converter処理はdata-science-utility内の関数に組み込まれているため、パッケージとして独立していない。
        
<br>

- 上記を踏まえた上で、[research-utilityを動かすためのデモコード](https://github.com/chitose-ai/SE_Learning/tree/working/research-utility%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99%E3%81%9F%E3%82%81%E3%81%AE%E3%83%87%E3%83%A2%E3%82%B3%E3%83%BC%E3%83%89)内にある「conversion_default.py」を確認すると、Convert処理は「data-science-utility」から「convert_all」関数を呼び出す所から始まることが分かる。
```python
# conversion_default.py

import dotenv
import boto3
import data_science_utility.conversion　# パッケージのインポート
from converters_config import CONVERTERS_CONFIG

dotenv.load_dotenv()
boto3.setup_default_session()
BUCKET_NAME = ""

data_science_utility.conversion.convert_all( # convert_all関数の呼び出し
    bucket_name=BUCKET_NAME,
    # converters=CONVERTERS_CONFIG,
    # batch_ids=[""],
    # sensor_ids=[""],
    # skip_already_converted=False,
    # exclude=[""]
)
```
<br>

- 同様に、Transform処理は「transformation.py」にて「transform_all」関数を呼び出すことにより実行される仕組みになっている。
```python
# transformation.py

import dotenv
import boto3
import data_science_utility.transformation # パッケージのインポート
from transformers_config import TRANSFORMERS_CONFIG

dotenv.load_dotenv()
boto3.setup_default_session()
BUCKET_NAME = ""



data_science_utility.transformation.transform_all(　 # transform_all関数の呼び出し
    bucket_name=BUCKET_NAME,
    # transformers=TRANSFORMERS_CONFIG,
    # batch_ids=[""],
    # sensor_ids=[""],
    # skip_already_transformed=False,
    # exclude=[""]
)
```
- convert_all関数およびtransform_all関数は、それぞれpythonパッケージの`../site-packages/data_science_utility/conversion/convert.py`および`../site-packages/data_science_utility/transformation/transform.py`に定義されている。
- 以下に、Converter、Transformerを実行する流れの概略図を示す。
    - 実際はより細かい関数の呼び出しが行われている。VScode上でリポジトリを開き、関数をクリックしてF12キーを押すと、関数の呼び出し元や呼び出し先を表示することができるので、より詳細な実行経路を追跡することができる<p>
![convert](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/cce1866f-3bfb-4c2a-9915-303cde64973e)<p>
![transform](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/9d4fe328-b362-4ef7-ac14-0c9b90d41b4f)




### プローブチェッカー利用機能の開発
