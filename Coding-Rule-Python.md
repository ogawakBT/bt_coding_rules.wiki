個別プロジェクトのルールが優先します

### Zen of Python

- Zen of Python に従うこと https://www.python.org/dev/peps/pep-0020/

### ディレクトリ構成

- モジュール化を考え必ずサブディレクトリを作成すること。サブディレクトリ名は英語の小文字（数字は含まない）とアンダースコアのみにすること

### コーディングルール

- pythonは原則 3系を使用。 3.6以降を推奨（2020.Jan）

- requirements.txt をつける事 

- import * は使用しない

- 実行用スクリプトには ```if __name__ == '__main__': ``` を使用する

- コードのコメントは必要最小限にする

- 関数外で定義されている変数名は大文字にする

- 文字列に関して、必要な場合以外は基本 シングルクーテーションを使う '

- コード中の数字、文字列には気をつけよう。ほとんどの場合 hard-coded になっている

その他 コーディングルールは以下のルールを参考にする

優先順位順

- PEP8 ただし、1行 80文字->120文字
    https://www.python.org/dev/peps/pep-0008/

- Google Coding Standard
    https://google.github.io/styleguide/pyguide.html

### 使用 IDE 
 PyCharmを使用する事

### 推奨モジュール
- パイプライン
[luigi](https://github.com/spotify/luigi)