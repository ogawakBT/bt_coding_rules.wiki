- マージルール

   プロジェクト内のルールがあればそれを遵守します。

   全体としてはとくに決めていません。何も取り決めがない場合は開発者がmasterにpushしていい事にします。


- Git コメント

   follow these for commit message

   https://chris.beams.io/posts/git-commit/

- Git Submodule

  自分の（bt内の）リポジトリ、やgithubのコードを使用するときは git submodule を使用しましょう。

  ```git submodule add  git@github.com:J*****a/bt_p**********or.git```

  など

  場所はbtの所有するコードは　bt_ext　というディレクトリを作成してその下に

  それ以外の場合は extというディレクトリを作成してその下に

  submodule のコードを変更したい場合

  btのコードで自分が編集できる場合は ブランチを作成して、その変更を push

  それ以外
　　
　少量であれば patchを作成する

  それ以外はファイルをコピーしてそれを普通に編集
  