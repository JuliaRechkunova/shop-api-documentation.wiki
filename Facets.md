* [Overview](#overview)
* [API](#api)
 * [Get all facets for a search](#get-all-facets-for-a-search)


## Overview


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
[
]
```