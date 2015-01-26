* [Overview](#overview)
* [API](#api)
 * [Search articles](#search-articles)
 * [Fulltext search](#fulltext-search)
 * [Sorting](#sorting)
 * [Get article details](#get-article-details)
* [Additional infos](#additional-infos)
 * [sku](#sku)
 * [color](#color)
 * [size](#size)

## Overview
The purpose of this operation is to peek one single article on a given [language-country](https://github.com/zalando/shop-api-documentation/wiki/Language) combination and present [detailed](#get-article-details) information about it. The [search](#search-articles) operation also returns information about articles but with less detail.

|key|description|
|---|---|
|**name**|human readable name of the article in the language (supplier name - article classification - specific color)|
|[**id**](#id)|the id represents the SKU (Stock Keeping Unit)|
|**modelId**|family of the article (without color information)|
|**name**|short description of the article:supplier name - product info - color|
|**shopUrl**|the URL key to access the article directly on the shop|
|[**color**](#color)|color of the article; can be the supplier color or if not availabe a generic color description|
|**available**|true: article is available; false: article is out of stock|
|**season**|season of the article|
|**seasonYear**|first selling year|
|**activationDate**|time stemp with first activation date in shop|
|**genders**|gender of the article (MALE + FEMALE or null means unisex)|
|**ageGroups**|the article has at least one ageGroup (BABY, CHILD, TEEN, ADULT)|
|[**brand**](https://github.com/zalando/shop-api-documentation/wiki/Brands)|the brand to which the article belongs|
|[**categoryKeys**](https://github.com/zalando/shop-api-documentation/wiki/Categories)|a collection with the URL key of each category related to the article|
|**attributes**|detailed description of the article|
|**units**|all available sizes of that article with: unit id, size, price info and availability|
|**media**|image materialof that article|


## API
[https://api.zalando.com/articles](https://api.zalando.com/articles)

### Search articles
```
GET /articles?{filters}
```
Use any number and combination of [`/filters`](https://github.com/zalando/shop-api-documentation/wiki/Filter#get-all-filters) to create the search query. The `pageSize` for article searches is limited to `200`.

**Example:** [`https://api.zalando.com/articles?brandFamily=nike&color=white&color=red&category=womens-shoes&page=1&pageSize=2`](https://api.zalando.com/articles?brandFamily=nike&color=white&color=red&category=womens-shoes&page=1&pageSize=2)

**Response**
```javascript
{
  "content" : [ {
    "sku" : "NI111A03O-A00",
    "name" : "SON OF FORCE - Trainers - white",
    "color" : "White",
    "sizes" : [ "7", "5.5", "8.5", "3", "2.5", "4", "5", "7.5", "8", "4.5", "6.5", "6", "3.5" ],
    "image" : {
      "detail" : "https://i3.ztat.net/detail_hd/NI/11/1A/03/OA/00/NI111A03O-A00@7.jpg",
      "thumbnail" : "https://i3.ztat.net/thumb_hd/NI/11/1A/03/OA/00/NI111A03O-A00@7.jpg"
    },
    "price" : {
      "currency" : "GBP",
      "value" : 50.00,
      "formatted" : "£50.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 50.00,
      "formatted" : "£50.00"
    },
    "brand" : "Nike Sportswear"
  }, {
    "sku" : "N1241A096-A11",
    "name" : "ZOOM STRUCTURE+ 17 - Stabilty running shoes - white",
    "color" : "White",
    "sizes" : [ "5.5", "4.5", "6", "6.5", "5", "7", "8.5", "7.5", "8", "3.5", "4" ],
    "image" : {
      "detail" : "https://i2.ztat.net/detail_hd/N1/24/1A/09/6A/11/N1241A096-A11@5.jpg",
      "thumbnail" : "https://i2.ztat.net/thumb_hd/N1/24/1A/09/6A/11/N1241A096-A11@5.jpg"
    },
    "price" : {
      "currency" : "GBP",
      "value" : 65.00,
      "formatted" : "£65.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 95.00,
      "formatted" : "£95.00"
    },
    "brand" : "Nike Performance"
  } ],
  "totalElements" : 95,
  "totalPages" : 48,
  "page" : 1,
  "size" : 2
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

### Fulltext search
```
GET /articles?fullText={search}
```
**Example:** [`https://api.zalando.com/articles/?fullText=blue shoe`](https://api.zalando.com/articles/?fullText=blue%20shoe)

**Response**
```javascript
{
  "sku": "AD112A0EZ-503",
  "name": "DRAGON - Trainers - blue",
  "color": "Blue",
  "sizes": ["6.5","7","7.5","8","8.5","9","9.5","10","10.5","11","11.5","12","12.5","13"],
  "image": {
   "detail": "https://secure-i5.ztat.net/detail_hd/AD/11/2A/0E/Z5/03/AD112A0EZ-503@1.1.jpg",
   "thumbnail": "https://secure-i5.ztat.net/thumb_hd/AD/11/2A/0E/Z5/03/AD112A0EZ-503@1.1.jpg"
  },
  "price": {
   "currency": "GBP",
   "value": 55,
   "formatted": "£55.00"
  },
  "originalPrice": {
   "currency": "GBP",
   "value": 55,
   "formatted": "£55.00"
  },
  "brand": "adidas Originals"
},
```

### Sorting
```
GET /articles?sort={sorting}
```

|sorting|description|
|---|---|
|popularity|sort by popularity (default)|
|activationDate|sort articles by their activation date|
|priceDesc|expensive articles comes first|
|priceAsc|cheaper articles comes first|
|sale|articles on sale comes first|

### Get article details
```
GET /articles/{sku}
```
**Example:** [`https://api.zalando.com/articles/N1241A0BM-A11`](https://api.zalando.com/articles/NI111A03O-A00)

**Response**
```javascript
{
  "id" : "N1241A0BM-A11",
  "modelId" : "N1241A0BM",
  "name" : "WMN NIKE DUAL FUSION RUN 3 MSL - Cushioned running shoes - white/hyper turquoise/action red",
  "shopUrl" : "http://www.zalando.co.uk/nike-performance-dual-fusion-run-3-msl-cushioned-running-shoes-white-n1241a0bm-a11.html",
  "color" : "White",
  "available" : true,
  "season" : "WINTER",
  "seasonYear" : "2014",
  "activationDate" : "2014-10-15T13:18:43+02:00",
  "genders" : [ "FEMALE" ],
  "ageGroups" : [ "ADULT" ],
  "brand" : {
    "key" : "N12",
    "name" : "Nike Performance",
    "logoUrl" : "https://secure-i1.ztat.net/brand/nike-performance.jpg",
    "brandFamily" : {
      "key" : "NIKE",
      "name" : "Nike",
      "shopUrl" : "https://www.zalando.co.uk/nike"
    },
    "shopUrl" : "https://www.zalando.co.uk/nike-performance"
  },
  "categoryKeys" : [ "catalog", "women", "womens-shoes", "sports-womens", "womens-sports-shoes", "womens-running-shoes", "womens-cushioned-running-shoes", "all", "shoes", "sports", "womens-shoes-sports-shoes" ],
  "attributes" : [ {
    "name" : "internal material",
    "values" : [ "textile" ]
  }, {
    "name" : "Fabric",
    "values" : [ "Mesh" ]
  }, {
    "name" : "correct fit",
    "values" : [ "sizes run small" ]
  }, {
    "name" : "Qualities",
    "values" : [ "breathable" ]
  }, {
    "name" : "Insoles",
    "values" : [ "removable", "contoured", "padded" ]
  }, {
    "name" : "Outsole",
    "values" : [ "abrasive resistant" ]
  }, {
    "name" : "Sport",
    "values" : [ "Running" ]
  }, {
    "name" : "upper material",
    "values" : [ "textile/synthetics" ]
  } ],
  "units" : [ {
    "id" : "N1241A0BM-A110110000",
    "size" : "8.5",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110075000",
    "size" : "5",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110085000",
    "size" : "6",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110100000",
    "size" : "7.5",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110095000",
    "size" : "7",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110090000",
    "size" : "6.5",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110080000",
    "size" : "5.5",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110065000",
    "size" : "4",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110070000",
    "size" : "4.5",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110105000",
    "size" : "8",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  }, {
    "id" : "N1241A0BM-A110060000",
    "size" : "3.5",
    "price" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 70.00,
      "formatted" : "£70.00"
    },
    "available" : true
  } ],
  "media" : {
    "images" : [ {
      "orderNumber" : 101,
      "type" : "UNSPECIFIED",
      "thumbnailHdUrl" : "https://secure-i5.ztat.net/thumb_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@108.jpg",
      "smallUrl" : "https://secure-i5.ztat.net/catalog/N1/24/1A/0B/MA/11/N1241A0BM-A11@108.jpg",
      "smallHdUrl" : "https://secure-i5.ztat.net/catalog_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@108.jpg",
      "mediumUrl" : "https://secure-i5.ztat.net/detail/N1/24/1A/0B/MA/11/N1241A0BM-A11@108.jpg",
      "mediumHdUrl" : "https://secure-i5.ztat.net/detail_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@108.jpg",
      "largeUrl" : "https://secure-i5.ztat.net/large/N1/24/1A/0B/MA/11/N1241A0BM-A11@108.jpg",
      "largeHdUrl" : "https://secure-i5.ztat.net/large_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@108.jpg"
    }, {
      "orderNumber" : 102,
      "type" : "UNSPECIFIED",
      "thumbnailHdUrl" : "https://secure-i6.ztat.net/thumb_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@109.jpg",
      "smallUrl" : "https://secure-i6.ztat.net/catalog/N1/24/1A/0B/MA/11/N1241A0BM-A11@109.jpg",
      "smallHdUrl" : "https://secure-i6.ztat.net/catalog_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@109.jpg",
      "mediumUrl" : "https://secure-i6.ztat.net/detail/N1/24/1A/0B/MA/11/N1241A0BM-A11@109.jpg",
      "mediumHdUrl" : "https://secure-i6.ztat.net/detail_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@109.jpg",
      "largeUrl" : "https://secure-i6.ztat.net/large/N1/24/1A/0B/MA/11/N1241A0BM-A11@109.jpg",
      "largeHdUrl" : "https://secure-i6.ztat.net/large_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@109.jpg"
    }, {
      "orderNumber" : 1,
      "type" : "NON_MODEL",
      "thumbnailHdUrl" : "https://secure-i2.ztat.net/thumb_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@9.jpg",
      "smallUrl" : "https://secure-i2.ztat.net/catalog/N1/24/1A/0B/MA/11/N1241A0BM-A11@9.jpg",
      "smallHdUrl" : "https://secure-i2.ztat.net/catalog_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@9.jpg",
      "mediumUrl" : "https://secure-i2.ztat.net/detail/N1/24/1A/0B/MA/11/N1241A0BM-A11@9.jpg",
      "mediumHdUrl" : "https://secure-i2.ztat.net/detail_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@9.jpg",
      "largeUrl" : "https://secure-i2.ztat.net/large/N1/24/1A/0B/MA/11/N1241A0BM-A11@9.jpg",
      "largeHdUrl" : "https://secure-i2.ztat.net/large_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@9.jpg"
    }, {
      "orderNumber" : 2,
      "type" : "NON_MODEL",
      "thumbnailHdUrl" : "https://secure-i3.ztat.net/thumb_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@8.jpg",
      "smallUrl" : "https://secure-i3.ztat.net/catalog/N1/24/1A/0B/MA/11/N1241A0BM-A11@8.jpg",
      "smallHdUrl" : "https://secure-i3.ztat.net/catalog_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@8.jpg",
      "mediumUrl" : "https://secure-i3.ztat.net/detail/N1/24/1A/0B/MA/11/N1241A0BM-A11@8.jpg",
      "mediumHdUrl" : "https://secure-i3.ztat.net/detail_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@8.jpg",
      "largeUrl" : "https://secure-i3.ztat.net/large/N1/24/1A/0B/MA/11/N1241A0BM-A11@8.jpg",
      "largeHdUrl" : "https://secure-i3.ztat.net/large_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@8.jpg"
    }, {
      "orderNumber" : 3,
      "type" : "NON_MODEL",
      "thumbnailHdUrl" : "https://secure-i3.ztat.net/thumb_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@11.jpg",
      "smallUrl" : "https://secure-i3.ztat.net/catalog/N1/24/1A/0B/MA/11/N1241A0BM-A11@11.jpg",
      "smallHdUrl" : "https://secure-i3.ztat.net/catalog_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@11.jpg",
      "mediumUrl" : "https://secure-i3.ztat.net/detail/N1/24/1A/0B/MA/11/N1241A0BM-A11@11.jpg",
      "mediumHdUrl" : "https://secure-i3.ztat.net/detail_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@11.jpg",
      "largeUrl" : "https://secure-i3.ztat.net/large/N1/24/1A/0B/MA/11/N1241A0BM-A11@11.jpg",
      "largeHdUrl" : "https://secure-i3.ztat.net/large_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@11.jpg"
    }, {
      "orderNumber" : 4,
      "type" : "NON_MODEL",
      "thumbnailHdUrl" : "https://secure-i2.ztat.net/thumb_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@10.jpg",
      "smallUrl" : "https://secure-i2.ztat.net/catalog/N1/24/1A/0B/MA/11/N1241A0BM-A11@10.jpg",
      "smallHdUrl" : "https://secure-i2.ztat.net/catalog_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@10.jpg",
      "mediumUrl" : "https://secure-i2.ztat.net/detail/N1/24/1A/0B/MA/11/N1241A0BM-A11@10.jpg",
      "mediumHdUrl" : "https://secure-i2.ztat.net/detail_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@10.jpg",
      "largeUrl" : "https://secure-i2.ztat.net/large/N1/24/1A/0B/MA/11/N1241A0BM-A11@10.jpg",
      "largeHdUrl" : "https://secure-i2.ztat.net/large_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@10.jpg"
    }, {
      "orderNumber" : 5,
      "type" : "NON_MODEL",
      "thumbnailHdUrl" : "https://secure-i2.ztat.net/thumb_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@12.jpg",
      "smallUrl" : "https://secure-i2.ztat.net/catalog/N1/24/1A/0B/MA/11/N1241A0BM-A11@12.jpg",
      "smallHdUrl" : "https://secure-i2.ztat.net/catalog_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@12.jpg",
      "mediumUrl" : "https://secure-i2.ztat.net/detail/N1/24/1A/0B/MA/11/N1241A0BM-A11@12.jpg",
      "mediumHdUrl" : "https://secure-i2.ztat.net/detail_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@12.jpg",
      "largeUrl" : "https://secure-i2.ztat.net/large/N1/24/1A/0B/MA/11/N1241A0BM-A11@12.jpg",
      "largeHdUrl" : "https://secure-i2.ztat.net/large_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@12.jpg"
    }, {
      "orderNumber" : 6,
      "type" : "NON_MODEL",
      "thumbnailHdUrl" : "https://secure-i6.ztat.net/thumb_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@7.jpg",
      "smallUrl" : "https://secure-i6.ztat.net/catalog/N1/24/1A/0B/MA/11/N1241A0BM-A11@7.jpg",
      "smallHdUrl" : "https://secure-i6.ztat.net/catalog_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@7.jpg",
      "mediumUrl" : "https://secure-i6.ztat.net/detail/N1/24/1A/0B/MA/11/N1241A0BM-A11@7.jpg",
      "mediumHdUrl" : "https://secure-i6.ztat.net/detail_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@7.jpg",
      "largeUrl" : "https://secure-i6.ztat.net/large/N1/24/1A/0B/MA/11/N1241A0BM-A11@7.jpg",
      "largeHdUrl" : "https://secure-i6.ztat.net/large_hd/N1/24/1A/0B/MA/11/N1241A0BM-A11@7.jpg"
    } ]
  }
}
```

## Additional infos
Some concepts related to articles must be explained in advance:

### sku
The Stock Keeping Unit (SKU) describes an article stored in one of our warehouses. Within our systems we use it to distinctly identify an article. A SKU is alphanumerical.

### attributes
The Attributes describe the article. The Article details operation brings those extra attributes, even though they can't be used on the Search operation.



### color
* we map the specific article color to one of our 18 color families, which you can filter
* black, brown, beige, grey, white, blue, petrol, turquoise, green, olive, yellow, orange, red, pink, purple, gold, silver, mulitcolored

### size
* every article has at least one size
* size translations are available for EU, FR, UK, US, IT (different sizing systems)
* e.g.: women shoes (EU: 39, FR: 39, UK: 5, US: 7.5, IT: 38), men shirts (EU: 41, FR:, UK: 16, US: L, IT: 50)