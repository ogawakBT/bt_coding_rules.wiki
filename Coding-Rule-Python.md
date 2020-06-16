個別プロジェクトのルールが優先します。

このコーディングルールは告知なく改変される場合があります。

ルールの変更に伴う各プロジェクトのコードのメンテナンスに関してはプロジェクト責任者と協議の上行う事。

プロジェクト開始時点でのこのリポジトリのコミットidを記録しておく事が望ましい。

### Zen of Python

- Zen of Python に従うこと https://www.python.org/dev/peps/pep-0020/

### ディレクトリ構成

- モジュール化を考え必ずサブディレクトリを作成すること。サブディレクトリ名は英語の小文字（数字は含まない）とアンダースコアのみにすること

### コーディングルール

- コード中のコメント、ログなどの出力には英語を使用すること

- print文ではなくloggingを使用すること

    loggerは関数外でも関数内でもよい（2020.03現在）

```
    from logging import getLogger

    logger = getLogger(__name__)
    (or)
...
        logger = getLogger(__name__)
...
```

- pythonは原則 3系を使用。 3.6以降を推奨（2020.Jan）

- requirements.txt をつける事 

- 実行用スクリプトには ```if __name__ == '__main__': ``` を使用する

- コードのコメントは必要最小限にする

- 関数外で定義されている変数名は大文字にする

- 文字列に関して、必要な場合以外は基本 シングルクーテーションを使う '

- コード中の数字、文字列には気をつけよう。ほとんどの場合 hard-coded になっている

- pandas の DataFrame は 基本 sep='\t' で保存する事
  
   タプルを文字列として、入れる事ができるから

### モジュールのインポート

- import * は使用しない

- ```from skimage import io as skio```　にする

  理由は ioは他のモジュールもあるから混同を防ぐため。その他混同しやすい、サブモジュール、関数は別名をつけること 
  
  e.g.

  ```from skimage.segmentation import label as sklabel``` 

  ```from skimage import io as skio```

- import のやり方は開発者の裁量にまかせる事にする。ただし、相対インポートは可能なかぎり回避すること。また、あまりにも一般的な関数名 (all, any) で衝突のおそれがあるものはモジュールのインポートに留める事

```
  どちらでも良い

　from sklearn.filters import gaussian
  gaussian()
  ...

  import sklearn

  sklearn.filter.gaussian()
```

- import の順番

    基本モジュール

    pip, condaでインストールされたモジュール

    自分が書いたモジュール

### 明記されてない場合

その他 コーディングルールは以下のルールを参考にする

優先順位順

- PEP8 ただし、1行 80文字->120文字
    https://www.python.org/dev/peps/pep-0008/

- Google Coding Standard
    https://google.github.io/styleguide/pyguide.html

- The Hitchhiker’s Guide to Python 
    https://docs.python-guide.org/


### 開発環境 

 - PyCharm

 - jupyter-notebook

### 推奨モジュール
- パイプライン
[luigi](https://github.com/spotify/luigi)

### 推奨データフォーマット

HDF

CSV

画像
png

画像のjpeg保存は可能なかぎり避ける事（jpegが非可逆圧縮である為）、ディスク容量などの制限がある場合はこの限りではない。
