DB data
======================================
あらかじめ Crowi と Crowi-plus のコンテナが起動していること
1. mongodump from Crowi
* crowi_mongo_1 はバックアップ対象の Crowi のコンテナ名に置き換える


    `# docker run --rm --link crowi_mongo_1 --network crowi_default --volume $(pwd):/backup mongo mongodump --host crowi_mongo_1 --db crowi --out /backup`

2. restore data from Crowi-plus
* crowiplus_mongo_1 はリストア対象の Crowi-plus のコンテナ名に置き換える

    `# docker run --rm --link crowiplus_mongo_1 --network crowiplus_default  --volume $(pwd):/backup mongo mongorestore -v --host crowiplus_mongo_1 --db crowi backup/crowi`

   restart Crowi-plus

uploads data　
======================================
1. backup uploads data from Crowi
* crowi_crowi_data および bakudankun/crowi はバックアップ対象の Crowi の Docker Volume 名および Docker image 名に置き換える


    `# docker run --rm -v crowi_crowi_data:/data -v $(pwd):/backup bakudankun/crowi cp -rp /data /backup`

2. restore uploads data from Crowi-plus
* crowiplus_crowi_dataおよび crowiplus_app はバックアップ対象の Crowi の Docker Volume 名および Docker image 名に置き換える

    `# docker run --rm -v crowiplus_crowi_data:/data -v $(pwd):/backup crowiplus_app cp -rp /backup/uploads /data/`
