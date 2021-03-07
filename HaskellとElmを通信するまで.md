# 2月28日
```chcp 65001```<br>
```stack build```<br>
```stack exec myproject-exe```<br>
<br>
```http://localhost:18080/test/all```に接続

## 参考
[Elm と Haskell で作る ToDo アプリ](https://matsubara0507.github.io/posts/2017-12-13-elm-and-haskell-for-elmer.html)<br>
[elm & servantでwebアプリ - その１．servant導入](https://qiita.com/niruneru/items/e85e7f22bc0192892466)<br>
[stack exec](https://docs.haskellstack.org/en/stable/GUIDE/#stack-exec)<br>
[【型レベルWeb DSL】 Servantの紹介](https://qiita.com/lotz/items/883b41fa79f060e59efa#%E5%8D%98%E7%B4%94%E3%81%AA%E4%BE%8B)<br>
[HaskellとElmでWeb開発環境を作る](https://www.leo-leo.uno/2019/06/02/886/)<br>
[Haskell Servant 入門 (Hello world)](https://qiita.com/algas/items/c76df85292e4e3fb83fd)<br>
[WindowsでHaskellを扱う時によく遭遇するエラーと対処法](https://haskell.jp/blog/posts/2017/windows-gotchas.html)<br>
[What might cause “commitAndReleaseBuffer: invalid argument (invalid character)” when using pandoc as a library?](https://stackoverflow.com/questions/63746826/what-might-cause-commitandreleasebuffer-invalid-argument-invalid-character)<br>

# 3月1日
参考のコードが同じ「Haskell＋Elm＋Docker」<br>
```stack exec```するときに引数を追加して、Haskell側で```staticPath <- head <$> getArgs```で引数を取得していそうなので真似る試み<br>
→HTMLを生成しているようにみえるのでやめた

## 参考
[DockerDemo](https://github.com/CarstenKoenig/DockerDemo)

# 3月4日
基本的にWarpで開発して、nginxは必要であればという感じらしいのでWarpで進める<br>

## 参考
[How to deploy Servant on a server?](https://github.com/haskell-servant/servant/issues/469)

# 3月7日
## 参考
[elm & servantでwebアプリ - その１．servant導入](https://qiita.com/niruneru/items/e85e7f22bc0192892466)<br>
[elm & servantでwebアプリ - その４．CSS・javascriptの読み込み](https://qiita.com/niruneru/items/880bc1a0649c92a158aa)<br>
[Elm と Haskell で作る ToDo アプリ](https://matsubara0507.github.io/posts/2017-12-13-elm-and-haskell-for-elmer.html)