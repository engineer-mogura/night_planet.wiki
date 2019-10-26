### 指定ディレクトリ、ファイル以外を削除する
ls | grep -v -E '「ここにfile or dir」 $' | xargs rm -r