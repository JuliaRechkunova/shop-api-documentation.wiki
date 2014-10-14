We provide a list of categories per [language](https://github.com/zalando/shop-api-documentation/wiki/Language) with following informations:   
(please note, there can be different categrie structures because of legal reasons or language differeces)   

|field|description|values|
|---|---|---|
|**displayName**|name of the category|
|**urlKey**|url of the category|
|**parentUrlKey**|to build a category tree|urlKey|
|**childUrlKeys**|subcategories to build a category tree|urlKey|
|**suggestedFilter**|Not all [filter](https://github.com/zalando/shop-api-documentation/wiki/Filter) are useful with every category (e.g. _heel height_ filter for category _shirts_), therefore we have a list of _suggestedFilter_ per category.||
|**type**|categories with sports and premium assortment|default, sports, premium|
|**is_outlet**|categories that contains articles from last seasons|true, false, null|
|**is_hidden**|category is not shown online, all articles from that category are in the parent category|true, false|
|**targetGroup**|identify women,men or kids categories|WOMEN, MEN, KIDS|

### API: [categories](https://api.zalando.com/categories)







