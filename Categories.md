* [Overview](#overview)
* [API](#api)
 * [Get all categories](#get-all-categories)
 * [Get a single category](#get-a-single-category)


## Overview
Categories are the way articles are classified on the shop. The categories are organized in a tree structure where each category has another category as parent, except for the top level category.
   
One thing to notice about categories is that articles can relate to several categories at the same time. A certain shoe, for example, may be related to "Women" and "Shoes" at the same time. Another fact about categories and articles is that if an article relates to a certain category, then it is automatically related to all parent categories as well. If the hierarchy is 'Catalog' -> 'Women' -> 'Women shoes', an article related to 'Women shoes' is also related to 'Women' and 'Catalog' by default. A direct result of this policy is that the top level category relates to all articles available.One thing to notice about categories is that articles can relate to several categories at the same time.

We provide a list of categories per [language](https://github.com/zalando/shop-api-documentation/wiki/Language) with following informations:   
(please note, there can be different categrie structures because of legal reasons or language differeces)   

|key|description|
|---|---|---|
|**name**|human readable name of the category|
|**key**|the key of the category|
|**parentKey**|the key of the parent category of this item|
|**childKeys**|keys of subcategories of the category|
|**type**|categories with sports and premium assortment|
|**outlet**|categories that contains articles from last seasons|
|**hidden**|category is not shown online, all articles from that category are in the parent category|
|**targetGroup**|identify WOMEN, MEN or KIDS categories|
|**suggestedFilters**|list of suggested [filters](https://github.com/zalando/shop-api-documentation/wiki/Filter) for each category|

## API
[https://api.zalando.com/categories](https://api.zalando.com/categories)

### Get all categories
```
GET /categories
```

**Parameters**

|Name|Type| Multi Value|Description|
|---|---|---|---|
|name|string|Yes|Filters categories by its name containing the given string (ignoring case)|
|key|string|Yes|Filters categories by its key exact matching the given string (ignore case)|
|parentKey|string|Yes|Filters categories by its parentKey exact matching the given string (ignore case)|
|childKey|string|Yes|Filters categories by its childKey containing the given string (ignore case)|
|type|string|No|Filters categories by its type containing the given string (ignoring case)|
|outlet|boolean|No|Filters outlet categories|
|hidden|boolean|No|Filters hidden categories|
|targetGroup|enum|No|Filters categories matching the given tragetGroup (all, women, men, kids)|
|suggestedFilter|string|Yes|Filters categories by its suggestedFilter containing the given string (ignoring case)|

**Example:** [`https://api.zalando.com/categories?name=shoes&type=sports&outlet=true&hidden=false&targetGroup=kids&page=1&pageSize=20`](https://api.zalando.com/categories?name=shoes&type=sports&outlet=true&hidden=false&targetGroup=kids&page=1&pageSize=20)

**Response**
```javascript
{
  "content": [
  {
    "key": "catalog",
    "name": "Catalog",
    "childKeys": ["all", "women", "men", "kids", "home"],
    "type": "default",
    "outlet": false,
    "hidden": false,
    "targetGroup": "ALL"
    "suggestedFilters" : [ "category", "brand", "brandfamily", "color", "price", "sale", "activationDate" ]
  }, {
    "key": "women",
    "name": "Women",
    "parentKey": "catalog",
    "childKeys": ["womens-shoes", "womens-clothing", "sports-womens", "premium-womens"],
    "type": "default",
    "outlet": false,
    "hidden": false,
    "targetGroup": "WOMEN"
    "suggestedFilters" : [ "category", "brand", "brandfamily", "color", "price", "sale", "upperMaterial", "season", "activationDate" ]
  }],
  "totalElements": 2263,
  "totalPages": 1132,
  "page": 1,
  "size": 2
}
```
Categories are returned as a unordered flat list. It should be easy to rebuild the tree structure using the `parentKey` and `childKeys`. For each country/language there is only one root category having no `parentKey`. 
### Get the root category
In order to get the root category:
```
GET /domains
```
**Example:** [`https://api.zalando.com/domains`](https://api.zalando.com/domains)

**Response**
```javascript
{
  "languageCode" : "en",
  "countryCode" : "GB",
  "currencyCode" : "GBP",
  "taxRate" : 0.2,
  "rootCategoryKey" : "catalog",
  "shopUrl" : "www.zalando.co.uk"
}
```
***
### Get a single category
```
GET /categories/{key}
```
**Example:** [`https://api.zalando.com/categories/women`](https://api.zalando.com/categories/women)

**Response**
```javascript
{
  "key": "women",
  "name": "Women",
  "parentKey": "catalog",
  "childKeys": ["womens-shoes", "womens-clothing", "sports-womens", "premium-womens"],
  "type": "default",
  "outlet": false,
  "hidden": false,
  "targetGroup": "WOMEN"
}
```
Its not possible nor necessary to get a child category by creating a key chain with all its parent keys in the get url.
<br><br>
