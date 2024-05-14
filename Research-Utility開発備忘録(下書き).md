## Research Utility開発備忘録

### Research Utilityの仕組み

- Research Utility におけるConverter、Transformerの本体は、pythonライブラリとしてインストールした「data-layer-utility」に存在する。
- data-layer-utilityには、さらに3つのパッケージが含まれている。<p>
    - [data-layer-utility](https://github.com/chitose-ai/data-layer-utility/tree/main/src/data_layer_utility)
        - 本来はMiMAP環境のデータを扱うためのパッケージだが、ここでは主にS3バケットからのファイル読み込み・書き込みのためのパッケージとして使われる。<p>
    - [data-science-utility](https://github.com/chitose-ai/data-layer-utility/tree/main/src/data_science_utility)
        - ConverterやTransformerを実行する関数が含まれているパッケージ。基本的には、外部のpythonファイルからこの中の関数を呼び出して各種機能を実行する。<p>
    - [data-transformer](https://github.com/chitose-ai/data-layer-utility/tree/main/src/data_transformer)
        - 個別のセンサーIDに対するTransform処理を記述したファイルが格納されているパッケージ。data-science-utility内の関数から呼び出される。なお、Converter処理はdata-science-utility内の関数に組み込まれているため、パッケージとして独立していない。

    <br>

    <details><summary>つまり、Research Utilityのpip installでは、このようにパッケージがインストールされている。</summary><div><br>

    ```
    Reserch Utility
    │
    ├─research-utility
    │
    ├─data-layer-utility
    │  ├─data-layer-utility
    │  ├─data-science-utility
    │  └─data-transformer
    │
    └─ctsml
    ```
    </div></details>

---

<br>

- 上記説明にもある通り、Research Utility におけるConverter、Transformerは、基本的にはdata-science-utility内の各コードを呼び出すことで実行される。
- 例として、[research-utilityを動かすためのデモコード](https://github.com/chitose-ai/SE_Learning/tree/working/research-utility%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99%E3%81%9F%E3%82%81%E3%81%AE%E3%83%87%E3%83%A2%E3%82%B3%E3%83%BC%E3%83%89)内にある[conversion_default.py](https://github.com/chitose-ai/SE_Learning/blob/working/research-utility%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99%E3%81%9F%E3%82%81%E3%81%AE%E3%83%87%E3%83%A2%E3%82%B3%E3%83%BC%E3%83%89/conversions/conversion_default/conversion_default.py)(コンバーターの実行ファイル)を確認すると、Convert処理はdata-science-utilityのconversionから「convert_all」関数を呼び出すことで実行されることが分かる。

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
 - convert_all関数は、data-science-utilityの[convert.py](https://github.com/chitose-ai/data-layer-utility/blob/main/src/data_science_utility/conversion/convert.py)に定義されている。

<br>

- 同様に、デモコードの[transformation.py](https://github.com/chitose-ai/SE_Learning/blob/working/research-utility%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99%E3%81%9F%E3%82%81%E3%81%AE%E3%83%87%E3%83%A2%E3%82%B3%E3%83%BC%E3%83%89/transformations/transformation.py)(トランスフォーマーの実行ファイル)を確認すると、「transform_all」関数を呼び出すことにより実行される仕組みになっている。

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
- transform_all関数は、data-science-utilityの[transform.py](https://github.com/chitose-ai/data-layer-utility/blob/main/src/data_science_utility/transformation/transform.py)に定義されている。

<br>

- convert_all関数、およびtransform_all関数の実行をトリガーとして、その後は以下のような流れで各処理が実行される。
<p>

![convert](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/cce1866f-3bfb-4c2a-9915-303cde64973e)<p>
![transform](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/9d4fe328-b362-4ef7-ac14-0c9b90d41b4f)


<br>
<br>

### Research Utilityの開発(プローブチェッカー機能の導入)
- Research Utilityの運用思想として、Converterはデータ書式の規格化、Transformerはデータの加工や補正を行うという役割分担が設けられている。

- プローブチェッカー利用では、「プローブチェックcsvデータの各電極判定値を読み取り、それがNGであった場合はbdデータ上のその電極のデータをNaNにする」というデータ加工に関する機能を実装するため、Transformerを開発していく。
- Transformerの本体機能はdata-science-utilityに存在するため、実際に開発を行うフォルダは各ローカルPython環境の`../site-packages/data_science_utility/transformation/`となる。
- site-packagesまでの具体的なパスは、ターミナルで`pip show data_layer_utility`を実行することで確認できる(data-science-utilityはpipに関するメタデータが存在しないので、`pip show　data_science_utility`では表示することができない)。
- 想定する処理の流れは、以下のとおりである。この流れに沿って、個別の機能を実装する。
```
bdデータのTransform処理(既存の機能)
↓
S3のConfig/TransformationからTransformerの設定yamlファイルを読み込み、プローブチェックを有効化するフラグを確認(True/Falseでトリガー)
↓
S3のCMSv1フォルダから、各バッチにおけるプローブチェックデータを探しに行く
↓
プローブチェックデータを読み取り、電極判定情報を取得する
↓
電極判定がNGだった場合、bdデータ内におけるその電極データをすべてNGにする
↓
返り値としてTransform後のデータフレームを返す
↓
Parquetファイルに書き出す(既存の処理)
```
- 上記の図で言えば、「transform_bdの内部、bd_transformerの下流」に機能を実装する。
![transform2](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/f67b5ec5-2d30-4c27-a790-9f663f0e3258)<p>
- 開発前のコードは[こちらのコミット](https://github.com/chitose-ai/data-layer-utility/tree/c0738f2b349ce5ca673e4bd3390939bf60f8bea6)に存在するので、差分の比較、もしくは開発の実作業をトレースする場合は上記のコミットをクローンされたい。

<br>
<br>

__S3のConfig/TransformationからTransformerの設定yamlファイルを読み込み、プローブチェックを有効化するフラグを確認__
- S3から設定yamlファイルを読み込む機能は、「[transformation_config.py](https://github.com/chitose-ai/data-layer-utility/blob/c0738f2b349ce5ca673e4bd3390939bf60f8bea6/src/data_science_utility/transformation_config/transformation_config.py)」内のget関数に既に実装されているので、それを流用する。
- フラグ管理のため、yaml内に「use_electrode_probe_check」というキーを新たに設定することを想定し、その値によってプローブチェックの実行を判別する仕組みを記述する。
- 具体的には、「[bd.py](https://github.com/chitose-ai/data-layer-utility/blob/c0738f2b349ce5ca673e4bd3390939bf60f8bea6/src/data_science_utility/transformation/transformers/bd.py)」のtransform_bd関数に、以下を追加する。
    - 「apply_electrode_validation」という関数はこの時点では存在せず、後々作成する。
```python
# bd.py のtransform_bd

def transform_bd(bucket_name: str, batch_id: str):
    df = standard.load(bucket_name, batch_id, sensor_id=SENSOR_ID)
    (
        culture_start_time,
        culture_end_time,
        zero_point,
        average_time,
        time_interval,
        extract_start_time,
    ) = get_params(bucket_name=bucket_name, batch_id=batch_id)

    transformed_df = bd_transformer(
        df=df,
        culture_start_time=culture_start_time,
        culture_end_time=culture_end_time,
        time_interval=time_interval,
        average_time=average_time,
        extract_start_time=extract_start_time,
        zero_point=zero_point,
    )

# 以下より追加

    # 設定yamlを読み込み、use_electrode_probe_checkの値を確認。空欄の場合はNoneを代入
    config = transformation_config.get(bucket_name=bucket_name, batch_id=batch_id)
    use_probe_check = config.get("use_electrode_probe_check", None)
    # use_probe_checkがTrue以外の値だった場合、何もしない
    if use_probe_check is not True:
        return transformed_df

    transformed_df = apply_electrode_validation(
        bucket_name=bucket_name, batch_id=batch_id, transformed_df=transformed_df
    )

    return transformed_df
```

<br>
<br>

__S3のCMSv1フォルダから、各バッチにおけるプローブチェックデータを探しに行く__
- `data-science-utility`フォルダに新たに`cms`というフォルダを作成し、さらに`electrode_probe_check`というフォルダを作成する。そしてその中に「electrode_probe_check.py」というファイルを作成する。この中に、プローブチェックに関連する機能をまとめていく。<p>
- まず、S3のCMSv1フォルダにおいてプローブチェックデータを検索するための関数「find_matching_object」を作成する。<p>
    - S3の特定のフォルダからファイルを探す機能は、data-layer-utilityの「[s3.py](https://github.com/chitose-ai/data-layer-utility/blob/c0738f2b349ce5ca673e4bd3390939bf60f8bea6/src/data_layer_utility/s3.py)」内のlist_objects関数に既に実装されているので、それを流用する。s3.pyには、S3からファイルを取得する際に使用する関数がいくつか定義されている。
    - プローブチェックデータは、「electrode_probe_check」という接頭辞が必ずあるため、list_objects関数によって見つけたファイルの中からその文字列を持つファイルを探す。また、list_objects関数は見つけたファイルの末尾に`/`をつけるようになっているが、このままだと正しくプローブデータを検索できないので、それを削除する。
    - プローブチェックデータは基本的に1バッチに付き1つを想定している。手違いで2つ存在する場合はエラーを、存在しない場合は返り値としてNoneを返す。
    - 上記をコードに書き記すと、以下のようになる。
    ```python
    def find_matching_object(bucket_name: str, prefix: str):
    # list_objects関数でファイルを探す
    found_files = data_layer_utility.s3.list_objects(bucket_name, prefix)
    # 見つけたファイルの中からelectrode_probe_checkの接頭辞がついたファイルを探す
    pickup_probe_check_file = [
        f for f in found_files if f.split("/")[-1].startswith("electrode_probe_check")
    ]

    if len(pickup_probe_check_file) == 1:
        return pickup_probe_check_file[0]
    elif len(pickup_probe_check_file) > 1:
        # なにかの手違いでプローブチェックデータが2つ以上あった場合はエラーにする
        raise ValueError("複数の電極プローブチェックデータが存在します。1つのみを格納してください。")
    else:
        # ファイルが見つからなければNoneを返す
        return None
    ```
<br>

- 次に、バッチIDを引数として受け取り、そのバッチIDの名を有するフォルダに対してfind_matching_objectを実行する関数「get_electrode_probe_check_file_key」を作成する。<p>
    - プローブチェックデータは、`S3://CMSv1/{各バッチIDフォルダ}`に存在することを想定しているので、接頭辞をそのように指定する。
    - そのフォルダに対し、find_matching_object関数を実行し、返り値としてプローブチェックデータまでのパス(存在しなかったらNone)を取得する。
    - 上記をコードに書き記すと、以下のようになる。
    ```python
    def get_electrode_probe_check_file_key(bucket_name: str, batch_id: str):
    # Trueの場合、各バッチごとのCMSv1フォルダにプローブチェックデータを探しに行く
    search_prefix = f"CMSv1/{batch_id}/"
    file_key = find_matching_object(bucket_name=bucket_name, prefix=search_prefix)
    return file_key
    ```

<br>
<br>

__プローブチェックデータを読み取り、電極判定情報を取得する__
- [プローブチェックデータ](https://github.com/chitose-ai/SE_Learning/blob/working/research-utility%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99%E3%81%9F%E3%82%81%E3%81%AE%E3%83%87%E3%83%A2%E3%82%B3%E3%83%BC%E3%83%89/%E3%83%87%E3%83%A2%E3%83%87%E3%83%BC%E3%82%BF/electrode_probe_check_demo.csv)は、metaデータやvalidation結果などをセクションごとに分割して記述している。まずは、各セクションの名前と行範囲を取得する関数「read_section_line_indexes」を作成する。
    ```python
    def read_section_line_indexes(data: BytesIO):
        # プローブチェックデータを記したセクションCSVから、各セクションの名前と行範囲を取得する関数
        SECTION_CHAR = ("[", "]")
        sections = {}
        section_name = ""
        i = 0
        data.seek(0)
        for line in data.read().decode("utf-8").splitlines():
            line = line.strip()
            if line and line.startswith(SECTION_CHAR[0]) and line.endswith(SECTION_CHAR[1]):
                if section_name == "":
                    section_name = line[1:-1]
                    sections[section_name] = (i + 1,)
                else:
                    sections[section_name] = sections[section_name] + (i - 1,)
                    section_name = line[1:-1]
                    sections[section_name] = (i + 1,)
            i += 1
        if section_name:
            sections[section_name] = sections[section_name] + (i,)
        return sections
    ```
<br>

- 次に、電極判定結果が記されている「total_validation」セクションからデータを抜き出し、データフレーム化する関数「read_electrode_probe_check_total_validation」を作成する。
    - 引数keyには、get_electrode_probe_check_file_key関数で取得したプローブチェックデータまでのパスが渡される。
    - boto3.clientによりS3からプローブチェックデータを取得し、その中身をBytesIO形式で変数dataに格納する。
    - プローブチェックデータに対してread_section_line_indexes関数を実行し、total_validationセクションを探す。見つかった場合、その中身をデータフレームとして定義し、返り値として返す。
    - 上記をコードに書き記すと、以下のようになる。
    ```python
    def read_electrode_probe_check_total_validation(
        bucket_name: str, key: str, index_col=None
    ):
        print(f"Read electrode probe check data: {key}")
        obj = boto3.client("s3").get_object(Bucket=bucket_name, Key=key)
        data = BytesIO(obj["Body"].read())
        # セクションCSVから各セクションの名前と行数を取得
        sections = read_section_line_indexes(data)
        data.seek(0)
        start_line, end_line = sections.get("total_validation", (None, None))
        # total_validationセクションが存在する場合、該当セクションを読み込む
        if start_line is not None and end_line is not None:
            df = pd.read_csv(
                data,
                skiprows=start_line,
                nrows=end_line - start_line,
                index_col=index_col,
            )
            return df
        else:
            print("Section 'total_validation' not found.")
            return None
    ```

- プローブチェックに関する機能は上記で全てとなる。最終的にelectrode_probe_check.pyは以下のようになる。

    <details><summary>electrode_probe_check.py</summary><div>

    ```python
    import boto3
    from io import BytesIO
    import pandas as pd
    import data_layer_utility.s3


    def find_matching_object(bucket_name: str, prefix: str):
        # list_objects関数でファイルを探す
        found_files = data_layer_utility.s3.list_objects(bucket_name, prefix)
        # 見つけたファイルの中からelectrode_probe_checkの接頭辞がついたファイルを探す
        pickup_probe_check_file = [
            f for f in found_files if f.split("/")[-1].startswith("electrode_probe_check")
        ]

        if len(pickup_probe_check_file) == 1:
            return pickup_probe_check_file[0]
        elif len(pickup_probe_check_file) > 1:
            # なにかの手違いでプローブチェックデータが2つ以上あった場合はエラーにする
            raise ValueError("複数の電極プローブチェックデータが存在します。1つのみを格納してください。")
        else:
            # ファイルが見つからなければNoneを返す
            return None


    def get_electrode_probe_check_file_key(bucket_name: str, batch_id: str):
        # Trueの場合、各バッチごとのCMSv1フォルダにプローブチェックデータを探しに行く
        search_prefix = f"CMSv1/{batch_id}/"
        file_key = find_matching_object(bucket_name=bucket_name, prefix=search_prefix)
        return file_key


    def read_section_line_indexes(data: BytesIO):
        # プローブチェックデータを記したセクションCSVから、各セクションの名前と行範囲を取得する関数
        SECTION_CHAR = ("[", "]")
        sections = {}
        section_name = ""
        i = 0
        data.seek(0)
        for line in data.read().decode("utf-8").splitlines():
            line = line.strip()
            if line and line.startswith(SECTION_CHAR[0]) and line.endswith(SECTION_CHAR[1]):
                if section_name == "":
                    section_name = line[1:-1]
                    sections[section_name] = (i + 1,)
                else:
                    sections[section_name] = sections[section_name] + (i - 1,)
                    section_name = line[1:-1]
                    sections[section_name] = (i + 1,)
            i += 1
        if section_name:
            sections[section_name] = sections[section_name] + (i,)
        return sections


    def read_electrode_probe_check_total_validation(
        bucket_name: str, key: str, index_col=None
    ):
        print(f"Read electrode probe check data: {key}")
        obj = boto3.client("s3").get_object(Bucket=bucket_name, Key=key)
        data = BytesIO(obj["Body"].read())
        # セクションCSVから各セクションの名前と行数を取得
        sections = read_section_line_indexes(data)
        data.seek(0)
        start_line, end_line = sections.get("total_validation", (None, None))
        # total_validationセクションが存在する場合、該当セクションを読み込む
        if start_line is not None and end_line is not None:
            df = pd.read_csv(
                data,
                skiprows=start_line,
                nrows=end_line - start_line,
                index_col=index_col,
            )
            return df
        else:
            print("Section 'total_validation' not found.")
            return None

    ```
    </div></details>

<br>
<br>

__電極判定がNGだった場合、bdデータ内におけるその電極データをすべてNGにする__
- プローブチェックの判定に基づくデータ処理を行う関数「apply_electrode_validation」を、bd.pyに記述する。
    - electrode_probe_check.pyからget_electrode_probe_check_file_key関数を呼び出す文を記述する。その後ろに、プローブチェックデータが存在しなかった場合は何もしない分岐を記述する。
    - 同様に、read_electrode_probe_check_total_validation関数を呼び出す文を記述する。
    - プローブチェックデータのカラム名を整え、bdデータのカラムと比較する。プローブチェックデータ上でNGの電極がある場合は、対応するbdデータの電極データをNaNで置換する。
    - 処理後、返り値をデータフレームとして返す。
    - 上記をコードに書き記すと、以下のようになる。
    ```python
    def apply_electrode_validation(
        bucket_name: str, batch_id: str, transformed_df: pd.DataFrame
    ):

        # use_probe_checkがTrueの時、電極プローブチェックデータまでのパスを取りに行く
        file_key = electrode_probe_check.get_electrode_probe_check_file_key(
            bucket_name=bucket_name, batch_id=batch_id
        )
        # 電極プローブチェックデータが存在しなかった場合、何もしない
        if file_key is None:
            print(f"{batch_id}の電極プローブチェックデータが存在しません")
            return transformed_df

        # プローブチェックデータにおいて、NG判定の電極データをNaNにする
        df_probe = electrode_probe_check.read_electrode_probe_check_total_validation(
            bucket_name=bucket_name, key=file_key, index_col=0
        )
        df_probe.columns = df_probe.columns.str.lower().str.replace("gnd", "ref")
        df_probe.columns = df_probe.columns.str.replace("ref_ref", "ref_gnd")
        for column in transformed_df.columns:
            # 検証するカラムがdf_probeに存在しない場合は、次のカラムに進む
            if column not in df_probe:
                continue

            validation_value = df_probe.loc["TOTAL_JUDGE", column]
            # validation_valueが文字列ではない、または"ng"でない場合は、次のカラムに進む
            if not (isinstance(validation_value, str) and validation_value.lower() == "ng"):
                continue

            # カラムがdf_probeに存在し、かつ判定がNGだった場合は、そのカラムのデータをNaNにする
            transformed_df[column] = np.nan

        return transformed_df    
    ```

- 以上で、全ての実装が完了した。最終的にbd.pyは、以下のようになる。

    <details><summary>bd.py(開発後)</summary><div><br>

    ```python
    import pandas as pd
    import numpy as np
    from data_transformer.bd import transform_bd as common_transform_bd
    from ...sensor_data import standard
    from ...culture_info.culture_info_table import culture_info_table
    from ... import transformation_config
    from ... import types
    from ...cms import electrode_probe_check

    SENSOR_ID: types.SensorId = "BD"


    def transform_bd(bucket_name: str, batch_id: str):
        df = standard.load(bucket_name, batch_id, sensor_id=SENSOR_ID)
        (
            culture_start_time,
            culture_end_time,
            zero_point,
            average_time,
            time_interval,
            extract_start_time,
        ) = get_params(bucket_name=bucket_name, batch_id=batch_id)

        transformed_df = bd_transformer(
            df=df,
            culture_start_time=culture_start_time,
            culture_end_time=culture_end_time,
            time_interval=time_interval,
            average_time=average_time,
            extract_start_time=extract_start_time,
            zero_point=zero_point,
        )

        # 設定yamlを読み込み、use_electrode_probe_checkの値を確認。空欄の場合はNoneを代入
        config = transformation_config.get(bucket_name=bucket_name, batch_id=batch_id)
        use_probe_check = config.get("use_electrode_probe_check", None)
        # use_probe_checkがTrue以外の値だった場合、何もしない
        if use_probe_check is not True:
            return transformed_df

        transformed_df = apply_electrode_validation(
            bucket_name=bucket_name, batch_id=batch_id, transformed_df=transformed_df
        )

        return transformed_df


    def get_params(bucket_name: str, batch_id: str):
        culture_start_time, culture_end_time = culture_info_table.get_params(
            bucket_name=bucket_name,
            batch_id=batch_id,
            fields=("Culture_start_time", "End_time"),
        )
        (
            zero_point,
            average_time,
            time_interval,
            extract_start_time,
        ) = transformation_config.get_params(
            bucket_name=bucket_name,
            batch_id=batch_id,
            sensor_id=SENSOR_ID,
            fields=("zero_point", "average_time", "time_interval", "extract_start_time"),
        )
        return (
            culture_start_time,
            culture_end_time,
            zero_point,
            average_time,
            time_interval,
            extract_start_time,
        )


    def bd_transformer(
        df: pd.DataFrame,
        culture_start_time,
        culture_end_time,
        time_interval: str = "1min",
        average_time=None,
        extract_start_time=-120,
        zero_point=-10,
    ):
        _, _, transformed_df = common_transform_bd(
            df=df,
            culture_start_time=culture_start_time,
            culture_end_time=culture_end_time,
            time_interval=time_interval,
            average_time=average_time,
            zero_point=zero_point,
            extract_start_time=extract_start_time,
        )
        return transformed_df


    def apply_electrode_validation(
        bucket_name: str, batch_id: str, transformed_df: pd.DataFrame
    ):

        # use_probe_checkがTrueの時、電極プローブチェックデータまでのパスを取りに行く
        file_key = electrode_probe_check.get_electrode_probe_check_file_key(
            bucket_name=bucket_name, batch_id=batch_id
        )
        # 電極プローブチェックデータが存在しなかった場合、何もしない
        if file_key is None:
            print(f"{batch_id}の電極プローブチェックデータが存在しません")
            return transformed_df

        # プローブチェックデータにおいて、NG判定の電極データをNaNにする
        df_probe = electrode_probe_check.read_electrode_probe_check_total_validation(
            bucket_name=bucket_name, key=file_key, index_col=0
        )
        df_probe.columns = df_probe.columns.str.lower().str.replace("gnd", "ref")
        df_probe.columns = df_probe.columns.str.replace("ref_ref", "ref_gnd")
        for column in transformed_df.columns:
            # 検証するカラムがdf_probeに存在しない場合は、次のカラムに進む
            if column not in df_probe:
                continue

            validation_value = df_probe.loc["TOTAL_JUDGE", column]
            # validation_valueが文字列ではない、または"ng"でない場合は、次のカラムに進む
            if not (isinstance(validation_value, str) and validation_value.lower() == "ng"):
                continue

            # カラムがdf_probeに存在し、かつ判定がNGだった場合は、そのカラムのデータをNaNにする
            transformed_df[column] = np.nan

        return transformed_df
    ```
    </div></details>

<br>
<br>

### 実装上のポイント

- 循環インポートをしてはいけない

    - 複数モジュール同士が互いの関数をインポートすることで、処理がモジュール間で行き来してしまうのを避ける。
    - 初期の開発では、s3.pyとtransformation_config.pyの間で循環インポートが発生し、戻り値がこの2つの間で行き来していた。
    - 極端な例は以下の通り。この例ではmodule1 が module2 の func_square を使い、module2 が module1 の func_sum を使っているため、循環インポートが発生している。
    - 個人的には、既存のモジュールを再利用しつつ、新しい機能やモジュールを開発する時に起こりがち。
```python
# module1.py
from module2 import func_square  # module2からfunc_squareをインポート

def func_sum(x):
    return x + x

def func_minus(x):
    num1 = func_square(x) - 1  # module2のfunc_squareを使用
    return num1
```
```python
# module2.py
from module1 import func_sum  # module1からfunc_sumをインポート

def func_square(x):
    return x * x

def func_add(x):
    num2 = func_sum(x) + 1  # module1のfunc_sumを使用
    return num2
```
```python
# メインの処理
import module1
import module2

def calc(x):
    first = module2.func_add(x)  # module2のfunc_addを呼び出す
    second = module1.func_minus(first)  # module1のfunc_minusを呼び出す
    return second

output = calc(1)  # outputの結果を計算
```

<br>

- モジュールの動きを過剰にconfigに依存させてはいけない

    - あるモジュール内の処理について、不要な範囲までconfigに依存すると、保守性や再利用性が低下するので避ける。
    - 元々は、use_probe_checkキーをget_electrode_probe_check_file_key関数内で取得していたために発生した課題。このため、electrode_probe_check.pyの動きがtransformation_config.pyに依存するようになっていた。このキーはメインの処理であるtransform_bd関数にて取得するようにした。

<br>

- モジュールに割り当てられた役割以外の処理を実装しない

    - いわゆる「[単一責任の原則](https://ja.wikipedia.org/wiki/%E5%8D%98%E4%B8%80%E8%B2%AC%E4%BB%BB%E3%81%AE%E5%8E%9F%E5%89%87)」。各モジュールが持つ役割が明確であるほど、理解や再利用しやすくなる。
    - 元々は、find_matching_object関数やget_electrode_probe_check_file_key関数をs3.pyに実装しようとした為に発生した課題。s3.pyはあくまでS3バケットとのファイルのやり取りを補助する汎用的な機能を実装するモジュールなので、プローブチェックに関する個別の機能は、electrode_probe_check.pyに独立して実装した。

<br>

- その他、基本的なコーディングのコツ

    - 文字列の過剰な区切りを行わない。例："Probe_Check_Data"のようなパスカルケース+スネークケース
    - 関数名の始まりは動詞にした方が機能が分かりやすくなる。例：「get」や「find」など
    - 条件分岐の早期リターンを心掛ける。
    ```python
    # 早期リターンを行わない例

    def check_age_and_authorize(age):
    if age >= 18 and age <= 100:
        print("Access granted.")
        return True
    else:
        if age < 18:
            print("Access denied. You are too young.")
        else:
            print("Access denied. Age input seems incorrect.")
        return False
    ```
    ```python
    # 早期リターンを行う例

    def check_age_and_authorize(age):
    if age < 18:
        print("Access denied. You are too young.")
        return False
    
    if age > 100:
        print("Access denied. Age input seems incorrect.")
        return False
    
    print("Access granted.")
    return True
    ```
