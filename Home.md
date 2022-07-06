# NHCC
NeosVRHeadlessClientControl

NHCCはWindowsにおけるNeosHeadless Clientをコマンドラインの操作から画面操作に代替するアプリケーションです。
他にもNHCC独自の機能もあります。
このアプリケーションによってWindows環境におけるHeadlessClient運用が快適になれば幸いです。

#紹介記事
https://note.com/imotchi0112/n/n6f011171e77d

# 起動

### 3.起動すると以下のような画面が表示されます。
![NHCC起動後](https://assets.st-note.com/img/1640440451265-NxrxErJxg5.png?width=800 "NHCC起動後")
<br>
<br>
### 4.赤色の部分にHeadlessのNeos.exeのファイルパスを入力します。
![NHCCexeのパス](https://assets.st-note.com/img/1640440503111-jmTAR7ctZb.png "NHCCexeのパス")
<br>
<br>
### 5.「起動時のConfig」の近くにある「...」ボタンを押すと「HeadlessConfig」フォルダの指定ができます。
![HeadlessConfig](https://assets.st-note.com/img/1640440707162-eDIrVJdpxC.png "HeadlessConfig")
<br>
<br>
### 6.「起動時のConfig」のプルダウンをクリックして先程設置したConfigファイルを選択しましょう。
![HeadlessConfig2](https://assets.st-note.com/img/1640440882843-vNUDlOOJUI.png "HeadlessConfig2")
<br>
<br>
### 7.「HDL起動」ボタンをクリックで起動します。
![NHCC_HDL起動](https://assets.st-note.com/img/1640440930998-m3lirKEBOe.png "NHCC_HDL起動")
<br>
<br>
### 8.「HOME」タブの「アクティブセッションリスト」の「🔁」のようなボタンをクリックすると開いているセッションの一覧が表示されます。
![NHCC_アクティブセッションリスト更新](https://assets.st-note.com/img/1640441564848-ONHC0BZ7UY.png "NHCC_アクティブセッションリスト更新")
<br>
<br>
### 9.「HOME」タブの「アクティブセッションリスト」の「人数」または「現在」をクリックすると、セッションにいるユーザーが「コンソール」に表示されます。
![NHCC_アクティブセッションリスト](https://assets.st-note.com/img/1640442199039-5vuAakArgP.png "NHCC_アクティブセッションリスト")
<br>
<br>
### 10.「HOME」タブの「アクティブセッションリスト」の任意の「セッション名」のセルを選択し、F2またはダブルクリックで直接編集することができます。
![NHCC_アクティブセッションリスト_セッション名変更](https://assets.st-note.com/img/1640442246343-y1KWVzZ4x5.png "NHCC_アクティブセッションリスト_セッション名変更")
<br>
<br>
### 11.「HDL終了」をクリックするとHeadless Clientがshutdownされ終了します。
![NHCC_HDL終了](https://assets.st-note.com/img/1640442260752-PbG4HipTuq.png "NHCC_HDL終了")




#日本語

#Tips
「HDLCommand.csv」でHeadlessCommandに紐づくToolTipを設定しています。
["コマンド","説明","使用方法"]となっています。
説明や使用方法をカスタマイズできます。
