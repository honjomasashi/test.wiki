### 目次
- [概要](#概要)
- [スマートフォンで接続する方法](#スマートフォンで接続する方法)
- [PCで接続する方法](#PCで接続する方法)
- [プロファイル](#プロファイル)
- [おかしいな、と思ったら](#おかしいな、と思ったら  )
- [補足](#補足)


## 概要
OpenVPNアプリでAWSのClientVPNに接続することで、IP制限をしているページにアクセスすることができます。  

![ClientVPN_Image](https://user-images.githubusercontent.com/52397203/68288914-9a469e80-00c8-11ea-9ecf-29ee34672249.png)
#### 注意
VPN接続している間は、すべての通信（Slack、メール、バックグラウンド通信など）がVPN経由となります。  
VPN接続中は不要な通信は、下記「VPN設定のデメリット」にも記載しているように盗聴されるリスクが0ではないため
なるべく行わないよう心掛けてください。  

## スマートフォンで接続する方法  
    
### 1. OpenVPN Connect アプリをインストール  
[GooglePlay](https://play.google.com/store/apps/details?id=net.openvpn.openvpn&hl=ja)もしくは[AppStore](https://apps.apple.com/jp/app/openvpn-connect/id590379981)からインストール可能です。  
"OpenVPN" で検索すると複数表示されますが、GooglePlayなら "OpenVPN", AppStoreなら "OpenVPN Technologies" が公開しているものを使用してください。  
悪意のあるアプリを使用してしまうと通信データを抜かれる恐れがあります。  

![GooglePlay](https://user-images.githubusercontent.com/52397203/68820237-fbc0cb80-06cd-11ea-91f3-16a589e54920.jpg "GooglePlay") 
![AppStore](https://user-images.githubusercontent.com/52397203/68820238-fbc0cb80-06cd-11ea-9018-3e29fc2933c0.jpg "AppStore")
### 2. プロファイルを用意  
[client-config-sp.ovpn](#client-config-spovpn) のテキスト内容を拡張子「.ovpn」の形で保存後、ovpnファイルを移動または内容のコピー＆ペーストなどの方法でスマートフォン上にて閲覧できるようにしてください。※方法は自由です。  
SlackやMailで送るなど、各々楽な方法で構いませんが、宛先ミスには気を付けてください。  
ファイル名は変更して構いませんが、拡張子は変えないでください。
（例："hoge.ovpn" など）  
  
### 3. アプリでプロファイルをインポート  
アプリを起動します。  
[OVPN Profile] を選択します。  
ファイルへのアクセス許可を求められるので許可します。  
2. でダウンロードしたファイルを選択して [IMPORT] を選択します。  
Titleはわかりやすい物にしてください。（後で変更可能です）  
Username,Password は個別に発行したアカウントを入力してください。 

![vpn_ios_settings](https://user-images.githubusercontent.com/52397203/68824046-f026d200-06d8-11ea-942e-c91076680626.jpg)

メールから直接、もしくはダウンロードしたファイルを [共有] や [アプリで開く] から [OpenVPN Profile] を選択することでもインポートできます。※下記例はiphone使用時です

![vpn_ios_mail](https://user-images.githubusercontent.com/52397203/68822897-878a2600-06d5-11ea-95a8-41e4269225d5.jpg)
  
### 4. 接続  
登録した Title の横のトグルを選択するとVPNに接続します。  
接続許可を求められるので [OK] を選択します。  
証明書を選べと言われますが、アカウント認証を行っているので不要です。 [CONTINUE] を選択します。  

![vpn_ios_connect](https://user-images.githubusercontent.com/52397203/68825324-0fbff980-06dd-11ea-8ba5-dc8011771204.jpg)

ステータスバーに[鍵マーク]or[VPN]が表示されたら接続成功です。  
![vpn_mark](https://user-images.githubusercontent.com/52397203/68826319-b954ba00-06e0-11ea-8073-23852f0b4cb1.jpg)
  
以降のネットワーク接続はすべてVPN経由となります。  
事務局画面など、IP制限のかかっている画面にもアクセスできます。  

### 5. 切断
作業が完了したら必ずVPN接続を終了してください。（注:忘れないでください。)  
アプリを起動して再度トグルを選択すればVPN接続は終了します。  
念のため、ステータスバーに鍵マークが表示されていないことを確認してください。  

***
## PCで接続する方法
※ Windows前提の手順ですがMacでも大体同じ流れで出来ます
  
### 1. OpenVPN Connect アプリをインストール  
[公式サイト](https://openvpn.net/community-downloads/)からインストーラーをダウンロードし、インストールしてください。  
インストールはすべてDefaultのまま [Next] を選択し続ければOKです。  
権限がなんたら言われたら情シスに相談。  
  
### 2. プロファイルを用意  
[client-config-pc.ovpn](#client-config-pcovpn) の内容をPC上にテキストファイルとして保存してください。  
ファイル名は変更して構いませんが、拡張子は変えないでください。  
  
### 3. アプリでプロファイルをインポート  
インストールが完了すると、アプリが起動してタスクトレイに常駐します。起動していない場合は "OpenVPN GUI" を起動してください。  
タスクトレイのアイコン上で右クリックをし、[ImportFile] を選択します。  
2. でダウンロードしたファイルを選択してください。  
  
### 4. 接続  
タスクトレイのアイコン上で右クリックをし、[接続] を選択します。  
ユーザ名,パスワード は個別に発行したアカウントを入力してください。  
接続に成功するとタスクトレイのアイコンが緑色になります。  
  
以降のネットワーク接続はすべてVPN経由となります。  
事務局画面など、IP制限のかかっている画面にもアクセスできます。  

### 5. 切断
作業が完了したら必ずVPN接続を終了してください。（注:忘れないでください。)  
タスクトレイのアイコン上で右クリックをし、[切断] を選択すればVPN接続は終了します。   
念のため、アイコンが緑から灰色に変わっていることを確認してください。  

***
## プロファイル
#### client-config-sp.ovpn
```
client
dev tun
proto udp
remote sp.cvpn-endpoint-022136a04ca9a04b7.prod.clientvpn.ap-northeast-1.amazonaws.com 443
remote-random-hostname
resolv-retry infinite
nobind
persist-key
persist-tun
remote-cert-tls server
cipher AES-256-GCM
verb 3
<ca>
-----BEGIN CERTIFICATE-----
MIIDODCCAiCgAwIBAgIJAKN8H+bKydUnMA0GCSqGSIb3DQEBCwUAMBcxFTATBgNV
BAMMDGpvYmNhbi5sb2NhbDAeFw0xOTExMDUwODMwMTdaFw0yOTExMDIwODMwMTda
MBcxFTATBgNVBAMMDGpvYmNhbi5sb2NhbDCCASIwDQYJKoZIhvcNAQEBBQADggEP
ADCCAQoCggEBAPSq2D4GARjXaKMhx776WlffNQXoIpZSHpzqiM7uoCQ8ziuxQQc8
uUdftO0n2C9tB/WRDQM+I5WD91jMKAwr7OVB35a8rOb0WnJ9vybByECQ374fSL9r
dAShw9eQoK0qXJ0azD/P1xI6zNFg1pzs7s2EZwzOhibLGtTd70zzaKWkC2VlryuS
V1hx1iDsu3rl6hZ3ymjmwcZblLWJNwkGBrbpx9V8Rm2sl5pL0KMbiWitxklzliSQ
GSh6CeeVYfQEwfYt4JnXxihk7Z+USXmQg1IPXJ2YgjU6zTbad9RCID64HZXIsViE
hqGXgSDEVp7EfjguOP2RLSe6Fr6mvOYa1q8CAwEAAaOBhjCBgzAdBgNVHQ4EFgQU
seXZqOPSy1woWvH2ZOqAwsyCdWkwRwYDVR0jBEAwPoAUseXZqOPSy1woWvH2ZOqA
wsyCdWmhG6QZMBcxFTATBgNVBAMMDGpvYmNhbi5sb2NhbIIJAKN8H+bKydUnMAwG
A1UdEwQFMAMBAf8wCwYDVR0PBAQDAgEGMA0GCSqGSIb3DQEBCwUAA4IBAQDJxN4j
e3hIfnoFTlZH+J4OBXiBza1twlQ/uckQbqkfJqiNWmZk+L+pUi5mnIsA35nIYH0r
BJr3Kgw5PmcVRR6ISST48c6+0268HV5rjlzyrMMDL8zfbbJnHActOqhKy6vBlWJP
/XOwsXulX1vOM3qRQEmoLlp73D5yKvc5FgtwabmYuRCr5p05ogulCoVt//UchV0K
bk9+hnXbK0DiH2Edo6G1i/9e9TH4Nr3M3t8C2nyIHXVXsoYL6tlgKbLgpi4XrxLV
2Y8tPxkwrbt2ZAedDkonNnhqkmvQDzuiGzTXNKrXjKkZqx5ZdMGYUUqKEM09S9nI
lEeYP3ViBjkKr68x
-----END CERTIFICATE-----

</ca>
auth-user-pass
reneg-sec 0
```
#### client-config-pc.ovpn
```
client
dev tun
proto udp
remote cvpn-endpoint-022136a04ca9a04b7.prod.clientvpn.ap-northeast-1.amazonaws.com 443
remote-random-hostname
resolv-retry infinite
nobind
persist-key
persist-tun
remote-cert-tls server
cipher AES-256-GCM
verb 3
<ca>
-----BEGIN CERTIFICATE-----
MIIDODCCAiCgAwIBAgIJAKN8H+bKydUnMA0GCSqGSIb3DQEBCwUAMBcxFTATBgNV
BAMMDGpvYmNhbi5sb2NhbDAeFw0xOTExMDUwODMwMTdaFw0yOTExMDIwODMwMTda
MBcxFTATBgNVBAMMDGpvYmNhbi5sb2NhbDCCASIwDQYJKoZIhvcNAQEBBQADggEP
ADCCAQoCggEBAPSq2D4GARjXaKMhx776WlffNQXoIpZSHpzqiM7uoCQ8ziuxQQc8
uUdftO0n2C9tB/WRDQM+I5WD91jMKAwr7OVB35a8rOb0WnJ9vybByECQ374fSL9r
dAShw9eQoK0qXJ0azD/P1xI6zNFg1pzs7s2EZwzOhibLGtTd70zzaKWkC2VlryuS
V1hx1iDsu3rl6hZ3ymjmwcZblLWJNwkGBrbpx9V8Rm2sl5pL0KMbiWitxklzliSQ
GSh6CeeVYfQEwfYt4JnXxihk7Z+USXmQg1IPXJ2YgjU6zTbad9RCID64HZXIsViE
hqGXgSDEVp7EfjguOP2RLSe6Fr6mvOYa1q8CAwEAAaOBhjCBgzAdBgNVHQ4EFgQU
seXZqOPSy1woWvH2ZOqAwsyCdWkwRwYDVR0jBEAwPoAUseXZqOPSy1woWvH2ZOqA
wsyCdWmhG6QZMBcxFTATBgNVBAMMDGpvYmNhbi5sb2NhbIIJAKN8H+bKydUnMAwG
A1UdEwQFMAMBAf8wCwYDVR0PBAQDAgEGMA0GCSqGSIb3DQEBCwUAA4IBAQDJxN4j
e3hIfnoFTlZH+J4OBXiBza1twlQ/uckQbqkfJqiNWmZk+L+pUi5mnIsA35nIYH0r
BJr3Kgw5PmcVRR6ISST48c6+0268HV5rjlzyrMMDL8zfbbJnHActOqhKy6vBlWJP
/XOwsXulX1vOM3qRQEmoLlp73D5yKvc5FgtwabmYuRCr5p05ogulCoVt//UchV0K
bk9+hnXbK0DiH2Edo6G1i/9e9TH4Nr3M3t8C2nyIHXVXsoYL6tlgKbLgpi4XrxLV
2Y8tPxkwrbt2ZAedDkonNnhqkmvQDzuiGzTXNKrXjKkZqx5ZdMGYUUqKEM09S9nI
lEeYP3ViBjkKr68x
-----END CERTIFICATE-----

</ca>
auth-user-pass
reneg-sec 0
```

## おかしいな、と思ったら  
### VPNにつないでいるはずなのに、事務局画面などにアクセスできない
自分がどのIPからアクセスしているか確認できるサイトがあります。（[ここ](https://www.cman.jp/network/support/go_access.cgi)とか）  
`3.113.224.210` `13.230.134.120` 以外が表示される場合は、VPNに接続できていません。  
再接続したり、ユーザ名,パスワードが間違っていないか確認してみてください。  
### スマホでVPNに接続できない。通知画面に「Looking up DNS name」と表示され続ける  
おそらくPC用プロファイル(client-config-pc.ovpn)を使用しています。  
正しいプロファイルをダウンロードし、IMPORTしなおしてください。  
テキストアプリなどでファイルを開いて4行目が `remote sp.cvpn-endpoint` で始まっていれば正しいプロファイルです。
（PC用プロファイルは `remote cvpn-endpoint` で始まります）

## 補足
### そもそもVPNとは

「Virtual Private Network」の略語で、訳すと「仮想専用線」という意味であり、インターネット上に仮想的な専用線を設けて、セキュリティ上の安全な経路を使ってデータのやり取り、閲覧が可能になる

もう少し理解したい方向けのページは以下から  

[【VPNとは？その基本から安全なVPN接続を徹底解説】](https://cybersecurity-jp.com/security-measures/26436)  
（参考：サイバーセキュリティ.com）

### VPN設定を行う際のデメリット  
VPN設定を行うことにより生じるデメリットは以下の通りです。
モバイル通信を行う機会が多いかと考えられますので、軽く以下の内容を理解しておいてください  

VPN設定のデメリット  
・通信内容が盗聴される危険が0ではない  
・通信速度が遅くなることもある  
・外出先の利用ではスマホなどのバッテリーの消耗が少し早くなる  
