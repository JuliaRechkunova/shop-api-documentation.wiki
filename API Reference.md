1. [Overview](#overview)
  1. [Country and language selection](#country-and-language-selection)
  2. [Pagination](#pagination)
2. [Resources](#resources)
  1. [Brands](#brands)
  2. [Categories](#categories)
  3. [Filters](#filters)
  4. [Articles](#articles)
  5. [Facets](#facets)

# Overview
This describes the resources that make up the official Zalando API.

All API access is over HTTPS, and accessed from the `api.zalando.com` domain. All data is sent and received as JSON.

## Country and language selection

## Pagination

Requests that return multiple items (except [`/filters`](#get-all-filters) and [`/facets`](#get-all-facets-for-a-search)) will be paginated to 20 items by default. You can specify further pages with the `page` parameter and set a custom page size with the `pageSize` parameter. Note that page numbering is 1-based and that omitting the `page` parameter will return the first page.

**Response**
```javascript
{
  "content": [],          // item objects of the requested resource
  "totalElements": 250,   // total number of found items
  "totalPages": 13,       // number of pages for the given pageSize
  "page": 1,              // current page number
  "size": 20              // number of items on the current page
}
```

# Resources
## Brands

### Get all brands
```
GET /brands
```
**Parameters**

|Name|Type| Description|
|---|---|---|
|name|string|Filters brands by its name or brand family name containing the given string (ignoring case)|

**Example:** [`https://api.zalando.com/brands?name=nike&page=1&pageSize=2`](https://api.zalando.com/brands?name=nike&page=1&pageSize=2)

**Response**
```javascript
{
  "content": [
  {
    "key": "NV3",
    "name": "Nike Vision",
    "logoUrl": null,
    "shopUrl": "https://www.zalando.co.uk/nike-vision"
  }, {
    "key": "N12",
    "name": "Nike Performance",
    "logoUrl": "https://static-img.zalando.de/brand/nike-performance.jpg",
    "shopUrl": "https://www.zalando.co.uk/nike-performance",
    "brandFamily": {
      "key": "NIKE",
      "name": "Nike",
      "shopUrl": "https://www.zalando.co.uk/nike"
    }
  }],
  "totalElements": 6,
  "totalPages": 3,
  "page": 1,
  "size": 2
}
```
***
### Get a single brand
```
GET /brands/{key}
```
**Example:** [`https://api.zalando.com/brands/N12`](https://api.zalando.com/brands/N12)

**Response**
```javascript
{
  "key": "N12",
  "name": "Nike Performance",
  "logoUrl": "https://static-img.zalando.de/brand/nike-performance.jpg",
  "shopUrl": "https://www.zalando.co.uk/nike-performance",
  "brandFamily": {
    "key": "NIKE",
    "name": "Nike",
    "shopUrl": "https://www.zalando.co.uk/nike"
  }
}
```
<br><br>
## Categories

### Get all categories
```
GET /categories
```
**Example:** [`https://api.zalando.com/categories?page=1&pageSize=2`](https://api.zalando.com/categories?page=1&pageSize=2)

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
  }, {
    "key": "women",
    "name": "Women",
    "parentKey": "catalog",
    "childKeys": ["womens-shoes", "womens-clothing", "sports-womens", "premium-womens"],
    "type": "default",
    "outlet": false,
    "hidden": false,
    "targetGroup": "WOMEN"
  }],
  "totalElements": 2263,
  "totalPages": 1132,
  "page": 1,
  "size": 2
}
```
Categories are returned as a unordered flat list. It should be easy to rebuild the tree structure using the `parentKey` and `childKeys`. For each country/language there is only one root category having no `parentKey`.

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
## Filters
### Get all filters
```
GET /filters
```
**Example:** [`https://api.zalando.com/filters`](https://api.zalando.com/filters)

**Response**
```javascript
[
  {
    "name": "ageGroup",
    "multiValue": true,
    "type": "enum",
    "values": [
      {
        "key": "babies",
        "displayName": "babies"
      },{
        "key": "kids",
        "displayName": "kids"
      },{
        "key": "teen",
        "displayName": "teen"
      },{
        "key": "adult",
        "displayName": "adult"
      }
    ]
  }, {
    "name": "brand",
    "multiValue": true,
    "type": "key",
    "values": []
  }
]
```
There are different types of filter:

|Type|Description|Example|
|---|---|---|
|`enum`|An `enum` filter will only accept values from the provided `values` list.|`ageGroup=adult`|
|`key`|Used for `brand`, `brandFamily` and `category` filter. The filter value is expected to be the key of a brand, brandFamily or category.|`brand=N12`<br>`brandFamily=nike`<br>`category=womens-shoes`|
|`range`|User for `price` filter. The filter value is expected to be in this format '[price from]-[price to]'. Currently only full integer prices are supported. Use `*` as a placeholder for open ended searches.|`price=10-30`<br>`price=*-100`<br>`price=25-*`|
|`string`|User for `size` and `length` filter. Depending on the category and searched articles these filters can have different values.|`size=xxl`<br>`size=43`<br>`length=36`|

If `multiValue` is `true` than this filter can be used more then once in a search request. 

***
### Get a single filter
```
GET /filters/{name}
```
**Example:** [`https://api.zalando.com/filters/ageGroup`](https://api.zalando.com/filters/ageGroup)

**Response**
```javascript
{
  "name": "ageGroup",
  "multiValue": true,
  "type": "enum",
  "values": [
    {
      "key": "babies",
      "displayName": "babies"
    },{
      "key": "kids",
      "displayName": "kids"
    },{
      "key": "teen",
      "displayName": "teen"
    },{
      "key": "adult",
      "displayName": "adult"
    }
  ]
}
```
<br><br>
## Articles
### Search articles
```
GET /articles?{filters}
```
Use any number and combination of [`/filters`](#get-all-filters) to create the search query. The `pageSize` for article searches is limited to `200`.

**Example:** [`https://api.zalando.com/articles?brandFamily=nike&color=white&color=red&category=womens-shoes&page=1&pageSize=2`](https://api.zalando.com/articles?brandFamily=nike&color=white&color=red&category=womens-shoes&page=1&pageSize=2)

**Response**
```javascript
{
}
```

If no articles are found the response status code is `200` and the body looks like this:
```javascript
{
  "content" : [ ],
  "totalElements" : 0,
  "totalPages" : 0,
  "page" : 1,
  "size" : 0
}
```

***
### Get article details
```
GET /articles/{sku}
```
**Example:** [`https://api.zalando.com/articles/N1241A0BM-A11`](https://api.zalando.com/articles/N1241A0BM-A11)

**Response**
```javascript
{
}
```
<br><br>
## Facets
### Get all facets for a search
```
GET /facets?{filters}
```
Use any number and combination of [`/filters`](#get-all-filters) to create the search query (like for [`/articles`](#search-articles) search). Facets don't support pagination.

**Example:** [`https://api.zalando.com/facets?brandFamily=nike&color=white&color=red&category=womens-shoes`](https://api.zalando.com/facets?brandFamily=nike&color=white&color=red&category=womens-shoes)

**Response**
```javascript
[
]
```
