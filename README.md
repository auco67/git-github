# git+github

## 目次

- [gitとgithub](#0)
- [第一章　gitの使い方](#1)
    - [Git 初期設定](#01)
    - [Git リポジトリの作成](#02)
    - [Git コミット](#03)
    - [Git ブランチ](#04)
    - [Git マージ](#05)

<a id="0"></a>

## gitとgithub

gitは「手元のパソコンで動かすツール（道具）」であり、githubは「それをネット上で共有・管理するWebサービス（場所）」です。

- git：自分のパソコン内でファイルの変更履歴を記録・管理するためプログラム
- github：Gitを使って管理しているコードや変更履歴をネット上の共有プラットフォーム保存・共有できるWebサービス

<a id="1"></a>

## 第一章　gitの使い方

<a id="01"></a>

### Git 初期設定

1. [公式サイト](https://git-scm.com/install/windows)からgitインストーラーをインストールする

    ![image](imgs/git_installer.png)

    インストール手順は、[Gitのインストール方法(Windows版)](https://qiita.com/takeru-hirai/items/4fbe6593d42f9a844b1c)を参考に！

2. ローカル上にフォルダを作成する

    コマンドを実行する

    ```
    PS C:\Users\user\Documents\github> mkdir git+github
    ```

<a id="02"></a>

### Git リポジトリの作成

1. `git bash`を起動し初期設定を行う

    ```
    $ git config --global user.name 'user_name'
    $ git config --global user.email user_email@gmail.com
    ```

    上記設定後、内容を確認するには次のコマンドを実行する
    ```
    $ git config user.name
    $ git config user.email
    ```

1. 作成したフォルダに移動する

    ```
    $ cd Documents/github/git+github
    ```

1. ターミナル上で`git init`を実行する

    ```
    $ git init
    Initialized empty Git repository in C:/Users/user/Documents/github/git+github/.git/
    ```
    
    `.git`という隠しフォルダが生成されている

    ```
    $ ls --all
    ./  ../  .git/
    ```

    ※`.git`フォルダには、実際にバージョン管理されているファイルの記録や変更点の記録が保存されている


<a id="03"></a>

### Git コミット

1. バージョン管理するためのファイルを作成する

    ```
    $ touch new_file.txt
    ```

1. `git status`でバージョン管理状況を確認する

    ```
    $ git status
    On branch main

    No commits yet

    Untracked files:
    (use "git add <file>..." to include in what will be committed)
            new_file.txt

    nothing added to commit but untracked files present (use "git add" to track)
    ```

    ※`Untracked files`とあるように現時点ではこのファイルはバージョン管理されていない状態である

1. `git add <file name>`でステージングにファイルを追加する

    ```
    $ git add new_file.txt
    $ git status
    On branch main

    No commits yet

    Changes to be committed:
    (use "git rm --cached <file>..." to unstage)
            new file:   new_file.txt
    ```
1. `git commit -m "コメント記載"`でリポジトリに登録する

    ```
    $ git commit -m "first commit"
    [main (root-commit) 883eb46] first commit
    1 file changed, 0 insertions(+), 0 deletions(-)
    create mode 100644 new_file.txt
    ```

1. `new_file.txt`ファイルを変更する

    `echo "追加コメント" >> <file name>`でコメントを追加する

    ```
    $ echo "新しく行を追加する" >> new_file.txt
    ```

    `cat <file name>`でテキストファイルの中身を確認することができる

    ```
    $ cat new_file.txt
    新しく行を追加する
    ```

1. 再度`git status`でバージョン管理状況を確認する

    ```
    $ git status
    On branch main
    Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git restore <file>..." to discard changes in working directory)
            modified:   new_file.txt
    ```

    ※変更したファイルが`modified`と表示されている

1. 再度、ステージングに追加とリポジトリに登録を行う

    ```
    $  git add new_file.txt
    warning: in the working copy of 'new_file.txt', LF will be replaced by CRLF the next time Git touches it
    ```

    ```
    $ git commit -m "update: コメントを追加"
    [main 2cab8a8] コメントを追加
     1 file changed, 1 insertion(+)
    ```

1. `git log`でコミット履歴を確認する

    ```
    $ git log
    ommit 2cab8a8c3b2a9311562cdda79bcf5bacf35edc75 (HEAD -> main)
    Author: ##############
    Date:   Wed May 27 11:18:39 2026 +0900

        コメントを追加

    commit 883eb4618a1dffa33b6dea0942b8d2ae3b937118
    Author: ##############
    Date:   Wed May 27 11:09:33 2026 +0900

        first commit
    ```

1. 再度、`new_file.txt`ファイルを変更する

    ```
    $ echo "削除される行" >> new_file.txt
    ```

    `new_file.txt`の中身を確認する

    ```
    $ cat new_file.txt
    新しく行を追加する
    削除される行
    ```

1. `git diff`で`new_file.txt`の差分を確認する

    ```
    $ git diff
    warning: in the working copy of 'new_file.txt', LF will be replaced by CRLF the next time Git touches it
    diff --git a/new_file.txt b/new_file.txt
    index c5bede1..cad39bf 100644
    --- a/new_file.txt
    +++ b/new_file.txt
    @@ -1 +1,2 @@
    新しく行を追加する
    +削除される行
    ```

    `+削除される行`が追加されていることが表示される

1. `git restore`で一つ前のバージョンに戻す

    ```
    $ git restore new_file.txt
    ```

    `cat <file name>`でテキストファイルの中身を確認する

    ```
    $ cat new_file.txt
    新しく行を追加する
    ```

    一つ前のバージョンにファイルが変更されていることがわかる。

<a id="04"></a>

### Git ブランチ

バージョン管理されたものは`master(main)`で管理される。この内容から枝分かれしたものを`ブランチ`という。大本の`master(main)`の内容はそのまま管理し、これを複製して作成したブランチ上で新しい機能を追加していく。

1. 存在するブランチを確認する

    ```
    $ git branch
    * main
    ```

    ※`main`ブランチが一つあり、かつ、現在アクティブである`*`が先頭についている


1. ブランチを作成する

    ```
    $ git branch featrue1
    $ git branch feature2
    ```

    存在するブランチを確認する

    ```
    $ git branch
        feature2
        feature1
        * main
    ```

    ※`feature1`と`feature2`いうブランチが表示される

1. `feature1`のブランチに移動する

    ```
    $ git switch feature1
    Switched to branch 'feature1'
    ```

    存在するブランチを確認する

    ```
    $ git branch
      feature2
    * feature1
      main
    ```

    `feature1`がアクティブとなっている`*`が先頭についている

1. この状態で`new_file.txt`に変更を加える

    ```
    $ echo "feature1で行追加" >> new_file.txt
    ```

    ファイルの中身を確認する

    ```
    $ cat new_file.txt
    新しく行を追加する
    feature1で行追加
    ```

    ステージングに追加する

    ```
    $ git add new_file.txt
    warning: in the working copy of 'new_file.txt', LF will be replaced by CRLF the next time Git touches it
    ```

    リポジトリに登録する

    ```
    $ git commit -m 'add: feature1で追加'
    [feature1 8d8a893] add: feature1で追加
    1 file changed, 1 insertion(+)
    ```

1. `feature2`のブランチに移動する

    ```
    $ git switch feature2
    Switched to branch 'feature2'
    ```

    存在するブランチを確認する

    ```
    $ git branch
    * feature2
      feature1
      main
    ```

    `feature2`がアクティブとなっている`*`が先頭についている

1. この状態で`new_file.txt`に変更を加える

    ```
    $ echo "feature2で行追加" >> new_file.txt
    ```

    ファイルの中身を確認する

    ```
    $ cat new_file.txt
    新しく行を追加する
    feature2で行追加
    ```

    ステージングに追加する

    ```
    $ git add new_file.txt
    warning: in the working copy of 'new_file.txt', LF will be replaced by CRLF the next time Git touches it
    ```

    リポジトリに登録する

    ```
    $ git commit -m 'add: feature2で追加'
    [feature1 8d8a893] add: feature2で追加
    1 file changed, 1 insertion(+)
    ```

1. `main`のブランチに移動する

    ```
    $ git switch main
    Switched to branch 'main'
    ```

    `new_file.txt`のファイルの中身を確認する

    ```
    $ cat new_file.txt
    新しく行を追加する
    ```

    ※`feature1`と`feature2`の追加した内容が`main`には適用されていないことが確認できる。このようにブランチを作成することによりお互いを干渉せずにバージョン管理を行うことができる。


<a id="05"></a>

### Git マージ

`main`に`feature1`と`featrue2`を統合する

1. `feature1`をマージする

    `main`がアクティブであることを確認する

    ```
    $ git branch
      featrue2
      feature1
    * main
    ```

    `feature1`を統合する

    ```
    $ git merge feature1
    Merge made by the 'ort' strategy.
    new_file.txt | 1 +
    1 file changed, 1 insertion(+)
    ```

    `new_file.txt`の中身を確認する

    ```
    cat new_file.txt
    新しく行を追加する
    feature1で行追加
    ```

    `feature1`の変更内容が反映されていることが確認できる

1. `feature2`をマージする

    `feature2`を統合する

    ```
    $ git merge feature2
    Auto-merging new_file.txt
    CONFLICT (content): Merge conflict in new_file.txt
    Automatic merge failed; fix conflicts and then commit the result.
    ```

    `CONFLICT`というファイルの突合が起きていることが確認できる

    `new_file.txt`の中身を確認する

    ```
    cat new_file.txt
    新しく行を追加する
    <<<<<<< HEAD
    feature1で行追加
    =======
    feature2で行追加
    >>>>>>> featrue2
    ```

    ※`<<<<<<< HEAD`から`>>>>>>> featrue2`の間で突合している箇所を明示されているのが確認できる

    `new_file.txt`を次のように修正する

    new_file.txt
    ```
    新しく行を追加する
    feature1で行追加
    feature2で行追加
    ```

1. この状態でステージングに追加とリポジトリへ登録を行う

    ```
    $ git add new_file.txt
    $ git commit -m "feature1とfeature2をマージ"
    [main dcebaad] feature1とfeature2をマージ
    ```

    問題なく`main`に`feature1`と`feature2`を統合することができた。