## オンプレミス環境からの移行

(TBD)

## [bakudankun/crowi](https://github.com/crowi/docker-crowi) から [weseek/crowi-plus-docker-compose](https://github.com/weseek/crowi-plus-docker-compose) への移行

### DB のデータ移行

1. Crowi と crowi-plus のコンテナを起動しておく
1. Crowi から mongodump を使い DB のデータのバックアップを取る
    * crowi_mongo_1 はバックアップ対象の Crowi のコンテナ名に置き換える

    ```bash
    # docker run -it --rm --link crowi_mongo_1 --network crowi_default --volume $(pwd):/backup mongo bash
    # mongodump --host crowi_mongo_1 --db crowi --out /backup
    ```

2. Crowi-plus へバックアップデータのリストアをする
    * crowiplus_mongo_1 はリストア対象の Crowi-plus のコンテナ名に置き換える

    ```bash
    # docker run -it --rm --link crowiplus_mongo_1 --network crowiplus_default  --volume $(pwd):/backup mongo bash
    # mongorestore -v --host crowiplus_mongo_1 --db crowi backup/crowi
    ```

3. crowi-plus を再起動する

### アップロードファイルのデータ移行

bakudankun/crowi はデフォルトでアップロードファイルの取り扱いが `FILE_UPLOAD=local` になっている  
同様の環境で動かすには、データを移した上で crowi-plus 側の起動時の環境変数に `FILE_UPLOAD=local` を入れる

1. Crowi から uploads のバックアップを取る
    * crowi_crowi_data および bakudankun/crowi はバックアップ対象の Crowi の Docker Volume 名および Docker image 名に置き換える

    ```bash
    docker run --rm -v crowi_crowi_data:/data -v $(pwd):/backup bakudankun/crowi cp -rp /data /backup
    ```

2. Crowi-plus へバックアップデータのリストアをする
    * crowiplus_crowi_dataおよび crowiplus_app はバックアップ対象の Crowi の Docker Volume 名および Docker image 名に置き換える

    ```bash
    docker run --rm -v crowiplus_crowi_data:/data -v $(pwd):/backup crowiplus_app cp -rp /backup/uploads /data/
    ```
