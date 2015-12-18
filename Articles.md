* [Overview](#overview)
* [API](#api)
 * [Get article information](#get-article-information)
 * [Search articles](#search-articles)
 * [Batch query for articles or units](#batch-query-for-articles-or-units)
 * [Fulltext search for articles](#fulltext-search-for-articles)
 * [Sorting articles](#sorting-articles)
 * [Customise Response](#customise-response)
* [Additional infos](#additional-infos)
 * [id](#id)
 * [attributes](#attributes)
 * [units](#units)
 * [media](#media)
 * [size](#size)
 * [color](#color)

## Overview
The purpose of this operation is to peek one single article on a given [language-country](https://github.com/zalando/shop-api-documentation/wiki/Domain) combination and 
present [detailed](#get-article-information) information about it. The [search](#search-articles) operation returns the same detailed information for all found articles.

[https://api.zalando.com/articles](https://api.zalando.com/articles)  
[https://api.zalando.com/articles/{articleId}](https://api.zalando.com/articles/{articleId})  
[https://api.zalando.com/articles/{articleId}/media](https://api.zalando.com/articles/{articleId}/media)  
[https://api.zalando.com/articles/{articleId}/units](https://api.zalando.com/articles/{articleId}/units)  
[https://api.zalando.com/articles/{articleId}/units/{unitId}](https://api.zalando.com/articles/{articleId}/units/{unitId})  

For more informations to reviews go to [article reviews](https://github.com/zalando/shop-api-documentation/wiki/Article-reviews)  
[https://api.zalando.com/articles/{articleId}/reviews](https://api.zalando.com/articles/{articleId}/reviews)  
[https://api.zalando.com/articles/{articleId}/reviews-summary](https://api.zalando.com/articles/{articleId}/reviews-summary)  


## API

[https://api.zalando.com/articles](https://api.zalando.com/articles) 

This operation gives all articles with detailed information:

|key|description|
|---|---|
|[**id**](#id)|the id represents the SKU (Stock Keeping Unit)|
|**modelId**|family of the article (without color information)|
|**name**|short description of the article:supplier name - product info - color|
|**shopUrl**|the URL key to access the article directly on the shop|
|**color**|color of the article; can be the supplier color or if not availabe a generic color description|
|**available**|true: article is available; false: article is out of stock|
|**season**|season of the article|
|**seasonYear**|first selling year|
|**activationDate**|timestamp with first activation date|
|**genders**|gender of the article (MALE + FEMALE or null means unisex)|
|**ageGroups**|the article has at least one ageGroup (BABY, CHILD, TEEN, ADULT)|
|[**brand**](https://github.com/zalando/shop-api-documentation/wiki/Brands)|the brand to which the article belongs|
|[**categoryKeys**](https://github.com/zalando/shop-api-documentation/wiki/Categories)|a collection with the URL key of each category related to the article|
|[**attributes**](#attributes)|detailed description of the article|
|**additionalInfos**|list of strings with additional descriptions of the article|
|[**units**](#units)|all available sizes of that article with: unit id, [size](#size), price info and availability|
|[**media**](#media)|image material of that article|



### Get article information
```
GET /articles/{articleId}
```
**Example:** [`https://api.zalando.com/articles/AN621C0S5-K11`](https://api.zalando.com/articles/AN621C0S5-K11)

**Response**
```javascript
{
  "id" : "AN621C0S5-K11",
  "modelId" : "AN621C0S5",
  "name" : "Summer dress - blue/white",
  "shopUrl" : "https://www.zalando.co.uk/anna-field-summer-dress-blue-white-an621c0s5-k11.html",
  "color" : "Blue",
  "available" : true,
  "season" : "SUMMER",
  "seasonYear" : "2015",
  "activationDate" : "2015-04-30T16:52:52+02:00",
  "additionalInfos" : [ ],
  "genders" : [ "FEMALE" ],
  "ageGroups" : [ "ADULT" ],
  "brand" : {
    "key" : "AN6",
    "name" : "Anna Field",
    "logoUrl" : "https://i6.ztat.net/brand/anna-field.jpg",
    "shopUrl" : "https://www.zalando.co.uk/anna-field"
  },
  "categoryKeys" : [ "catalog", "women", "womens-clothing", "womens-clothing-dresses", "summer-dresses", "all", "clothing" ],
  "attributes" : [ {
    "name" : "Neckline",
    "values" : [ "Crew neck" ]
  }, {
    "name" : "Fit",
    "values" : [ "Waisted" ]
  } ],
  "units" : [ {
    "id" : "AN621C0S5-K110420000",
    "size" : "16",
    "price" : {
      "currency" : "GBP",
      "value" : 21.00,
      "formatted" : "£21.00"
    },
    "originalPrice" : {
      "currency" : "GBP",
      "value" : 21.00,
      "formatted" : "£21.00"
    },
    "available" : true,
    "stock" : 3
  } ],
  "media" : {
    "images" : [ {
      "orderNumber" : 1,
      "type" : "NON_MODEL",
      "thumbnailHdUrl" : "https://i2.ztat.net/thumb_hd/AN/62/1C/0S/5K/11/AN621C0S5-K11@16.jpg",
      "smallUrl" : "https://i2.ztat.net/catalog/AN/62/1C/0S/5K/11/AN621C0S5-K11@16.jpg",
      "smallHdUrl" : "https://i2.ztat.net/catalog_hd/AN/62/1C/0S/5K/11/AN621C0S5-K11@16.jpg",
      "mediumUrl" : "https://i2.ztat.net/detail/AN/62/1C/0S/5K/11/AN621C0S5-K11@16.jpg",
      "mediumHdUrl" : "https://i2.ztat.net/detail_hd/AN/62/1C/0S/5K/11/AN621C0S5-K11@16.jpg",
      "largeUrl" : "https://i2.ztat.net/large/AN/62/1C/0S/5K/11/AN621C0S5-K11@16.jpg",
      "largeHdUrl" : "https://i2.ztat.net/large_hd/AN/62/1C/0S/5K/11/AN621C0S5-K11@16.jpg"
    }, {
      "orderNumber" : 2,
      "type" : "STYLE",
      "thumbnailHdUrl" : "https://i3.ztat.net/thumb_hd/AN/62/1C/0S/5K/11/AN621C0S5-K11@15.jpg",
      "smallUrl" : "https://i3.ztat.net/catalog/AN/62/1C/0S/5K/11/AN621C0S5-K11@15.jpg",
      "smallHdUrl" : "https://i3.ztat.net/catalog_hd/AN/62/1C/0S/5K/11/AN621C0S5-K11@15.jpg",
      "mediumUrl" : "https://i3.ztat.net/detail/AN/62/1C/0S/5K/11/AN621C0S5-K11@15.jpg",
      "mediumHdUrl" : "https://i3.ztat.net/detail_hd/AN/62/1C/0S/5K/11/AN621C0S5-K11@15.jpg",
      "largeUrl" : "https://i3.ztat.net/large/AN/62/1C/0S/5K/11/AN621C0S5-K11@15.jpg",
      "largeHdUrl" : "https://i3.ztat.net/large_hd/AN/62/1C/0S/5K/11/AN621C0S5-K11@15.jpg"
    } ]
  }
}
```

### Search articles
```
GET /articles?{filters}
```
Use any number and combination of [`Filters`](https://github.com/zalando/shop-api-documentation/wiki/Filter#get-all-filters) to create the search query. The `pageSize` for article searches is limited to `200`.

**Example:** [`https://api.zalando.com/articles?brandFamily=nike&color=white&color=red&category=womens-shoes&page=1&pageSize=2`](https://api.zalando.com/articles?brandFamily=nike&color=white&color=red&category=womens-shoes&page=1&pageSize=2)

Hint: The example link may not work for all country/language combinations. It was tested for `en-GB`

**Response**
```javascript
{
  "content" : [ {
      "id" : "N1241A0AQ-A11",
      ...
    }, {
      "id" : "NI242A001-002",
      ...
    }],
  "totalElements" : 90,
  "totalPages" : 45,
  "page" : 1,
  "size" : 2
}

```

If no articles are found the response status code is `200 Ok` and the body looks like this:
```javascript
{
  "content" : [ ],
  "totalElements" : 0,
  "totalPages" : 0,
  "page" : 1,
  "size" : 0
}
```

### Batch query for articles or units
Use the `articleId` and `articleUnitId` filter for each id as often as needed to get the data for a list of article ids:<br/>
[`https://api.zalando.com/articles?articleId=N1241A0AQ-A11&articleId=NI242A001-002&articleId=AN621C0S5-K11`](https://api.zalando.com/articles?articleId=N1241A0AQ-A11&articleId=NI242A001-002&articleId=AN621C0S5-K11)<br/><br/>
or article unit ids:<br/>
[`https://api.zalando.com/articles?articleUnitId=N1241A0AQ-A110008000&articleUnitId=NI242A001-0020150000`](https://api.zalando.com/articles?articleUnitId=N1241A0AQ-A110008000&articleUnitId=NI242A001-0020150000)<br/><br/>
Remember that the result is a page with a default size of 20. Use the `pageSize` parameter if more than 20 articles are requested.

### Fulltext search for articles
```
GET /articles?fullText={search}
```
**Example:** [`https://api.zalando.com/articles/?fullText=blue shoe`](https://api.zalando.com/articles/?fullText=blue%20shoe)

### Sorting articles
```
GET /articles?sort={sorting}
```
|sorting|description|
|---|---|
|popularity|sort by popularity|
|activationDate|sort articles by their activation date|
|priceDesc|expensive articles comes first|
|priceAsc|cheaper articles comes first|
|sale|articles on sale comes first|

There is no (guaranteed) default sorting. Please always specify the sorting parameter if needed. But keep in mind that sorting will slow down the request, especially when paging through all pages.

### Customise Response
As stated on the [API introduction page](https://github.com/zalando/shop-api-documentation/wiki/Api-introduction#customise-response) its possible to specify the fields that should be returned if not all information are needed. Use the `fields` parameter and send a comma separated list of field names. Use a dot (`.`) to specify fields of sub objects or objects within lists.

**Example (only  article ids):** [`https://api.zalando.com/articles?fields=id`](https://api.zalando.com/articles?fields=id)

**Response**
```javascript
{
  "content" : [ {
      "id" : "N1241A0AQ-A11"
    }, {
      "id" : "NI242A001-002"
    }],
  "totalElements" : 90,
  "totalPages" : 45,
  "page" : 1,
  "size" : 2
}
```

**Example (only article and unit ids):** [`https://api.zalando.com/articles?fields=id,units.id`](https://api.zalando.com/articles?fields=id,units.id)

**Response**
```javascript
{
  "content" : [{
      "id" : "N1241A0AQ-A11",
      "units" : [{
          "id" : "N1241A0AQ-A110010000"
        },{
          "id" : "N1241A0AQ-A110020000"
        }]
    }, {
      "id" : "NI242A001-002",
      "units" : [{
        "id" : "NI242A001-0020010000"
      },{
        "id" : "NI242A001-0020020000"
      }]
    }],
  "totalElements" : 90,
  "totalPages" : 45,
  "page" : 1,
  "size" : 2
}
```

## Additional infos
Some concepts related to articles must be explained in advance:

### id
The article id is the Stock Keeping Unit (SKU) which describes an article stored in one of our warehouses. Within our systems we use it to distinctly identify an article. An article id is alphanumerical.

### attributes
The Attributes describe the article. The Article details operation brings those extra attributes, even though they can't be used on the Search operation.

### units 
[https://api.zalando.com/articles/{articleId}/units](https://api.zalando.com/articles/{articleId}/units)  
[https://api.zalando.com/articles/{articleId}/units/{unitId}](https://api.zalando.com/articles/{articleId}/units/{unitId})  

all available sizes of that article with: unit id, [size](#size), price info and availability

|key|description|
|---|---|
|id|id of the article unit|
|[size](#size)|size of the article unit, only one per unit|
|price|current price, can be less than originalPrice if on sale|
|originalPrice|retail price|
|availible|true: article unit is available; false: article unit is out of stock|

### media
[https://api.zalando.com/articles/{articleId}/media](https://api.zalando.com/articles/{articleId}/media)  

image material of an article

|key|description|
|---|---|
|orderNumber|suggested order of all images to an article|
|type|we provide different image types|
|thumbnailHdUrl|Url of that image:|
|smallUrl|Url of that image: 135x?px|
|smallHdUrl|Url of that image: 270x?px|
|mediumUrl|Url of that image: 300x400px|
|mediumHdUrl|Url of that image: 600x600px|
|largeUrl|Url of that image: 1100x1100px|
|largeHdUrl|Url of that image:1650x1100px|

image type  
* MODEL: with model  
* NON_MODEL: without model  
* PREMIUM: with apparel model high end  
* STYLE: model with entire outfit; one style image per article only  
* MANUFACTURER: image material from manufacturer  
* UNSPECIFIED: unknown  

### size
* every article has at least one size
* size translations are available for EU, FR, UK, US, IT (different sizing systems) depending on the [locale](https://github.com/zalando/shop-api-documentation/wiki/Language) 
* e.g.: women shoes (EU: 39, FR: 39, UK: 5, US: 7.5, IT: 38), men shirts (EU: 41, FR:, UK: 16, US: L, IT: 50)

### color
* we map the specific article color to one of our 18 color families, which you can filter
* black, brown, beige, gray, white, blue, petrol, turquoise, green, olive, yellow, orange, red, pink, purple, gold, silver, mulitcolored