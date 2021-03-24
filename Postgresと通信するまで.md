# 3月9日
Warpのwebサーバとは別にDBサーバが必要なのでdockerを戻した

## 参考
[servant+persistentを利用する](https://qiita.com/jabaraster/items/e8ebbe6d25b535947aba)<br>
[Haskell Servant 入門 (Database)](https://qiita.com/algas/items/5a6e570028d95b5dac1b)

# 3月16日
* ビルド時にエラー<br>
cabelファイルのlibraryに記載のファイルを変更<br>
依存関係を変更<br>

* ```stack build``` 時のpostgresを入れるときに ```the program 'pg_config' is required but it could not be found```<br>
依存関係が足りていない？<br>
cabelファイルを参照しているはずでparsistantの依存関係は入っているはずなので別原因かもしれない

## 参考
https://github.com/jabaraster/servant-persistent-sample/blob/7b9a086fc8cbd2742bed7758fd5618a1fe2252e9/servant-sample.cabal<br>
[【Haskell】Persistentをstack installするときに発生するエラー対処。>=0.9.0 is required but it could not be found.](https://qiita.com/moriwm77/items/aebda67739d8651ae21f)

# 3月17日
```libpq.dll``` というものを入れれば進めそう<br>
https://hackage.haskell.org/package/postgresql-libpq

## 参考
[Haskell and postgresql - build error “The program pg_config is required but it could not be found.”](https://stackoverflow.com/questions/59424560/haskell-and-postgresql-build-error-the-program-pg-config-is-required-but-it-c)<br>
[Windowsで Haskellの persistent-postgresqlモジュールをインストールする方法](https://horiuchi.hateblo.jp/entry/20130108/1357630316)

# 3月18日
```pg_config``` がないというエラーはなくなった<br>
```Missing (or bad) C library: libpq``` というエラーがでる<br>
存在はしているので、ファイルが違う？<br>
64bitを入れてみて動く確認

# 3月22日
```libpq``` のみ64bitにしたら動いた<br>
hファイルがないと言われたので、Postgresの中にあるincludeを全てコピーした<br>
次に ```<command line>: addDLL: ～\stack\～\mingw\lib``` というエラーが出ている<br>
分からないのでyesodでするかという気持ちになっている [YesodでpostgreSQLを使う Haskell stack](http://blog.livedoor.jp/rtabaladi_58/archives/58083990.html)

## 参考
[Can't find the 'libpq-fe.h header when trying to install pg gem](https://stackoverflow.com/questions/6040583/cant-find-the-libpq-fe-h-header-when-trying-to-install-pg-gem)<br>
[How to install libpq-dev package for windows](https://stackoverflow.com/questions/38341725/how-to-install-libpq-dev-package-for-windows)<br>
[Native dependencies on Windows with stack](https://discourse.haskell.org/t/native-dependencies-on-windows-with-stack/1028)<br>
["can't load .so/.DLL" error with Symbol not found while installing optparse-applicative-0.13.2.0 dependency on mac via Stack for Hakyll stack install hakyll #3559](https://github.com/commercialhaskell/stack/issues/3559)

# 3月24日
libを指定してみたが、エラー変わらず

## 参考
[Haskell Stack Persistent error, cannot find -llibpq](https://stackoverflow.com/questions/61988260/haskell-stack-persistent-error-cannot-find-llibpq)
