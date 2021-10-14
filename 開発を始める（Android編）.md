## はじめに
GitHubのクローンするところから始めて、コミットした変更をプッシュするところまで進めます。  
以下の手順で上手くいかないことや分からないことがあった場合は、  
様子がわかるスクリーンショット（エラー文など）と一緒に、Slackの"#teamb-tech"チャンネルで質問してください！  

## 導入手順
GitHubからswift2021bのリポジトリをクローンします。  
1. Macの人は、キーの"command"+"space"でSpotlight検索を開き、"terminal"と打ってターミナルを起動してください。  

2. AndroidStudioProjectsフォルダ内に移動します。  
僕の環境ではフォルダはユーザー直下(ターミナルを開いた状態でユーザーにいます)にあったので、   
" cd AndroidStudioProjects "と打って移動します。  
フォルダがない場合は"ls"や"pwd"コマンドなどを使って探してみてください。  

3. クローンする前にgitがあることを確認します。"git"と打ってたくさんメッセージが出てきた場合は大丈夫です。  
" git clone https\://github.com/funswift/swift2021b "と打ってクローンします。  
この時、GitHubアカウントのログインを求められることがあります。[アカウント名](例:yuto5176)と[パスワード]を入力してください。  
クローンできた場合は"swift2021b"のフォルダが追加されているはずです。  

4. AndroidStudioを開き、"Open an Existing Project"からAndroidフォルダを開きます。  
場所は"(Macのユーザー名)/AndroidStudioProjects/swift2021b/Android"にあります。  
フォルダを開いたら、ビルドができるか確認します。  
キーの"control"+"R"を押すか、AndroidStudio画面の上方にある三角のボタンを押してください。

コードを書き換えてGitHubに上げてみます。  
5. 左下にある"Terminal"を押してターミナルを開きます。先ほど開いたターミナルと同じものです。  
"git 