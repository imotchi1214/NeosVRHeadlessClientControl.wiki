## 1.起動すると以下のような画面が表示されます。
![NHCC起動後](https://assets.st-note.com/img/1640440451265-NxrxErJxg5.png?width=800 "NHCC起動後")
<br>
<br>
## 2.赤色の部分にHeadlessのNeos.exeのファイルパスを入力します。
「...」ボタンをクリックしてファイルを指定できます。
![NHCCexeのパス](https://user-images.githubusercontent.com/70529267/185064353-7e911125-a28d-4d3a-8378-83914d0a49d6.png "NHCCexeのパス")
<br>
<br>
## 3.「起動時のConfig」の近くにある「...」ボタンを押すと「HeadlessConfig」フォルダの指定ができます。
「HeadlessConfig」フォルダ
初期設定では、「NHCC」フォルダ直下に存在する「HeadlessConfig」のフォルダが指定されています。
![HeadlessConfig](https://user-images.githubusercontent.com/70529267/185113519-75267c88-29d2-4772-baeb-147bb221597b.png "HeadlessConfig")
<br>
<br>
## 4.HeadlessConfigファイルを作成し、「３．」のフォルダに配置しましょう。
HeadlessConfigファイルは以下neosvr日本 wiki のConfig.jsonなどを参考して作成してください。<br>
NHCCで管理するHeadlessConfigファイル名は任意です。「イベント.json」などわかりやすい名前をつけておきましょう。
https://neosvrjp.memo.wiki/d/%A5%D8%A5%C3%A5%C9%A5%EC%A5%B9%A5%AF%A5%E9%A5%A4%A5%A2%A5%F3%A5%C8
<br>
<br>
## 5.「起動時のConfig」のプルダウンをクリックして先程設置したConfigファイルを選択しましょう。
![HeadlessConfig2](https://assets.st-note.com/img/1640440882843-vNUDlOOJUI.png "HeadlessConfig2")
<br>
<br>
## 6.「HDL起動」ボタンをクリックで起動します。
![NHCC_HDL起動1](https://assets.st-note.com/img/1640440930998-m3lirKEBOe.png "NHCC_HDL起動1")
<br>
起動してしばらく待ちましょう。
HeadlessConfigファイルに定義したワールド数が多いと時間がかかることがあります。
![NHCC_HDL起動2](https://user-images.githubusercontent.com/70529267/185119922-2b267754-2d32-44cd-b65c-9969887ac4e0.png "NHCC_HDL起動2")
<br>
「World running...」の状態でしばらくストップしていればすべてのセッションが立ち上がり、NHCCの操作が可能になります。
<br>
<br>
#<準備中>
## 8.「HOME」タブの「アクティブセッションリスト」の「🔁」のようなボタンをクリックすると開いているセッションの一覧が表示されます。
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
