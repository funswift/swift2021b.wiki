## はじめに
　GitHubのクローンするところから始めて、コミットした変更をプッシュするところまで進めます。  
　以下の手順で上手くいかないことや分からないことがあった場合は、  
　様子がわかるスクリーンショット（エラー文など）と一緒に、Slackの"#teamb-tech"チャンネルで質問してください！  

## 導入/開発手順
### GitHubからswift2021bのリポジトリをクローンする
1. Macの人は、キーの`command`+`space`でSpotlight検索を開き、`terminal`と打ってターミナルを起動してください。  

2. AndroidStudioProjectsフォルダ内に移動します。  
僕の環境ではフォルダはユーザー直下(ターミナルを開いた状態でユーザーにいます)にあったので、   
`cd AndroidStudioProjects`と打って移動します。  
フォルダがない場合は`ls`や`pwd`コマンドなどを使って探してみてください。  

3. クローンする前にgitがあることを確認します。`git`と打ってたくさんメッセージが出てきた場合は大丈夫です。  
`git clone https://github.com/funswift/swift2021b`と打ってクローンします。  
この時、GitHubアカウントのログインを求められることがあります。[アカウント名] (例:yuto5176)と[パスワード]を入力してください。  
クローンできた場合は`swift2021b`のフォルダが追加されているはずです。  

4. AndroidStudioを開き、`Open an Existing Project`からAndroidフォルダを開きます。  
場所は`(Macのユーザー名)/AndroidStudioProjects/swift2021b/Android`にあります。  
フォルダを開いたら、ビルドができるか確認します。  
キーの`control`+`R`を押すか、AndroidStudio画面の上方にある三角のボタンを押してください。  

### コードを書き換える
ここから実際の開発と同じ手順でGit/GitHubを使っていきます。  

5. 左下にある`Terminal`を押してターミナルを開きます。先ほど開いたターミナルと同じものです。  

    <img width="389" alt="スクリーンショット 2021-10-14 16 09 51" src="https://user-images.githubusercontent.com/52201217/137278226-25df5498-bc6d-4746-a6e4-b82262b5f84f.png">  

    `git checkout -b [任意のブランチ名]`と打ってブランチを作り移動します。  
    `git branch`と打って作ったブランチにいることを確認してください。

6. AndroidStudioに戻り`app/res/layout`の中にある`activity_main.xml`を開いてください。  

    <img width="297" alt="スクリーンショット 2021-10-14 16 09 16" src="https://user-images.githubusercontent.com/52201217/137278080-8acd9679-7c75-40f7-b2ad-81e5f26e8cab.png">  

    右上の`Design`の横にある`Code`のボタンを押しプログラムの表示にしてください。  

    <img width="463" alt="スクリーンショット 2021-10-14 16 08 25" src="https://user-images.githubusercontent.com/52201217/137278339-c6c9868e-c1f7-4fa7-92d5-d41a31e5b6f2.png">  

    HelloWorldと書いてある文を好きな文章に変えて保存してください。

### 変更をコミットしてGitHubにプッシュする
7. 5で開いたターミナルに戻ります。  

    `git add .`で全変更ファイルを追加し、  
    `git commit -m "[任意の変更メッセージ]"`でコミットして変更を保存します。  
    `git push origin [先ほど作ったブランチ名]`でプッシュをしてGitHubに送ります。  

    GitHubを開いて`main`と書かれたボタンを押して作ったブランチがあれば完了です。  

    <img width="497" alt="スクリーンショット 2021-10-14 17 26 09" src="https://user-images.githubusercontent.com/52201217/137282140-e1d70382-033c-4061-81ed-f34594dbccfc.png">  

### プルリクエストの確認

参考
https://qiita.com/ikuwow/items/fb52a54c086398eb5b92
https://qiita.com/tarr1124/items/d807887418671adbc46f

## 最後に
　ここまでがGitHubを使った導入/開発の手順です。  
　コード見て欲しい時や作業が終わった時はプルリクエストを出してメンバーに見てもらいましょう。  
　プルリクエストが通ればマージされてメンバーの作業フォルダに反映させることができます。  
　プルリクエストについてはまた今度書きます。  
　わからないことや間違いがあれば"#teamb-tech"で聞いてみてください！

## 書いた人の環境
　MacbookAir e2020  
　macOS Catalina 10.15.6  
　AndroidStudio 4.1.1  