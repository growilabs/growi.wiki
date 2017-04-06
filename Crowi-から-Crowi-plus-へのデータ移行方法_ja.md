DB のデータ移行
======================================
あらかじめ Crowi と Crowi-plus のコンテナが起動していること
1. Crowi から mongodump を使い DB のデータのバックアップを取る
* crowi_mongo_1 はバックアップ対象の Crowi のコンテナ名に置き換える


    `# docker run --rm --link crowi_mongo_1 --network crowi_default --volume $(pwd):/backup mongo mongodump --host crowi_mongo_1 --db crowi --out /backup`

2. Crowi-plus へバックアップデータのリストアをする
* crowiplus_mongo_1 はリストア対象の Crowi-plus のコンテナ名に置き換える

    `# docker run --rm --link crowiplus_mongo_1 --network crowiplus_default  --volume $(pwd):/backup mongo mongorestore -v --host crowiplus_mongo_1 --db crowi backup/crowi`

3. Crowi-plus を再起動する

uploads フォルダのデータ移行　
======================================
1. Crowi から uploads のデータのバックアップを取る
* crowi_crowi_data および bakudankun/crowi はバックアップ対象の Crowi の Docker Volume 名および Docker image 名に置き換える


    `# docker run --rm -v crowi_crowi_data:/data -v $(pwd):/backup bakudankun/crowi cp -rp /data /backup`

2. Crowi-plus へバックアップデータのリストアをする
* crowiplus_crowi_dataおよび crowiplus_app はバックアップ対象の Crowi の Docker Volume 名および Docker image 名に置き換える

    `# docker run --rm -v crowiplus_crowi_data:/data -v $(pwd):/backup crowiplus_app cp -rp /backup/uploads /data/`
