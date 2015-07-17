* [Overview](#overview)   
* [Brands](#brands)   
* [Brandfamilies](#brandfamilies)   
* [Examples](#examples)   
* [API](#api)   
 * [Get all brands](#get-all-brands)   
 * [Get a single brand](#get-a-single-brand)   

## Overview
We sell a huge number of different brands, e.g. adidas, Nike, converse,...   
We provide a list of active brands per [language](https://github.com/zalando/shop-api-documentation/wiki/Language) with following informations. Please note for legal reasons we have not all brand data in each country.

## Brands
Each [article](https://github.com/zalando/shop-api-documentation/wiki/Articles) has one brand and a brand can have a brandfamily.   

This operation brings a list of all available brands, the following information will be presented:

|value|description|
|---|---|
|**code**|a code that uniquely identifies the brand|
|**name**|the human readable name of the brand|
|**logoUrl**|if present it will be a complete URL pointing to a picture of the brand logo|
|**logoLargeUrl**|if present it will be a complete URL pointing to a large picture of the brand logo|
|**brandFamily**|if present it will show the assigned brandFamily name|
|**shopUrl**|the part of the URL used in the Web shop to present the articles of the brand|

## Brandfamilies
A brandFamily can have a different name than all assigned brands or the same name with one assigned brand.

|value|description|
|---|---|
|**code**|a code that uniquely identifies the brandFamily|
|**name**|the human readable name of the brandFamily|
|**shopUrl**|the part of the URL used in the Web shop to present the articles of the brandFamily|

## Examples 

|**brandFamily**|**assigned brands**|
|---|---|
|adidas|adidas originals, adidas performance, adidas golf, adidas by StellaMcCartney, adidas SLVR|
|Tiger of Sweden|Tiger of Sweden, Tiger of Sweden Jeans|

## API
[https://api.zalando.com/brands](https://api.zalando.com/brands) 

### Get all brands
```
GET /brands
```
**Parameters**

|Name|Type| Description|
|---|---|---|
|name|string|Selects brands containing the given string (ignoring case) in their name|
|key|string|Selects brand by their key (ignoring case)|
|brandFamilyName|string|Selects brands containing the given string (ignoring case) in the name of their brand family|
|brandFamilyKey|string|Selects brands by key of their brand family (ignoring case)|

**Example:** [`https://api.zalando.com/brands?name=nike&page=1&pageSize=2`](https://api.zalando.com/brands?name=nike&page=1&pageSize=2)

**Response**
```javascript
{
  "content": [
  {
    "key": "NV3",
    "name": "Nike Vision",
    "shopUrl": "https://www.zalando.co.uk/nike-vision"
  }, {
    "key": "N12",
    "name": "Nike Performance",
    "logoUrl" : "https://i1.ztat.net/brand/nike-performance.jpg",
    "logoLargeUrl" : "https://i1.ztat.net/brandxl/nike-performance.jpg",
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

To query multi values in just one request, just add the filter with the new value again. Keep in mind that the default paging is 20. If more brands are requested, the `pageSize` parameter needs to be adjusted.

**Example:** [`https://api.zalando.com/brands?key=NV3&key=N12`](https://api.zalando.com/brands?key=NV3&key=N12)

 
### Get a single brand
```
GET /brands/{key}
```
**Example:** [`https://api.zalando.com/brands/N12`](https://api.zalando.com/brands/N12)

**Response**
```javascript
{
  "key" : "N12",
  "name" : "Nike Performance",
  "logoUrl" : "https://i1.ztat.net/brand/nike-performance.jpg",
  "logoLargeUrl" : "https://i1.ztat.net/brandxl/nike-performance.jpg",
  "brandFamily" : {
    "key" : "NIKE",
    "name" : "Nike",
    "shopUrl" : "https://www.zalando.co.uk/nike"
  },
  "shopUrl" : "https://www.zalando.co.uk/nike-performance"
}
```
<br><br>