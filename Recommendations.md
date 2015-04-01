* [Overview](#overview)
* [Recommendations](#recommendations)

## Overview
We provide as recommendation a list of similar items to the requested articleId

## Recommendations

[https://api.zalando.com/recommendations/{articleIds}](https://api.zalando.com/recommendations/{articleIds})

|key|description|
|---|---|
|**id**|the id represents the SKU (Stock Keeping Unit)|
|**modelId**|family of the article (without color information)|
|**name**|short description of the article:supplier name - product info - color|
|**shopUrl**|the URL key to access the article directly on the shop|
|[**media**](https://github.com/zalando/shop-api-documentation/wiki/Articles#media)|first image with infos of that article|
