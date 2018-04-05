### nodeサーバーの起動方法
## 1. nodeがインストールされていることを確認  
```command
node -v
```
「v6.11.1」などnodeのバージョンが表示されればOK

## 2. ファイルからnodeサーバー起動  

ディレクトを移動  
```command
cd /<path>/keijiban20180403/keigiban-api/  
```  
nodeサーバー起動
```command
node index.js
```  
コンソール上に以下が出力されれば、OK
```
Server Start
```
## 3. ブラウザで確認  
http://localhost:8000/  

にアクセス出来れば、nodeサーバー起動完了
