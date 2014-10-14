Categories are the way articles are classified on the shop. The categories are organized in a tree structure where each category has another category as parent, except for the top level category.
   
One thing to notice about categories is that articles can relate to several categories at the same time. A certain shoe, for example, may be related to "Women" and "Shoes" at the same time. Another fact about categories and articles is that if an article relates to a certain category, then it is automatically related to all parent categories as well. If the hierarchy is 'Catalog' -> 'Women' -> 'Women shoes', an article related to 'Women shoes' is also related to 'Women' and 'Catalog' by default. A direct result of this policy is that the top level category relates to all articles available.One thing to notice about categories is that articles can relate to several categories at the same time.

We provide a list of categories per [language](https://github.com/zalando/shop-api-documentation/wiki/Language) with following informations:   
(please note, there can be different categrie structures because of legal reasons or language differeces)   

|operation template|description|values|
|---|---|---|
|**displayName**|human readable name of the category|
|**urlKey**|the URL key of the category|
|**parentUrlKey**|the URL key of the parent category of this iteme|urlKey|
|**childUrlKeys**|subcategories of the category|urlKey|
|**suggestedFilter**|Not all [filter](https://github.com/zalando/shop-api-documentation/wiki/Filter) are useful with every category (e.g. _heel height_ filter for category _shirts_), therefore we have a list of _suggestedFilter_ per category.||
|**type**|categories with sports and premium assortment|default, sports, premium|
|**is_outlet**|categories that contains articles from last seasons|true, false, null|
|**is_hidden**|category is not shown online, all articles from that category are in the parent category|true, false|
|**targetGroup**|identify women,men or kids categories|WOMEN, MEN, KIDS|

### API: [categories](https://api.zalando.com/categories)







