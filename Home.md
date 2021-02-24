# ローカル環境
* コンテナ起動
```docker-compose up -d --build```
* アクセス
「localhost:8080」ではなく、dockerのアドレスにアクセスする必要がある
* コンテナを閉じる
```docker-compose down```
* コンテナに入る
```exec winpty bash```
```docker-compose exec app bash```

## 参考
[Dockerでrunしたnginxにアクセスできない](https://qiita.com/koneko59/items/e83157094e2f745dfe6a)

# 環境
Elm 0.19.1 + Haskell 8.8.4 (servant) + Postgres 13.1

# 参考
[【超入門】20分でLaravel開発環境を爆速構築するDockerハンズオン](https://qiita.com/ucan-lab/items/56c9dc3cf2e6762672f4)
