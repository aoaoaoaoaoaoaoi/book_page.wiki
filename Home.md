# ローカル環境
* コンテナ起動<br>
```docker-compose up -d --build```<br>
* アクセス<br>
「localhost:8080」ではなく、dockerのアドレスにアクセスする必要がある<br>
* コンテナを閉じる<br>
```docker-compose down```<br>
* コンテナに入る<br>
```exec winpty bash```<br>
```docker-compose exec app bash```<br>

## 参考
[Dockerでrunしたnginxにアクセスできない](https://qiita.com/koneko59/items/e83157094e2f745dfe6a)

# 環境
Elm 0.19.1 + Haskell 8.8.4 (servant) + Postgres 13.1

# 参考
[【超入門】20分でLaravel開発環境を爆速構築するDockerハンズオン](https://qiita.com/ucan-lab/items/56c9dc3cf2e6762672f4)
