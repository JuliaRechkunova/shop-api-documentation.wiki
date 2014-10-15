## Pagination

Except for [[`/filters`|API-Reference#get-all-filters]] all resources will be paginated to 20 items by default. You can specify further pages with the `page` parameter and set a custom page size with the `pageSize` parameter. Note that page numbering is 1-based and that omitting the `page` parameter will return the first page.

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

## Brands

### Get all brands
```
GET /brands
```
**Parameters**

|Name|Type| Description|
|---|---|---|
|name|string|Filters brands by its name or brand family name containing the given string (ignoring case)|

**Example:** `/brands?name=nike&page=1&pageSize=2`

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
**Example:** `/brands/N12`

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