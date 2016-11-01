## 特定のファイルを共有しないコマンド(新)

すでにファイルをaddしてしまっている場合のみ、

$ git rm --cached app/src/main/assets/noadd_* app/src/main/res/drawable/noadd_*

詳しくは、.gitignoreを確認してください

## 特定のファイルを共有しないコマンド(旧)

$ git add .

$ git rm --cached app/src/main/assets/noadd_* app/src/main/res/drawable/noadd_*

$ git commit


## refarence
* .gitignore の書き方
 * http://qiita.com/inabe49/items/16ee3d9d1ce68daa9fff

* 【Git】git rm --cached [ファイル名]：ファイルを管理対象から除外する
 * http://qiita.com/megu_ma/items/a438a71c84145f14d04e
