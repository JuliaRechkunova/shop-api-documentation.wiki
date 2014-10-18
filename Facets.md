* [Overview](#overview)
* [API](#api)
 * [Get all facets for a search](#get-all-facets-for-a-search)

## Overview
With facets you can select articles by using filter.

## API
[https://api.zalando.com/facets](https://api.zalando.com/facets)

### Get all facets for a search
```
GET /facets?{filters}
```
Use any number and combination of [`/filters`](https://github.com/zalando/shop-api-documentation/wiki/Filter/#get-all-filters) to create the search query (like for [`/articles`](https://github.com/zalando/shop-api-documentation/wiki/Articles/#search-articles) search). Facets don't support pagination.

**Example:** [`https://api.zalando.com/facets?brandFamily=nike&color=white&color=red&category=womens-shoes`](https://api.zalando.com/facets?brandFamily=nike&color=white&color=red&category=womens-shoes)

**Response**
```javascript
[ {
  "filter" : "category",
  "facets" : [ {
    "key" : "childrens-sports-shoes",
    "displayName" : "Sports Shoes",
    "count" : 2080
  }, {
    "key" : "childrens-outdoor-shoes",
    "displayName" : "Outdoor Shoes",
    "count" : 273
  }, {
    "key" : "kids-shoes-sandals-flip-flops",
    "displayName" : "Sandals & Flip Flops",
    "count" : 1365
  } ]
}, {
  "filter" : "gender",
  "facets" : [ {
    "key" : "female",
    "displayName" : "female",
    "count" : 190247
  }, {
    "key" : "male",
    "displayName" : "male",
    "count" : 117211
  } ]
}, {
  "filter" : "season",
  "facets" : [ {
    "key" : "allSeason",
    "displayName" : "allSeason",
    "count" : 17844
  }, {
    "key" : "summer",
    "displayName" : "summer",
    "count" : 155667
  }, {
    "key" : "winter",
    "displayName" : "winter",
    "count" : 116763
  } ]
} ]
```