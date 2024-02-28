## 本課題内容
アプリケーションのデプロイおよび環境設定を行う上では、冪等性、すなわち「同じ環境で同じ操作を何度繰り返しても、同じ結果が得られるという性質」が重要になる。そのためアプリのデプロイは、ミスや俗人化が起こりやすい手動で行われることはまずなく、基本的には自動化ツールを用いて行われる。今回の課題では、ITプロセスの自動化ツールであるAnsible、およびアプリのプロセス管理とデプロイのためのNodeモジュールであるPM2について学び、作成したアプリをデプロイする仕組みについて理解する。

<br>
<br>

## 実施環境、ツール
- Windows 10 x64 OS (Windowsで開発している場合)
- Ubuntu 22.04.2 OS (WSL、実機どちらでも可)
  - Ansibleは実行環境としてWindowsをサポートしていないため、Ubuntuが必須。(Ubuntu)と書いてあるセクションは、Ubuntuで実行されたい。<p>
- Ansible core 2.15.2 
- Python 3.10.6
- Node　v18.6.0
- AWS EC2

<br>
<br>

## 到達目標
- Ansibleの使い方(プレイブックyamlや設定ファイルの作成方法)について理解する。
- PM2を用いたアプリの自動実行について理解する。

<br>
<br>

## 実施内容

### 1. Ansibleのインストール(Ubuntu)
Ansibleは、様々なITプロセスを自動実行し、管理するツールである。簡単に説明すると、Ansibleを用いることで、あるコンピューターにおけるCUIコマンドの実行や、特定のソフトウェアのインストールといった操作を自動で実行、管理することが出来る。また、プロセスの実行はローカルマシン上だけでなく、SSH接続を通して複数のリモートマシン上に同時に実行する事もできる。

インストール方法：

- ターミナルを起動し、以下のコマンドを実行する。
```
sudo apt update
sudo apt install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```
- 上3つのコマンドで、パッケージマネージャーや外部パッケージの利用設定などを行い、最後のコマンドでAnsible本体をインストールしている。
- 実行後、`ansible --version`を実行することで、インストールの有無を確認できる。

<br>

<details><summary>使い方</summary><div>

---
Ansibleを使うには、「プレイブック」と呼ばれるyamlファイルと「inventory.ini」という設定ファイルの作成・記述が必要となる。プレイブックには具体的に実行したいタスクの内容、inventory.iniには様々な環境変数(例えばリモートホストの名前や、それに接続するためのSSHキーの情報など)を記す。以下は、最も簡単な具体例である。

```yml
// sample.yml
---
- hosts: group1
  tasks:
    - name: Ping all hosts
      ping:
```
```ini
// inventory.ini
[group1]
192.168.1.1 ansible_ssh_user=ubuntu ansible_ssh_private_key_file=/path/to/key1.pem
192.168.1.2 ansible_ssh_user=ubuntu ansible_ssh_private_key_file=/path/to/key2.pem

[group2]
192.168.1.3 ansible_ssh_user=ubuntu ansible_ssh_private_key_file=/path/to/key3.pem
192.168.1.4 ansible_ssh_user=ubuntu ansible_ssh_private_key_file=/path/to/key4.pem
```
sample.ymlでは、指定したホストにpingを送るというタスクを記述している。inventory.iniには、リモートホストの情報を記述している。

上記のプレイブックを実行するには、`ansible-playbook -i inventory.ini sample.yml`をコマンドで実行する。すると、sample.ymlと同じ階層にあるinventory.iniの設定を読み込み、タスクが実行される。上記の場合、`hosts: group1`が指定されているので、group1に属するリモートホストのみに対してpingが実行され、group2に対しては行われない。

hostsにlocalhostを指定すると、そのタスクはプレイブックを実行しているマシンそのものに対して行われる。

---


</div></details>

<br>
<br>

### 2. PM2のインストール(Ubuntu)

PM2は、アプリケーションの実行、モニタリング、デプロイなどを行うためのNodeモジュールである。課題5では、アプリを起動する際に`node file.js`をファイルごとに別のターミナル画面で実行していたが、PM2を使用すると、複数のjsファイルをバックグラウンドかつ自動で一挙に実行したり、そのプロセス状況を監視したりすることができる。

インストール方法：

- ターミナルを起動し、`yarn global add pm2`を実行する。
- pm2 --versionを実行し、インストールされたことを確認する。<p>

yarnがグローバルで実行できない場合：

  - `yarn global bin`を実行し、グローバルモジュールがインストールされている場所を確認する。その後、ホームディレクトリにある「.bashrc」ファイルの末尾に`export PATH="$PATH:出てきたパス"`を追記する。.bashrcは通常エクスプローラー上では見えないので、ホームディレクトリでctrl + Hを押下して隠しファイルを表示するか、CUI上で編集すると良い。

```
例
export PATH="$PATH:/home/my-Ubuntu/.yarn/bin"
```

<br>

<details><summary>使い方</summary><div>

---

ここではプロセス起動・管理ツールとしての使い方を説明する。PM2の実行ファイルは「ecosystem.config.js」という名前であり、PM2をグローバルインストールした環境で`pm2 init`を実行すると作成される。`pm2 init simple`というオプションをつけて実行すると、最小構成で作成される。
- 例として、ステップ5で作成した乱数生成アプリのindex.jsがあるディレクトリで`pm2 init simple`を実行し、生成したecosystem.config.jsの内容を以下のように変更する。
```javascript
module.exports = {
  apps : [{
    name   : "app1",
    script : "./index.js" // 元々は"./app.js"
  }]
}
```
- 次に、同じディレクトリで`pm2 start ecosystem.config.js`を実行する。すると、localhost:3000で乱数生成アプリが起動する。
- `node index.js`で起動した時と異なり、PM2で起動したプロセスはバックグラウンドで起動し続けるため、CUIを閉じてもアプリは使用可能状態を維持する。
- `pm2 status`を実行すると、PM2で起動中のプロセス一覧が表示される。プロセスを停止するには、`pm2 stop "name"`を実行する。上記の場合、nameにはapp1が入る。
- 下記の例のように、nameとscriptの項目を増やしていくことで、異なるディレクトリにある複数のアプリを同時に実行することができる。
```javascript
module.exports = {
  apps : [
    {
    name   : "name1",
    script : "./source1/app1.js" 
  　},
    {
    name   : "name2",
    script : "./source2/app2.js" 
  　},
    {
    name   : "name3",
    script : "./source3/app3.js" 
  　},
]
}
// このecosystem.config.jsを実行すると、app1～app3がそれぞれname1～name3の名前で起動する。
// 全てのアプリを同時に停止したい場合は pm2 stop all を実行する。
```
<br>

- `pm2 start index.js`のように、ソースコードを直接指定して実行することもできる。しかし、ecosystem.config.jsではアプリの実行オプションとして「自動再起動設定」や「消費メモリ上限設定」など、様々な項目を設定できるため、直接実行をすることはあまりない。
- その他、PM2はデプロイツールとしての機能も有するが、それについては本ページのセクション7にて説明する。

---

</div></details>

<br>
<br>

### 3. EC2インスタンスの作成
- AWSのマネジメントコンソールにログインし、アプリをデプロイするためのインスタンスを作成する。<p>
  - 名前は任意のものをつける。 
  - インスタンスタイプは「t2.micro」
  - SSHキーは新たに作成するか、ステップ3で作成したものを流用しても良い。作成する場合は、暗号タイプはRSAで拡張子は.pem。
  - セキュリティグループについても、既存のものを流用可能。 重要なことは、トラフィックの許可に全てチェックを入れ、インバウンドルールの編集からカスタムTCPを設定し、アプリで使用するポートのトラフィックを許可すること(詳細は[ステップ3](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%973%EF%BC%9A%E4%BD%9C%E6%88%90%E3%81%97%E3%81%9F%E3%82%A2%E3%83%97%E3%83%AA%E3%82%92AWS%E3%81%AEEC2%E3%81%AB%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E3%81%99%E3%82%8B)へ)。今回はポート3000、3001を使用するので、この2つを許可する。
  - 残りの設定はデフォルト。<p>

<br>
<br>

- 次に、Elastic IPの設定を行う。EC2インスタンスは起動するたびにパブリックIPv4アドレスが変更されてしまうので、それを固定する。<p>
  - マネジメントコンソールの左サイドバーから「Elastic IP」を開き、右上のオレンジ色の「Elastic IP アドレスを割り当てる」をクリック。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/21666301-f77e-429d-9f3d-3284a074a6d1)
  - 次の画面では、全てデフォルトで「割り当て」をクリックする。
  - その次の画面において「アクション」から「Elastic IP アドレスの関連付け」を選択する。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/4152ac0b-9427-4e10-ac66-0882807b0368)
  - リソースタイプは「インスタンス」を選択し、その下のインスタンスを選択するボックスでは新たに生成したインスタンスを選択し、「関連付ける」をクリックする。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/f46f4d5c-4e0b-4bff-b097-dc42fe49ab16)
  - 当該インスタンスの概要を開き、パブリックIPv4がElastic IPのものになっていれば完了。

<br>
<br>


### 4. Githubへのアプリのアップロード
- `React/front/src`にてApp.tsxを開き、コード中のHTTPリクエストURL`localhost`の部分全てを、作成したEC2インスタンスのパブリックIPv4アドレスに変更する。(変更前の物はバックアップを取っておくと良い)
```typescript
例：
fetch('http://localhost:3001/api/v1/list') → fetch('http://54.64.138.161:3001/api/v1/list')　

// 実際のIPv4アドレスは、インスタンス作成時に設定したElastic IPを入力する。
// 一般的な開発環境では、コード内に環境変数や設定ファイルの読み込みを用意してIPアドレスを読み込んだり、
// あるいはDNSを利用してアプリにアクセスするため、サーバーのIPアドレスをあらかじめコードの中に書いておくという事はまず行わない。
```
<br>

- フロントサーバー起動用ファイルとして「frontstart.js」を`React/front`に作成し、以下のコードを記述する。
    - これはフロントエンドをビルドした後に使用するコードである。開発環境では`npm start`もしくは`yarn start`でフロントエンドを起動していたものを、このスクリプトから起動出来るようにする。

```javascript
const express = require('express');
const path = require('path');
const app = express();
app.use(express.static(path.join(__dirname, 'build')));
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'build', 'index.html'));
});
app.listen(3000, function () { return console.log('Front end start-up on port 3000'); });
```
<br>

- `React`ディレクトリにて`pm2 init simple`を実行する。すると、同ディレクトリに「ecosystem.config.js」というファイルが生成されるので、そこに以下の内容を記述する。このファイルは、PM2を用いてアプリを起動する際の実行ファイルであり、今回の設定ではこれを実行することでフロントとサーバー両方が一挙に起動する。<p>
  - 開発環境がWindowsの場合、この時点ではPM2がインストールされていないかも知れない。その場合は別途`yarn global add pm2`を実行しPM2をインストールするか、ecosystem.config.jsを手動で作成し以下の内容を記述しても良い。
```Javascript
module.exports = {
    apps: [
    {
      name: 'front',
      script: './front/frontstart.js',
      instances: 'max',
      autorestart: true,
      watch: false,
      max_memory_restart: '1G'
    },
    {
      name: 'back',
      script: './back/server.js',
      instances: 'max',
      autorestart: true,
      watch: false,
      max_memory_restart: '1G'
    }
]}
```
- デプロイ用のリポジトリを新たに作成し、Reactフォルダをアップロードする。その際、各ディレクトリの「node_modules」とbackディレクトリの「server.js」は、.gitignoreで除外しておく。
```
node_modules/
*server.js
```
- デプロイ用のSSH公開鍵の登録も、忘れずに行う。

<br>
<br>


### 6. Ansibleを用いたEC2インスタンスのセットアップ(Ubuntu)
- Ansibleを用いて、EC2インスタンスのセットアップをリモートで行う。
- 任意の場所に「setup_ec2.yml」と「inventory.ini」ファイルを作成する。前者はセットアップのプレイブック(実行ファイル)であり、後者は実行のための設定ファイルである。
- inventory.iniには以下の内容を記述する。ansible_ssh_private_key_fileの欄に入力するSSHキーは、インスタンス作成時に生成ないし指定したものを使う。
```ini
[aws]
"インスタンスのパブリックIPv4" ansible_user=ec2-user ansible_ssh_private_key_file="EC2接続用SSHキーまでのフルパス"

以下は表記例:
[aws]
54.64.138.161 ansible_user=ec2-user ansible_ssh_private_key_file=/home/.ssh/2nd_key.pem
```
<br>

- setup_ec2.ymlには以下の内容を記述する。(コピペの際はコメント削除推奨)

<details><summary>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;setup_ec2.yml</summary><div>

```yaml
- name: Install Node and global modules for EC2                   # 全体のタスク名。任意のものをつける。
  hosts: aws                                                      # 実行先のホスト。awsと記すことで、inventory.iniの中の設定を読み込み、そこに記されているインスタンスへとSSH接続しタスクを実行する。
  vars:                                                           # 変数を定義。ここではnvmとnodeのバージョンを指定。
    nvm_version: "0.39.0"
    node_version: "18.16.0"
  tasks:                                                          # 実行するタスク一覧。
    - name: Update the system                                     # OSを最新のものにアップデートするタスク。
      ansible.builtin.yum:
        name: '*'
        state: latest
      become: yes

    - name: Create app location                                   # アプリの格納場所をインスタンス上で作成するタスク。
      file:
        path: /home/ec2-user/app
        state: directory
        owner: ec2-user
        group: ec2-user
        mode: '0755'                                              # modeでLinuxのRead/Write権限を示すオクタルを設定することができる。
      become: yes                                                 # become: yes を指定すると、sudo権限でタスクを実行できる。

    - name: Copy SSH key to the remote server                     # 作成したSSHキーをインスタンス上にコピーするタスク。
      copy:
        src: /home/your_id/.ssh/task6_id_ed25519                  # ローカルマシンでSSH秘密鍵(拡張子が無い方)の保存ディレクトリを指定する。
        dest: /home/ec2-user/.ssh/task6_id_ed25519                # インスタンス上での保存先ディレクトリを指定する。
        owner: ec2-user
        group: ec2-user
        mode: '0600'
      become: yes

    - name: Install git                                           # Gitをインストールする。
      yum:
        name: git
        state: present
      become: yes

    - name: Download nvm install script                           # NVMインストール用シェルスクリプトをダウンロードする。
      get_url:
        url: https://raw.githubusercontent.com/nvm-sh/nvm/v{{ nvm_version }}/install.sh
        dest: /tmp/install_nvm.sh
        mode: '0755'
      become: yes

    - name: Install NVM                                           # NVMをインストールする。
      shell: bash /tmp/install_nvm.sh
      become: yes
      become_user: ec2-user                                       # become_userでは、どのユーザーがsudoを実行するかを指定する。

    - name: Source the NVM directory                              # NVMを使ってNodeをインストールする。
      shell: |
        source ~/.nvm/nvm.sh
        nvm install {{ node_version }}
        nvm alias default {{ node_version }}
      args:
        executable: /bin/bash
      become: yes
      become_user: ec2-user

    - name: Install yarn                                          # yarnをインストールする。
      shell: |
        source ~/.nvm/nvm.sh
        npm install -g yarn
      args:
        executable: /bin/bash
      become: yes
      become_user: ec2-user 

    - name: Install PM2                                           # PM2をインストールする。
      shell: |
        source ~/.nvm/nvm.sh
        yarn global add pm2
      args:
        executable: /bin/bash
      become: yes
      become_user: ec2-user 

    - name: Get yarn global bin directory                         # yarnのグローバルモジュールのインストール先を取得する。
      command: yarn global bin
      register: yarn_bin_output
      changed_when: false

    - name: Add yarn global bin directory to PATH in .bashrc      # .bashrcにyarnを登録し、コマンドからグローバルモジュールを実行できるようにする。
      lineinfile:
        path: /home/ec2-user/.bashrc
        line: 'export PATH="$PATH:{{ yarn_bin_output.stdout }}"'
        state: present
```
</div></details>


<br>

- 最後に、上記yamlファイルがあるディレクトリで`ansible-playbook -i inventory.ini setup_ec2.yml`を実行する。すると、yamlに記述された各タスクが順番に実行されていく。全てのタスクが正しく実行されると、以下のような表示が出る。また、実際にEC2インスタンスのCUIを開き、`ls -la`を実行すると、npmやpm2、yarnなどをインストールしたディレクトリが作成されていることが確認できる。
![Ansible実行結果](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/f49529d1-f27d-4824-bd37-1c983d1a8d76)

<br>

### 7. PM2を用いたデプロイ(Ubuntu)
- 任意の場所で`pm2 init simple`を実行し、ecosystem.config.jsを作成、以下の内容を記述する。セクション4で作成したファイルと同名だが、こちらはデプロイのための設定を記述している。
```javascript
module.exports = {
    deploy: {
      production: {
        user: 'ec2-user',                            // インスタンスのログインユーザー名。ほとんどの場合ec2-userで固定。
        host: 'インスタンスのDNS',                    // 例：ec2-54-64-138-161.ap-northeast-1.compute.amazonaws.com
        key: `SSH接続用のキーまでのフルパス`,          // EC2に接続するためのSSHキー
        ref: `origin/main`,                          // 引用元のブランチ。main以外から引用したい場合は、そのブランチ名を記入する。
        repo: 'デプロイ元のGitリポジトリのリモートURL', // 例：git@github.com:yuki-hakozaki/Ansible_deploy.git
        path: '/home/ec2-user/app/',                 // デプロイフォルダーの格納先。今回はAnsibleのセットアップ中に作成したappディレクトリを指定。
        "post-deploy":                               // デプロイ後にリモートマシンのCUIで実行するコマンド。

        'cd /home/ec2-user/app/source/React/back && yarn install && npx tsc --esModuleInterop server.ts && cd ../front && yarn install && npm run build && cd .. && pm2 start ecosystem.config.js',  
        env: {
          NODE_ENV: 'production'
        }
      }
    }
  };
```
- SSHリモートURLは、リポジトリ画面の「Code」から確認できる。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/7a2649cb-8d6b-4f9e-b7b2-dd9c15e3fb65)





<br>

- 内容を記述したら、まず`pm2 deploy ecosystem.config.js production setup`をCUIで実行する。これにより、ディレクトリ構成とソースコードのコピーが実行される。EC2のCUIで確認すると、ホームディレクトリ直下のappにソースコードが追加されていることが確認できる。

- 次に`pm2 deploy ecosystem.config.js production --force`を実行する。これにより、post-deployに記されたコマンドが実行され、Nodeモジュールのインストールやアプリのビルド、サーバーの起動などが行われる。
  - 本来--forceオプションは必要ないが、ドキュメント作成時に原因不明のエラーが発生したため強制実行している。現状、これで問題なくデプロイが行えている。
  - post-deployコマンドの`npm run build`では、フロントエンドのビルドを行っている。

<br>


- なお、予め作成したフォルダーとGithubからデプロイしたフォルダーの間には、sourceというフォルダーが挟まるので、"post-deploy"コマンドの実行の所で、ディレクトリ指定を`cd /home/ec2-user/app/React/back`とするとエラーになる。
- 上記デプロイが終わった後、インスタンスのIPv4アドレスをブラウザのアドレスバーに入力し、ポート3000でアクセスする。デプロイが正しく成功していれば、課題5で作成したアプリが起動する。同時に、インスタンスのCUI上で`pm2 status`を実行すると、以下のような表示となり、サーバーが起動していることが確認できる。<p>
![image](https://github.com/yuki-hakozaki/SE_Learning/assets/83741099/7808f9a0-3b45-488a-b44e-76751f934e52)


- これにより、EC2インスタンスの自動設定とアプリのデプロイが完了した。

<br>
<br>

### 8. アプリ起動の自動化

- アプリをデプロイしたインスタンスにSSH接続するか、もしくはAWSマネジメントコンソールからEC2 Instance Connectを開き、インスタンスのCUIを起動する。
- `pm2 status`からアプリが起動していることを確認し、`pm2 startup`を実行する。すると、以下のような表示が出る。
```
[PM2] Init System found: systemd
[PM2] To setup the Startup Script, copy/paste the following command:
sudo env PATH=$PATH:/home/ec2-user/.nvm/versions/node/v18.16.0/bin /home/ec2-user/.nvm/versions/node/v18.16.0/lib/node_modules/pm2/bin/pm2 startup systemd -u ec2-user --hp /home/ec2-user
```
- このうち、 `sudo env ...`から始まる一行を全てコピーし、それをコマンドで実行する。その後、PM2の実行画面が出力されるので、`pm2 save`を実行すると、現在の設定が保存され、インスタンスを再起動してもアプリが自動で起動するようになる。




<br>
<br>

## メモ
- CMSでは、Greengrassにおける筐体のコアデバイス登録、およびコンポーネントのデプロイ操作においてAnsibleが使用されている。

<br>

## 次のステップ
[ステップ7：AWS CloudFormationおよびAWS CDKについて](https://github.com/yuki-hakozaki/SE_Learning/wiki/%E3%82%B9%E3%83%86%E3%83%83%E3%83%977%EF%BC%9AAWS-CloudFormation%E3%81%8A%E3%82%88%E3%81%B3AWS-CDK%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)



