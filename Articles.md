* [Overview](#overview)
* [API](#api)
 * [Search articles](#search-articles)
 * [Fulltext search for articles](#fulltext-search-for-articles)
 * [Sorting articles](#sorting-articles)
 * [Get article information](#get-article-information)
* [Additional infos](#additional-infos)
 * [id](#id)
 * [color](#color)
 * [size](#size)

## Overview
The purpose of this operation is to peek one single article on a given [language-country](https://github.com/zalando/shop-api-documentation/wiki/Language) combination and present [detailed](#get-article-information) information about it. The [search](#search-articles) operation also returns information about articles but with less detail.

[https://api.zalando.com/articles](https://api.zalando.com/articles)  
[https://api.zalando.com/articles/{articleId}](https://api.zalando.com/articles/{articleId})  
[https://api.zalando.com/articles/{articleId}/media](https://api.zalando.com/articles/{articleId}/media)  
[https://api.zalando.com/articles/{articleId}/units](https://api.zalando.com/articles/{articleId}/units)  
[https://api.zalando.com/articles/{articleId}/units/{unitId}](https://api.zalando.com/articles/{articleId}/units/{unitId})  

For more informations to reviews go to [article reviews](https://github.com/zalando/shop-api-documentation/wiki/Article-reviews)  
[https://api.zalando.com/articles/{articleId}/reviews](https://api.zalando.com/articles/{articleId}/reviews)  
[https://api.zalando.com/articles/{articleId}/reviews-summary](https://api.zalando.com/articles/{articleId}/reviews-summary)  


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
    "id" : "NI441A00O-A11",
    "modelId" : "NI441A00O",
    "name" : "LUNAR EMPRESS - Golf shoes - white/dark grey/pure platinum",
    "shopUrl" : "http://www.zalando.co.uk/nike-golf-lunar-empress-golf-shoes-white-ni441a00o-a11.html",
    "color" : "White",
    "available" : true,
    "season" : "SUMMER",
    "seasonYear" : "2015",
    "activationDate" : "2014-02-28T11:29:41+01:00",
    "genders" : [ "FEMALE" ],
    "ageGroups" : [ "ADULT" ],
    "brand" : {
      "key" : "NI4",
      "name" : "Nike Golf",
      "logoUrl" : "https://secure-i4.ztat.net/brand/nike-golf.jpg",
      "brandFamily" : {
        "key" : "NIKE",
        "name" : "Nike",
        "shopUrl" : "https://www.zalando.co.uk/nike"
      },
      "shopUrl" : "https://www.zalando.co.uk/nike-golf"
    },
    "categoryKeys" : [ "catalog", "women", "womens-shoes", "sports-womens", "womens-sports-shoes", "womens-golf-shoes", "all", "shoes", "sports", "womens-shoes-sports-shoes" ],
    "attributes" : [ {
...
 }, {
    "id" : "NI111A061-A11",
    "modelId" : "NI111A061",
    "name" : "ROSHERUN - Trainers - hot lava/white",
    "shopUrl" : "http://www.zalando.co.uk/nike-sportswear-roshe-run-trainers-white-ni111a061-a11.html",
    "color" : "White",
    "available" : true,
    "season" : "SUMMER",
    "seasonYear" : "2015",
    "activationDate" : "2015-01-24T15:30:25+01:00",
...
      }, {
        "orderNumber" : 6,
        "type" : "NON_MODEL",
        "thumbnailHdUrl" : "https://secure-i4.ztat.net/thumb_hd/NI/11/1A/06/1A/11/NI111A061-A11@7.jpg",
        "smallUrl" : "https://secure-i4.ztat.net/catalog/NI/11/1A/06/1A/11/NI111A061-A11@7.jpg",
        "smallHdUrl" : "https://secure-i4.ztat.net/catalog_hd/NI/11/1A/06/1A/11/NI111A061-A11@7.jpg",
        "mediumUrl" : "https://secure-i4.ztat.net/detail/NI/11/1A/06/1A/11/NI111A061-A11@7.jpg",
        "mediumHdUrl" : "https://secure-i4.ztat.net/detail_hd/NI/11/1A/06/1A/11/NI111A061-A11@7.jpg",
        "largeUrl" : "https://secure-i4.ztat.net/large/NI/11/1A/06/1A/11/NI111A061-A11@7.jpg",
        "largeHdUrl" : "https://secure-i4.ztat.net/large_hd/NI/11/1A/06/1A/11/NI111A061-A11@7.jpg"
      } ]
    }
  } ],
  "totalElements" : 89,
  "totalPages" : 45,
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

### Fulltext search for articles
```
GET /articles?fullText={search}
```
**Example:** [`https://api.zalando.com/articles/?fullText=blue shoe`](https://api.zalando.com/articles/?fullText=blue%20shoe)

**Response**
```javascript
{
  "content" : [ {
    "id" : "FT312A006-K11",
    "modelId" : "FT312A006",
    "name" : "COMMANDO - Casual lace-ups - blue hawaii",
    "shopUrl" : "http://www.zalando.co.uk/f-troupe-commando-casual-lace-ups-blue-ft312a006-k11.html",
    "color" : "White",
    "available" : true,
    "season" : "SUMMER",
    "seasonYear" : "2014",
    "activationDate" : "2014-03-28T07:00:33+01:00",
    "genders" : [ "MALE" ],
    "ageGroups" : [ "ADULT" ],
    "brand" : {
      "key" : "FT3",
      "name" : "F-Troupe",
      "logoUrl" : "https://secure-i2.ztat.net/brand/f-troupe.jpg",
      "shopUrl" : "https://www.zalando.co.uk/f-troupe"
    },
    "categoryKeys" : [ "catalog", "men", "mens-sale", "mens-shoes-sale", "mens-boots-sale", "all", "sale", "mens-shoes-lace-up-boots-sale", "mens-shoes-flat-shoes-sale", "mens-shoes-sporty-lace-ups-sale" ],
    "attributes" : [ {
...

```

### Sorting articles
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

### Get article information
```
GET /articles/{articleId}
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

### id
The article id is the Stock Keeping Unit (SKU) which describes an article stored in one of our warehouses. Within our systems we use it to distinctly identify an article. An article id is alphanumerical.

### attributes
The Attributes describe the article. The Article details operation brings those extra attributes, even though they can't be used on the Search operation.

### color
* we map the specific article color to one of our 18 color families, which you can filter
* black, brown, beige, grey, white, blue, petrol, turquoise, green, olive, yellow, orange, red, pink, purple, gold, silver, mulitcolored

### size
* every article has at least one size
* size translations are available for EU, FR, UK, US, IT (different sizing systems)
* e.g.: women shoes (EU: 39, FR: 39, UK: 5, US: 7.5, IT: 38), men shirts (EU: 41, FR:, UK: 16, US: L, IT: 50)