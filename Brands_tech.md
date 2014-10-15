## **GET** `/brands`

Will return a pageable list of brands.

**Parameters**

|Name|Type| Description|
|---|---|---|
|name|string|Filters brands by its name or brand family name containing the given string (ignoring case)|
|page|int|The page that should be returned, starting with 1. (default=1)|
|pageSize|int|The maximum number of elements per Page (default=20)|

Example `/brands?name=nike&page=1&pageSize=2`

Response:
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

## **GET** `/brands/{code}`

Will return a single Brand.

Example `/brands/N12`

Response:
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