1. [Overview](#overview)
  1. [Country and language selection](#country-and-language-selection)
  2. [Pagination](#pagination)
2. [Resources](#resources)
  1. [Brands](#brands)
  2. [Filters](#filters)

# Overview
This describes the resources that make up the official Zalando API.

All API access is over HTTPS, and accessed from the `api.zalando.com` domain. All data is sent and received as JSON. Blank fields are included as `null` instead of being omitted.

## Country and language selection

## Pagination

Requests that return multiple items (except [`/filters`](#get-all-filters)) will be paginated to 20 items by default. You can specify further pages with the `page` parameter and set a custom page size with the `pageSize` parameter. Note that page numbering is 1-based and that omitting the `page` parameter will return the first page.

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
    "code": "NV3",
    "name": "Nike Vision",
    "logoUrl": null,
    "shopUrl": "https://www.zalando.co.uk/nike-vision"
    "brandFamily": null
  }, {
    "code": "N12",
    "name": "Nike Performance",
    "logoUrl": "https://static-img.zalando.de/brand/nike-performance.jpg",
    "shopUrl": "https://www.zalando.co.uk/nike-performance"
    "brandFamily": {
      "code": "NIKE",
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
GET /brands/{code}
```
**Example:** [`https://api.zalando.com/brands/N12`](https://api.zalando.com/brands/N12)

**Response**
```javascript
{
  "code": "N12",
  "name": "Nike Performance",
  "logoUrl": "https://static-img.zalando.de/brand/nike-performance.jpg",
  "shopUrl": "https://www.zalando.co.uk/nike-performance"
  "brandFamily": {
    "code": "NIKE",
    "name": "Nike",
    "shopUrl": "https://www.zalando.co.uk/nike"
  }
}
```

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
    "type": "string",
    "values": []
  }
]
```
There are different types of filter:

|Type|Description|Example|
|---|---|---|
|`enum`|An `enum` filter will only accept the provided values from the `values` array list|`ageGroup=adult`|
|`string`|A `string` filter will accept ... |`size=l`|
|`reference`|A `reference` filter will accept ... |`brand=N12`|
|`range`|A `range` filter ...  |`price=10-30`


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