* List activities in a json activity list files

`jq '.activityList[] | .activityId' last_modern_search_80.json`

* List activities by type and id

`jq '.activityList[] | .activityId,.activityType.typeKey' last_modern_search_80.json`

* Details of one activity

`jq '.activityList[] | select( .activityId == 3988198123 )' last_modern_search_80.json`

