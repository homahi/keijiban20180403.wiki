# nodejsのサービス化
以下のリンクを参考に対応を実施


<https://qiita.com/setouchi/items/0dcc5869e7eb0ab524ea>

### 手順(ec2-userで実施)
1. foreverモジュールをインストール
```
sudo npm install -g forever
```
1. 永続化設定を実施
```
forever start index.js 
```
1. foreverにどのプロセスが入っているかの確認
```
forever list 
```
1. /etc/rc.localに以下を追記し、自動化設定する
```
forever start /home/ec2-user/keijiban20180403/keijiban-api/index.js
```