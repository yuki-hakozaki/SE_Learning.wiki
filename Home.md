# はじめに
本wikiは、Chitose Multi Sensor(CMS)ソフトウェア開発のための基礎的な知識を習得することを目的としています。

<p>

CMSのセットアップ方法を知りたい方は、[Windowsユーザー向けLinux環境構築方法](https://github.com/yuki-hakozaki/SE_Learning/wiki/Windows%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%90%91%E3%81%91Linux%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E6%96%B9%E6%B3%95)および[ステップ9：CMSを手動セットアップする](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%979%EF%BC%9ACMS%E3%82%92%E6%89%8B%E5%8B%95%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%81%99%E3%82%8B)をご参照ください。

<br>
<br>

## この学習で身に着ける知識・技術


- [Flask](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/)
    - Pythonベースの軽量なWebアプリケーションフレームワーク。URLへのルーティングやリクエスト処理など、Web APIを提供するための基本的な機能がサポートされている。Flask自体はシンプルな機能しか有していないが、用途に応じた拡張機能を追加することができる。
    
<p>

- [SQL](https://aws.amazon.com/jp/what-is/sql/)
    - リレーショナルデータベースを操作・管理するためのデータベース言語。データベースからの情報の検索、データの挿入、更新、削除、データベース構造の作成や変更といった操作を行う。

<p>

- [Node.js](https://nodejs.org/en)
    - フロントエンドで広く使われているJavascriptを、バックエンド側でも動作させるためのプラットフォーム。npm（Node Package Manager）を通じて豊富なライブラリやツールが提供されており、代表的なものとしてExpress(Webアプリフレームワーク)やAxios(HTTPクライアント)などがある。

<p>

- [Typescript](https://www.typescriptlang.org/ja/)
    - 型定義可能なJavascriptの拡張言語。基本構文はJavascriptと同じだが、引数や変数、戻り値などに明示的に型指定を行うことができる。実行の際は、Typescript → Javascriptへの変換が間に挟まり、型の不一致を検出した場合はこの変換時にエラーを返す仕組みとなっている。型指定を行わない場合はJavascriptとしてそのまま実行されるので、Javascriptで作成されたコードとの互換性も高い。

<p>

- [React](https://ja.react.dev/)
    - WebアプリのUI開発に特化したJavascriptライブラリ。UIを機能ごとに分割して開発し、それをネスト(入れ子)して利用するというコンポーネントベースの設計思想を有している。JavaScript XML(JSX)という拡張構文により、HTMLに似た構文をJavaScriptコード内に直接記述することができる。<p>
    - [ChakraUI](https://chakra-ui.com/getting-started)
        - ReactベースのUIコンポーネントライブラリ。UIを表示するためのエレメントがあらかじめコンポーネント化されており、UIの要素やスタイルをシンプルに記述することができる。視覚効果の高いUIや、インタラクティブなUIなども簡単に実装することができる。

<p>

- [Ansible](https://www.ansible.com/)
    - PythonベースのITプロセス自動化ツール。サーバーマシンを対象としたソフトウェアインストールやアプリのデプロイなどを、SSHを通じて遠隔・自動で実行する。冪等性を担保しており、システムの状態が目的の設定に達していれば変更を加えず、必要な変更のみを行う。プロセス実行のための設定ファイルはyamlで記述する。

<p>

- [AWS Cloudformation](https://aws.amazon.com/jp/cloudformation/)
    - AWSの各種リソースを、yamlまたはjsonファイルの記述と実行によって自動で設定・起動できるAWSサービス。一度テンプレートを作成すれば、同じ設定で繰り返しインフラを作ることができ、環境の再現性や一貫性を保つことができる。

<p>

- [AWS Cloud Development Kit (CDK)](https://aws.amazon.com/jp/cdk/)
    - Cloudformatuonの機能を、yamlやjsonではなくプログラム言語(TypescriptやPythonなど)を使用して記述し、実行するツール。

<p>

- [AWS IoT Core / AWS Greengrass](https://aws.amazon.com/jp/greengrass/)
    - IoT機器とAWSを接続するための環境を提供するAWSサービス。Greengrassは IoT Coreの機能の1つであり、IoT Core の管理下にあるデバイスに対し、AWS上からアプリケーションの構築とデプロイを行う機能を提供する。

<br>
<br>

## 事前準備
- [Windowsユーザー向けLinux環境構築方法](https://github.com/yuki-hakozaki/SE_Learning/wiki/Windows%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%90%91%E3%81%91Linux%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E6%96%B9%E6%B3%95)

- [GitとGitHubについて](https://github.com/yuki-hakozaki/SE_Learning/wiki/Git%E3%81%A8GitHub%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

<br>


## 課題リスト
[ステップ1：PythonとVscodeのインストール](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%971%EF%BC%9APython%E3%81%A8Vscode%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)

[ステップ2：Webアプリ作成の練習](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%972%EF%BC%9AWeb%E3%82%A2%E3%83%97%E3%83%AA%E4%BD%9C%E6%88%90%E3%81%AE%E7%B7%B4%E7%BF%92)

[ステップ3：作成したアプリをAWSのEC2にデプロイする](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%973%EF%BC%9A%E4%BD%9C%E6%88%90%E3%81%97%E3%81%9F%E3%82%A2%E3%83%97%E3%83%AA%E3%82%92AWS%E3%81%AEEC2%E3%81%AB%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E3%81%99%E3%82%8B)

[ステップ4：SQLを学習する](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%974%EF%BC%9ASQL%E3%82%92%E5%AD%A6%E7%BF%92%E3%81%99%E3%82%8B)

[ステップ5：Node.jsを使用したアプリ作成](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%975%EF%BC%9ANode.js%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E3%82%A2%E3%83%97%E3%83%AA%E4%BD%9C%E6%88%90)

[ステップ6：AnsibleとPM2を用いたデプロイ設定の自動化](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%976%EF%BC%9AAnsible%E3%81%A8PM2%E3%82%92%E7%94%A8%E3%81%84%E3%81%9F%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E8%A8%AD%E5%AE%9A%E3%81%AE%E8%87%AA%E5%8B%95%E5%8C%96)

[ステップ7：AWS CloudFormationおよびAWS CDKについて](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%977%EF%BC%9AAWS-CloudFormation%E3%81%8A%E3%82%88%E3%81%B3AWS-CDK%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

[ステップ8：AWS IoT Greengrassについて](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%978%EF%BC%9AAWS-IoT-Greengrass%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

[ステップ9：CMSを手動セットアップする](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%979%EF%BC%9ACMS%E3%82%92%E6%89%8B%E5%8B%95%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%81%99%E3%82%8B)

[ステップ10：CMSを開発する](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%9710%EF%BC%9ACMS%E3%82%92%E9%96%8B%E7%99%BA%E3%81%99%E3%82%8B)