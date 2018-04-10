# YourFirstRepoForF201710

## 本日のマテリアル

[GitHub for developers](http://ikeike443.github.io/training-kit/courses/github-for-developers.html)  
[GitHub Services On-demand training](https://services.github.com/on-demand/)

### gitツール

[Git for Windows](https://git-for-windows.github.io/)  
[GitHub Desktop](https://desktop.github.com/)  

### git資料

[Gitチートシート](https://services.github.com/on-demand/downloads/ja/github-git-cheat-sheet.pdf) - 印刷用PDF  
[Pro Git 2 eBook](http://git-scm.com/book/ja/v2) - Gitの一番詳しい電子書籍。無料。

https://thinkit.co.jp/article/8410

### 絵文字

[Emoji seacher](http://emoji.muan.co/) - 絵文字検索

### GitHub

[GitHub Guides](https://guides.github.com/)  
[GitHub Training & Guides](https://www.youtube.com/watch?v=FyfwLX4HAxM&list=PLg7s6cbtAD15G8lNyoaYDuKZSKyJrgwB-) - Youtube (日本語字幕付)  
[What is GitHub?](https://www.youtube.com/watch?v=w3jLJU7DT5E)

## git setup

### アカウント

nameとemailはGitHubに作ったアカウントと一致させてください。  
`$ git config --global user.name "name"`  
`$ git config --global user.email "email address"`  

確認  
`$ git config --list | grep name`  
`$ git config --list | grep email`  

### 表示と改行コードの設定

`$ git config --global color.ui auto`  

Windows  
`$ git config --global core.autocrlf true`  
Mac/Linux  
`$ git config --global core.autocrlf input`  

**改行コードを変更しない場合**  
`$ git config --global core.autocrlf false`

### Windowsユーザ

Git Bashでの日本語の文字化け対策  
`$ git config --global core.quotepath false`  
  
CommitメッセージをvimではなくNotepadで入力する場合。  
`$ git config --global core.editor notepad`  
*NotepadはSJISのため日本語はWEB上で文字化けしますのでご注意ください。*  
  
サクラエディタを指定してもOK。  
`$ git config --global core.editor "'C:/Program Files/sakura/sakura.exe' -CODE=4"`  
*sakura.exeのパスは、各自のローカルでご確認ください。*

秀丸(未確認 :bow: )  
`$ git config –global core.editor “‘C:/program files/hidemaru/hidemaru.exe’ //fu8”`

## 以下は必要に応じて設定を行ってください

### HTTP Proxy

`$ git config --global http.proxy http://xxxx:8080`  

### その他

GitHub Enterpriseを自己署名証明書で運用する場合(GitHub Enterprise使用する場合のみ)  
`$ git config --global http.sslVerify false`