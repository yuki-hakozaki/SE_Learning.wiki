## 本課題内容
AWS CloudFormationは、AWSの各種機能(EC2やS3など)の起動手順や設定を自動化するサービスであり、Ansibleと同じく「冪等性を保ったセットアップ」を習得する上で重要なツールとなる。

<p>

本課題では、CloudFormationを利用するための基本的な準備や、「テンプレートファイル」の書き方、および実行方法について学ぶ。要件は以下の通りである：

<p>

- CloudformationでEC2、S3、DynamoDBを立ち上げる。
  - S3およびDynamoDBへのアクセス権をEC2に付与し、EC2から両サービスにアクセス出来るようにする。
  - S3、DynamoDBへデータの送受信を行う簡単なスクリプトを作成し、実行する。

<p>

- 上記をAWS CDKで再現する。

<br>
<br>

## 実施環境、ツール
- Windows 10 x64 OS または Ubuntu 22.04.2 OS
- AWS CLI 2.12.3

<br>
<br>

## 到達目標
- CloudformationおよびAWS CDKを用いたAWSリソースの自動セットアップについて理解する。

<br>
<br>

## 実施内容

### AWS CLIのインストール
AWS CLIは、AWSの各種サービスをコマンドラインから操作するためのツールとなる。

- windowsの場合
    - [Windows用のAWS CLIインストーラー](https://awscli.amazonaws.com/AWSCLIV2.msi)をダウンロードし、インストールする。設定は全てデフォルトで問題ない。
    - `aws --version`を実行し、正しくAWS CLIがインストールされたかを確認する。

<br>
<br>

- Ubuntuの場合
    - `unzip`と`curl`をインストールする。
    ```
    sudo apt-get update
    sudo apt-get install unzip curl
    ```
    - AWS CLIバージョン2のZIPインストーラをダウンロードする。cdはダウンロードなどに移動しておくと分かりやすい。
    ```
    cd downloads
    curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
    ```
    - インストーラーの解凍と実行を行う。
    ```
    unzip awscliv2.zip
    sudo ./aws/install
    ```
    - ホームディレクトリ直下の.bashrcファイルの末尾に以下を追加し、インストール場所までのパスを通す。
    ```
    export PATH="$PATH:/usr/local/bin/aws"

   インストールされた場所は`which aws`を実行する事で確認できるが、特に変更していない限り上記デフォルトのパスにインストールされている。
    ```
    - `aws --version`を実行し、正しくAWS CLIがインストールされたかを確認する。

<br>
<br>

### 認証情報の設定
- `aws configure`を実行し、以下の認証情報を入力する。これにより、登録したアカウントに対してawsコマンドを実行することができる。<p>
  - AWS Access Key ID：&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AWSサービスにアクセスするためのアクセスキー。不明な場合は下記のメモ参照。
  - AWS Secret Access Key：&emsp;アクセスキーIDに関連付けられたシークレットアクセスキー。パスワードのようなもの。
  - Default region name：&emsp;&emsp;使用するリージョン。東京であればap-northeast-1を入力する。
  - Default output format：&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AWS CLIからの出力フォーマット。json、yaml、text、tableから選択可。何でもよいが、yamlが見やすい？


<details><summary>メモ</summary><div>
  
- `aws configure --profile "プロファイル名"` というオプションをつけると、名前を付けて別個にプロファイル設定ができる。その際は、`aws "コマンド" --profile "プロファイル名"`という構文により、特定のプロファイルでコマンドを実行できる。プロファイル名を指定しなかった場合は、defaultという名前でプロファイルが作成される。

- 作成したプロファイルは、通常はホームディレクトリ直下の`~/.aws/config`および`~/.aws/credentials`に記録される。プロファイルを編集、削除したい場合は、このファイルを編集する。

- アクセスキー、シークレットアクセスキーが分からない場合は、新たに作成する。ブラウザからAWSにログインし、IAMサービスのユーザーにアクセスする。その後、自らのアカウント名をクリックし、セキュリティ認証情報のタブから「アクセスキーを作成」ボタンをクリックする。なお、シークレットアクセスキーは一度表示したら再表示されないので、csvをダウンロードしたり、適切な場所にメモをして保管する。

</div></details>

<br>
<br>

### テンプレートyamlの作成
- はじめに、EC2インスタンスを新規作成・起動するテンプレートyamlを作成する。
    - KeyNameやGroupSetはそれぞれの環境で作成したものを記入する。

<details><summary>template1_EC2.yml</summary><div>

```yaml
AWSTemplateFormatVersion: '2010-09-09' # テンプレートの書式。左の日付が最新版。
Description: A basic CloudFormation template for launching an EC2 instance # テンプレートの名前。任意に変更可。

Resources:
  MyEC2Instance: # 実行タスク名。任意に変更可。
    Type: 'AWS::EC2::Instance' # 起動サービスにEC2インスタンスを指定。その他のサービスはWebのAWS Resource Groupsから確認できる。
    Properties:
      InstanceType: t2.micro # インスタンスタイプの指定。
      ImageId: ami-0a21e01face015dd9 # 起動するOSの指定。左記のIDはAmazon Linux 2023。OSのIDは、EC2サービスのAMIカタログから確認できる。頻繁に変わるので、つど最新のIDを確認されたい。
      KeyName: learning-key # インスタンスへSSH接続する際に使用するキー。ここでは既存のものを指定。
      NetworkInterfaces:
        - AssociatePublicIpAddress: 'true' # パブリックIPv4アドレスを自動で付与するかどうか。trueでよい。
          DeviceIndex: '0' # ネットワークインターフェースの指定。特に必要が無ければ0でOK？(要調査)
          GroupSet:
            - sg-0463d0421efd0f6f4 # セキュリティグループの指定。今回は既存の物を指定しているが、新しく作成することもできる。

Outputs:
  InstanceId:
    Description: The Instance ID
    Value: !Ref MyEC2Instance

```
</div></details>

<br>

- 上記yamlを適当な場所に保存し、そのディレクトリで以下のコマンドを実行する。
```
aws cloudformation validate-template --template-body file://template1_EC2.yml
```

- 上記コマンドでは、テンプレートの検証を行う。コードの内容に問題が無ければ、以下の出力が返される。
```
Description: A basic CloudFormation template for launching an EC2 instance
Parameters: []
```

<br>
<br>

### テンプレートの実行
- テンプレートの検証が完了したら、AWSマネジメントコンソール上でCloudFormationサービスの「スタック」の画面を開いておく。その後、CLIで以下のコマンドを実行する。`test1-EC2`の部分は登録するスタック名であり、任意に変更可能。
```
aws cloudformation create-stack --stack-name test1-EC2 --template-body file://template1_EC2.yml
```
- 実行に成功すると、`StackId: ...`という出力結果が返され、CloudFormation上でテンプレートが「スタック」として登録される。コンソールを更新すると、スタック名「test1-EC2」が「CREATE_IN_PROGRESS」ステータスで表示される。

- スタック名をクリックし、イベントタブを開くと、yamlに記述したタスクが順番に実行されていくのが確認できる。論理IDの所に「test1-EC2」が表示され、ステータスが「CREATE_COMPLETE」に変化したら、上記テンプレートの実行、すなわちインスタンスの作成は完了する。<p>



- コンソールでEC2のサービスを開き、無名のインスタンスが作成されていることを確認する。

- 上記のように、作成したテンプレートを実行する場合は、`create-stack`コマンドを使用する。

<br>
<br>

### テンプレートの更新
template1_EC2を以下のように変更する。

<details><summary>template1_EC2.yml</summary><div>

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: A basic CloudFormation template for launching an EC2 instance

Resources:
  MyEC2Instance:
    Type: 'AWS::EC2::Instance'
    Properties:
      InstanceType: t2.micro
      ImageId: ami-0a21e01face015dd9
      KeyName: learning-key
      NetworkInterfaces:
        - AssociatePublicIpAddress: 'true'
          DeviceIndex: '0'
          GroupSet:
            - sg-0463d0421efd0f6f4
      Tags: # 以下3行を追加。インスタンスの名前を付与している。
        - Key: Name
          Value: "cloudformation-test"

Outputs:
  InstanceId:
    Description: The Instance ID
    Value: !Ref MyEC2Instance

```
</div></details>

<br>

- 上記テンプレートを保存したのち、以下のコマンドを実行する。
```
aws cloudformation update-stack --stack-name test1-EC2 --template-body file://template1_EC2.yml
```
- 実行後にコンソールを更新すると、「test1-EC2」のステータスが「UPDATE_IN_PROGRESS」に変化する。イベントのタブを開き、しばらく待ってから更新をかけると、ステータスが「UPDATE_COMPLETE」に変化する。その後、EC2インスタンスの画面を開くと、指定した名前「cloudformation-test」がインスタンスに付与されている。

- 上記のように、既存のテンプレートに変更を加えた場合は、`update-stack`コマンドを使用することで変更点をスタックに反映することができる。

<br>
<br>

### S3バケット、DynamoDBテーブルの作成
以下にS3バケットおよびDynamoDBテーブルの作成を行うテンプレートを記すので、テンプレートの実行手順に従い各々作成する。

<details><summary>template2_S3.yml</summary><div>

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'CloudFormation Template to create an S3 Bucket'

Resources:
  MySampleS3Bucket:
    Type: 'AWS::S3::Bucket'
    Properties:
      BucketName: 'cts-cloudformation-test-bucket'　# バケット名は全小文字、かつ唯一無二で無ければならない。
      AccessControl: 'Private'
      Tags:
        - Key: 'Purpose'
          Value: 'Sample CloudFormation Creation'

Outputs:
  BucketName:
    Description: 'Name of the S3 Bucket'
    Value: !Ref MySampleS3Bucket
```
</div></details>

<p>

- バケット名が使用されているかどうかは、CLIで`aws s3api head-bucket --bucket "バケット名"`を実行することで判別できる。 403エラーが返された場合は既に使用されており、404エラーが返された場合は未使用である。

<br>

<details><summary>template3_DynamoDB.yml</summary><div>

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: CloudFormation Template to create a DynamoDB table.

Resources:
  MyDynamoDBTable:
    Type: 'AWS::DynamoDB::Table'
    Properties:
      TableName: 'CTS-SampleTable' # 任意のテーブル名を指定。
      AttributeDefinitions:
        - AttributeName: 'UserId' # アトリビュート名を指定。このブロック分だけアトリビュートを増やすことができる。
          AttributeType: 'S'      # アトリビュートの型を指定。S(Stirng), N(Number), B(Binary)を指定可能。
      KeySchema:
        - AttributeName: 'UserId' # Keyschemaではアトリビュートをパーティションキーおよびソートキー指定することができる。
          KeyType: 'HASH'         # 3つ以上ブロックを設定するとエラーになる。
      ProvisionedThroughput:
        ReadCapacityUnits: '5'
        WriteCapacityUnits: '5'
      Tags:
        - Key: 'Purpose'
          Value: 'Sample CloudFormation DynamoDB Table Creation'

Outputs:
  TableName:
    Description: 'DynamoDB Table Name'
    Value: !Ref MyDynamoDBTable
```
</div></details>

<br>
<br>

### インスタンスへのアクセス権の付与
template1をベースに、以下のテンプレートを新たに作成する。EC2インスタンス作成の前に、S3およびDynamoDBへのアクセス権を付与するIAMロールとポリシーを作成し、それをEC2インスタンスに関連付けている。

<details><summary>template4_EC2_with_AccessRight.yml</summary><div>

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: A basic CloudFormation template for launching an EC2 instance with S3 and DynamoDB full access.

Resources:
  EC2Role:
    Type: 'AWS::IAM::Role'
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
        - Effect: Allow
          Principal:
            Service: ec2.amazonaws.com
          Action:
          - sts:AssumeRole
      Path: "/"

  EC2Policy:
    Type: 'AWS::IAM::Policy'
    Properties:
      PolicyName: FullAccessforS3andDynamoDB
      PolicyDocument:
        Version: '2012-10-17'
        Statement:
        - Effect: Allow
          Action:
          - s3:*
          - dynamodb:*
          Resource: "*"
      Roles:
      - !Ref EC2Role

  EC2InstanceProfile:
    Type: 'AWS::IAM::InstanceProfile'
    Properties:
      Path: "/"
      Roles:
      - !Ref EC2Role

  MyEC2Instance:
    Type: 'AWS::EC2::Instance'
    Properties:
      InstanceType: t2.micro
      ImageId: ami-0a21e01face015dd9
      KeyName: learning-key
      NetworkInterfaces:
        - AssociatePublicIpAddress: 'true'
          DeviceIndex: '0'
          GroupSet:
            - sg-0463d0421efd0f6f4
      Tags:
        - Key: Name
          Value: "cloudformation-test"
      IamInstanceProfile: !Ref EC2InstanceProfile

Outputs:
  InstanceId:
    Description: The Instance ID
    Value: !Ref MyEC2Instance

```
</div></details>

<br>

- テンプレートを作成したら、以下のコマンドを実行する。重要なことは、「既存のスタックを別のテンプレートで更新できる」という点である。
```
aws cloudformation update-stack --stack-name test1-EC2 --template-body file://template4_EC2_with_AccessRight.yml --capabilities CAPABILITY_IAM
```
- IAMロールの作成には認証が必要なため、末尾に`--capabilities CAPABILITY_IAM`オプションを追加している。
- ただし、テンプレートに互換性がない場合は更新できない。例えば、EC2インスタンスを作成するテンプレートを登録したスタックに対し、S3を作成するテンプレートで更新しようとした場合は、両者に互換性がないためエラーになる。<br>

- 最後に、インスタンスにSSH接続し、以下のコマンドを実行する。S3およびDynamoDBへのアクセス権がインスタンスに付与されていれば、バケット名およびテーブル名が返される。
```
aws s3 ls
aws dynamodb list-tables
``` 
- なお、今回はEC2インスタンス、S3バケット、DynamoDBテーブルの作成を全て別のテンプレートで実行したが、実際のユースケースでは必要となるサービスは全て1つのテンプレートに記述して実行する。参考までに、上記全ての内容を1つにまとめたテンプレートファイル「template5_All_in.yml」をリポジトリに格納しておく。


<br>
<br>

### データの取得
S3およびDynamoDBからデータを取得する。
- 作成したS3のバケットに適当なファイルをアップロードする。以下の例では、sample.txtを事前にS3へアップロードしている。
- 以下のスクリプトをPythonで記述する。
```python
import boto3

# AWSの設定情報
AWS_REGION = 'ap-northeast-1'

# S3の設定情報
S3_BUCKET_NAME = 'cts-cloudformation-test-bucket' # バケット名
S3_OBJECT_KEY = 'sample.txt'  # S3のファイルパス
LOCAL_PATH = '/home/ec2-user/sample.txt'  # EC2内の保存先のファイルパス

def download_from_s3():
    s3_client = boto3.client('s3', region_name=AWS_REGION)
    s3_client.download_file(S3_BUCKET_NAME, S3_OBJECT_KEY, LOCAL_PATH)
    print(f"Downloaded {S3_OBJECT_KEY} from S3 to {LOCAL_PATH}")

if __name__ == "__main__":
    download_from_s3()
```

<br>

- 同様に、作成したDynamoDBのテーブルに適当なデータを入力する。データ入力は「項目の作成」から行える。
- 以下のスクリプトをPythonで記述する。

```Python
import boto3

# AWSの設定情報
AWS_REGION = 'ap-northeast-1'

# DynamoDBの設定情報
DYNAMO_TABLE_NAME = 'CTS-SampleTable'

def get_dynamodb_data():
    dynamo_client = boto3.client('dynamodb', region_name=AWS_REGION)
    response = dynamo_client.scan(TableName=DYNAMO_TABLE_NAME)

    # 結果を表示
    for item in response['Items']:
        print(item)

if __name__ == "__main__":
    get_dynamodb_data()
```

<br>

- SCPコマンドを使い、上記2つのスクリプトをインスタンスの適当なディレクトリへ転送する。
- EC2上でpipおよびboto3をインストールする。boto3はAWSのリソースやサービスにプログラムからアクセスするためのPythonライブラリである。
```
sudo yum install python-pip
pip install boto3
```
- EC2インスタンス上でスクリプトを実行する。S3の場合、ホームディレクトリにsample.txtがコピーされていれば成功。DynamoDBの場合、ディクショナリ形式でデータが返ってくれば成功。

<br>
<br>

---

### AWS CDKを用いた場合

- AWS CDKは、クラウドフォーメーションの機能をyamlではなくプログラム言語(TypescriptやPythonなど)を使用して記述するツールである。通常のクラウドフォーメーションと異なり、CDKは「スタックの内容を記すコード」の他に「デプロイ先のアカウントとリージョンを指定するコード」を明示的に作成する必要がある。

- 今回はTypescriptを使用して記述するので、AWS CDKをNodeモジュールの一つとしてインストールする。

<br>
<br>

### AWS CDKの使用準備
- CUIで`yarn global add aws-cdk`を実行し、AWS CDKをグローバルインストールする。yarnでグローバルモジュールを使用する際は、yarnが管理するライブラリまでの絶対パスがコマンド実行環境変数としてシステムに登録されている必要がある。詳細は[ステップ5の「モジュールのインストールについて」](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%975%EF%BC%9ANode.js%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E3%82%A2%E3%83%97%E3%83%AA%E4%BD%9C%E6%88%90#3-%E3%83%90%E3%83%83%E3%82%AF%E3%82%A8%E3%83%B3%E3%83%89%E7%92%B0%E5%A2%83%E3%81%AE%E6%A7%8B%E7%AF%89)へ。

- 適当なディレクトリを作成し、`cdk init app --language=typescript`を実行する。これにより、CDKを利用する上で必要なモジュールや設定が一通りセットアップされる。今回はTypescriptを使用して記述する。

- 主に編集するファイルは、libディレクトリに入っている「cdk-stack.ts」、およびbinディレクトリに入っている「cdk.ts」である。前者にスタックの内容を、後者にデプロイ先の情報を記す。
  - まずは`yarn add`で`@aws-cdk/aws-ec2`、`@aws-cdk/aws-s3`、`@aws-cdk/aws-dynamodb`、`@aws-cdk/aws-iam`をインストールする。
  - cdk-stack.ts、cdk.tsにそれぞれ以下を記述する。

<details><summary>cdk-stack.ts</summary><div>

```typescript
import * as cdk from '@aws-cdk/core';
import * as ec2 from '@aws-cdk/aws-ec2';
import * as s3 from '@aws-cdk/aws-s3';
import * as dynamodb from '@aws-cdk/aws-dynamodb';
import * as iam from '@aws-cdk/aws-iam';

export class CdkStack extends cdk.Stack {
  constructor(scope: cdk.Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    const vpc = ec2.Vpc.fromLookup(this, 'DefaultVPC', {
        isDefault: true 
    });

    // IAM Roleの作成
    const ec2Role = new iam.Role(this, 'MyEC2Role', {
      assumedBy: new iam.ServicePrincipal('ec2.amazonaws.com'),
      roleName: 'CDK-Role'  // ここでロールの名前を指定
    });
    
    // S3バケットの作成
    const bucket = new s3.Bucket(this, 'CDK-bucket', {
      removalPolicy: cdk.RemovalPolicy.DESTROY,  // デプロイ解除時にバケットを削除する設定
    });

    // DynamoDBのテーブルを作成
    const table = new dynamodb.Table(this, 'CDK-table', {
      partitionKey: { name: 'id', type: dynamodb.AttributeType.STRING },
      removalPolicy: cdk.RemovalPolicy.DESTROY,  // デプロイ解除時にテーブルを削除する設定
    });

    // S3とDynamoDBへのアクセス権限をRoleに付与
    ec2Role.addToPolicy(new iam.PolicyStatement({
      actions: ['s3:*'],  // すべてのS3アクションを許可
      resources: [bucket.bucketArn, bucket.bucketArn + "/*"],
    }));

    ec2Role.addToPolicy(new iam.PolicyStatement({
      actions: ['dynamodb:*'],  // すべてのDynamoDBアクションを許可
      resources: [table.tableArn],
    }));

    // EC2インスタンスの作成
    const amiId = "ami-0a2e10c1b874595a1"; // ここに指定したいAMI IDを設定

    const instance = new ec2.Instance(this, 'MyEC2Instance', {
      instanceType: ec2.InstanceType.of(ec2.InstanceClass.T2, ec2.InstanceSize.MICRO),
      machineImage: new ec2.GenericLinuxImage({
          'ap-northeast-1': amiId, // リージョンとAMI IDをマッピング
      }),
        keyName: 'learning-key',
        securityGroup: ec2.SecurityGroup.fromSecurityGroupId(this, 'ExistingSG', 'sg-0463d0421efd0f6f4'),
        vpc: vpc,
        vpcSubnets: { subnetType: ec2.SubnetType.PUBLIC },
        role: ec2Role
    });
    

    cdk.Tags.of(instance).add('Name', 'CDK-instance');

    // Outputの作成
    new cdk.CfnOutput(this, 'InstanceId', {
      description: 'The Instance ID',
      value: instance.instanceId,
    });

    new cdk.CfnOutput(this, 'BucketName', {
      description: 'The S3 Bucket Name',
      value: bucket.bucketName,
    });

    new cdk.CfnOutput(this, 'TableName', {
      description: 'The DynamoDB Table Name',
      value: table.tableName,
    });
  }
}
```
</div></details>

<br>

<details><summary>cdk.ts</summary><div>

```typescript
// app.ts
import * as cdk from '@aws-cdk/core';
import { CdkStack } from '../lib/cdk-stack';  // スタックの定義をインポート。定義ファイルをcdk-stackから変更した場合は、ここで正しい名前を指定する。

const app = new cdk.App();
new CdkStack(app, 'test4-CDK', { // Cloudformation上で表示するスタックの名前を指定
  env: {
    account: '895149024532', // ここは実際のアカウントIDを入力する。
    region: 'ap-northeast-1' // 東京リージョンであればap-northeast-1。
  },
});
```
</div></details>

<br>
<br>

### CDKを使ったスタックの実行

- `yarn run build`を実行する。これにより、libおよびbinディレクトリのtsファイルがjsファイルへトランスパイルされる。(ただし、CDKはデフォルトではtsファイルをそのまま実行するようになっているので、トランスパイル自体は必須ではない。その設定は、cdk.jsonのappフィールドから確認できる)

- package.jsonファイルのある階層で`cdk synth`を実行し、コードを検証する。内容に問題が無ければ、コードをクラウドフォーメーションのテンプレートyamlに変換した内容がCUI上で返される。

- あるAWSアカウントに対して初めてCDKを実行する場合は、初期設定をする。以下のコマンドを実行することで、スタックに「CDKToolkit」、S3に「cdk-"ランダム文字列"-assets-"アカウントID"-"リージョン"」というバケット、バケットと同じ命名規則でいくつかのIAMロールが作成される。
```
cdk bootstrap (--profile "プロファイル名") aws://"AWSアカウントID"/ap-northeast-1
```
- 初期設定が完了したら、`cdk deploy (--profile "プロファイル名")`を実行してデプロイを開始する。IAMロールへのポリシー関連付けなど、一部の操作においては(y/n)入力が求められるので、yを入力する。クラウドフォーメーションと異なり、スタックの実行はCUIからも確認できる。全てのスタックの実行が完了したら、新たなインスタンス、S3バケット、DBテーブルが作成されていることを確認する。

- 作成したインスタンスのCUIで以下を実行する。今回はスタックに紐づいたS3バケットおよびテーブルにしかアクセスできないので、バケット名やテーブル名を指定しないと弾かれてしまう。

```
aws s3 ls "バケット名"
aws dynamodb scan --table-name "テーブル名"
```

- 「データの取得」セクションを、CDKで作成したインスタンスについてもう一度実行する。コード内のバケット名とテーブル名は新しく作成した名前で指定する。

<br>
<br>

## メモ
- 作成したスタックやEC2インスタンス、S3バケット、データベースは、課題終了後に削除しておくと良い。

<br>

## 次のステップ
[ステップ8：AWS IoT Greengrassについて](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%978%EF%BC%9AAWS-IoT-Greengrass%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)