Googleの二要素認証をコマンドで楽にしたいというわけで、oathtoolを使うコンテナを作成した。  
Dockerfileからビルド起動したあと、ホストにてコマンドエイリアスを設定することで、認証用コマンドが作成できる。  

```
下記を追記
[root@localhost ~]# cat ~/.bashrc
alias google_key='docker exec -t ubuntu1 oathtool --totp -d 6 --time-step-size=30s --base32 "RDFKOE5O6B7PXORRTTD7IUNGULRHAPWU"'
alias aws-01='echo PIN`google_key`'
[root@localhost ~]# 
[root@localhost ~]# 
[root@localhost ~]# source ~/.bashrc
[root@localhost ~]# 
[root@localhost ~]# 
[root@localhost ~]# google_key
777777
[root@localhost ~]# 
[root@localhost ~]# 
[root@localhost ~]# PIN付きも行ける。
[root@localhost ~]# 
[root@localhost ~]# aws-01
PIN777777
```

<備考>  
UbuntuのDockerfileを作るとき、以下のようなエラーメッセージも出た。  

```
■エラーメッセージ
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
debconf: unable to initialize frontend: Readline
debconf: (This frontend requires a controlling tty.)
debconf: falling back to frontend: Teletype
dpkg-preconfigure: unable to re-open stdin:
```

インストーラで使うユーザインタフェースを制御する環境変数を入れたことで解決した。  
インタラクティブな設定をしなくなる（＝入力待ちでブロックしなくなる）ので、自動インストールの際には便利  

```
DEBIAN_FRONTEND=noninteractive 
```

https://www.debian.org/releases/sarge/s390/ch05s02.html.ja


<br>
<参考>  
Ubuntu Weekly Recipe：第508回　Ubuntuでコマンドラインからワンタイムパスワードを扱う #gihyojp  
https://gihyo.jp/admin/serial/01/ubuntu-recipe/0508  
第5章 インストールシステムの起動  
https://www.debian.org/releases/sarge/s390/ch05s02.html.ja  
