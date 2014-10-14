We provide a list of categories per [app domain](https://github.com/zalando/shop-api-documentation/wiki/App-domain) with following informations:   
(please note, app domains can have different categrie structures because of legal reasons or language differeces)   

|field|description|values|
|---|---|---|
|**displayName**||
|**urlKey**||
|**parentUrlKey**|to build a category tree|
|**childUrlKeys**|to build a category tree|
|**sort_position**|to build a category tree|
|**suggestedFilter**|Not all [filter](https://github.com/zalando/shop-api-documentation/wiki/Filter) are useful with every category (e.g. _heel height_ filter for category _shirts_), therefore we have a list of _suggestedFilter_ per category.||
|**type**|categories with sports and premium assortment|default, sports, premium|
|**is_outlet**|categories that contains articles from last seasons|true, false, NULL|
|**is_hidden**|category is not shown online, all articles from that category are in the parent category|true, false|
|**targetGroup**|identify women,men or kids categories|women, men, kids|









