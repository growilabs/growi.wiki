# 概要

- オフィシャル オンプレミス **v1.6.2** から、crowi-plus オンプレミス **v2.x** への移行を想定
- MongoDB, Redis は既存のものをそのまま利用することを想定
- ElasticSearch サーバーはバージョンアップとプラグイン追加が必要となる


# node 実行環境の準備

- [README.md#dependencies](https://github.com/weseek/crowi-plus/blob/master/README.md#dependencies) を参考に、node.js, npm, yarn をセットアップする
  - node.js はそのままでOK
  - npm は `npm@4` をインストール
  - yarn は新規インストール

# ElasticSearch のバージョンアップ及びプラグイン追加

1. バージョン 5.1 以上にアップグレードする
1. 以下のプラグインをインストールする
    - [Japanese (kuromoji) Analysis plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/current/analysis-kuromoji.html)
        ```bash
        sudo bin/elasticsearch-plugin install analysis-kuromoji
        ```
    - [ICU Analysis Plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/current/analysis-icu.html)
        ```bash
        sudo bin/elasticsearch-plugin install analysis-icu
        ```

# 起動手順の変更

## Before

### 事前準備

```bash
# clone
git clone https://github.com/crowi/crowi.git
cd crowi
# install dependencies and build client
npm install
```

### 起動

```bash
PASSWORD_SEED=somesecretstring MONGO_URI=mongodb://username:password@localhost/crowi node app.js
```

## After

### 事前準備

```bash
# clone
git clone https://github.com/weseek/crowi-plus.git
cd crowi-plus
# install dependencies and build client
yarn
npm run build:prod
```

### 起動

```bash
PASSWORD_SEED=somesecretstring MONGO_URI=mongodb://username:password@localhost/crowi npn run server:prod
```
