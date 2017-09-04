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
export PASSWORD_SEED=somesecretstring
export MONGO_URI=mongodb://MONGO_HOST:MONGO_PORT/crowi
export REDIS_URL=redis://REDIS_HOST:REDIS_PORT/crowi
export ELASTICSEARCH_URI=http://ELASTICSEARCH_HOST:ELASTICSEARCH_PORT/crowi
node app.js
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
export PASSWORD_SEED=somesecretstring                                        # 変更無し
export MONGO_URI=mongodb://MONGO_HOST:MONGO_PORT/crowi                       # 変更無し
export REDIS_URL=redis://REDIS_HOST:REDIS_PORT/crowi                         # 変更無し
export ELASTICSEARCH_URI=http://ELASTICSEARCH_HOST:ELASTICSEARCH_PORT/crowi  # 変更無し
npm run server:prod
```
