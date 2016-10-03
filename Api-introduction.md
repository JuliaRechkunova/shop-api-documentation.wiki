##  Welcome to the Zalando SE public API documentation!

The Zalando SE public API was created to give a programmatic access to Zalando web shop and allow basic operations, such as searching for [articles](https://github.com/zalando/shop-api-documentation/wiki/Articles), [categories](https://github.com/zalando/shop-api-documentation/wiki/Categories), [filters](https://github.com/zalando/shop-api-documentation/wiki/Filter) or [brands](https://github.com/zalando/shop-api-documentation/wiki/Brands) being offered and accessing details about them.

The aim of this manual is to define in detail what requests are expected by the API and the responses you can expect in return. 

### API

[api.zalando.com](https://api.zalando.com/)

All API access is over HTTPS, and accessed from the `api.zalando.com` domain. All data is sent and received as JSON. Timestamps are returned in ISO 8601 format:<br/>`yyyy-MM-ddTHH:mm:ssZ`

Demo WebApp: [see it in action](http://zalando-incubator.github.io/shop-api-demo/)

[Demo source on GitHub](https://github.com/zalando-incubator/shop-api-demo/)

### Schema

There is a swagger based JSON Schema available at https://api.zalando.com/schema/swagger.json

Additionally a browser friendly html page including interactive API exploration is available on the [Swagger documentation page](https://api.zalando.com/swagger/index.html).

### Choosing the right shop

The API is tied to a Zalando shop. Zalando shops are grouped by country, and the particular country is significant to the delivery address you wish to ship to, and the content is localized for that country. For example, if you are using Zalando UK shop (http://www.zalando.co.uk) the language is in English and the articles visible are deliverable to the UK. You can change the language/country, but currently it is not possible to change the language independent of the country.

All operations are supported by all the shops.

The API uses the `Accept-Language` header to decide which shop data are requested. The [Domains](https://github.com/zalando/shop-api-documentation/wiki/Domain) resource lists all supported combinations. If the header is not found or the value does not match any combination the UK shop `en-GB` will be used.

requesting articles for germany:
```javascript
$ curl -H 'Accept-Language: de-DE' 'https://api.zalando.com/articles'
```

requesting articles for france:
```javascript
$ curl -H 'Accept-Language: fr-FR' 'https://api.zalando.com/articles'
```

### Authentication

The current API only offers read-only data without any customer relation and therefore does not have any authentication.
Nevertheless clients are requested to specify a `x-client-name` header to facilitate tracking and debugging.

```javascript
$ curl -H 'x-client-name: my-cool-app' 'https://api.zalando.com/articles'
```

### Compression

It is recommended to always request compressed responses to reduce the size of transfered data and increase speed. Both Content-Encoding and Transfer-Encoding are supported.

To request content encoded data set the `Accept-Encoding: gzip` header in the request. Depending on the size of the content the response will contain the `Content-Encoding: gzip` header and the content will be compressed.

```javascript
$ curl -H 'Accept-Encoding: gzip' 'https://api.zalando.com'

> GET / HTTP/1.1
> User-Agent: curl/7.30.0
> Accept-Encoding: gzip

< HTTP/1.1 200 OK
< Content-Encoding: gzip
< Content-Type: application/json;charset=UTF-8

[compressed binary data]
```

Some clients (like `curl`) support transparent compression on the transfer encoding level. To use this set the `TE: gzip` header in the request. The response will contain the `Transfer-Encoding: gzip` header and the size of the downloaded data is similar to the size when using Content-Encoding, but the content can directly be used without manual decompression.

```javascript
$ curl -H 'TE: gzip' 'https://api.zalando.com'

> GET / HTTP/1.1
> User-Agent: curl/7.30.0
> TE: gzip

< HTTP/1.1 200 OK
< Transfer-Encoding: gzip
< Content-Type: application/json;charset=UTF-8

{ ... }   // json data
```

### Caching

All responses include an `ETag` (or Entity Tag) header, identifying the specific version of a returned resource. You may use this value to check for changes to a resource by repeating the request and passing the `ETag` value in the `If-None-Match` header. If the resource has not changed, a `304 Not Modified` status will be returned with an empty body. If the resource has changed, the request will proceed normally.

### Pagination

Requests that return multiple items (except [`Filters`](https://github.com/zalando/shop-api-documentation/wiki/Filter/#get-all-filters) and [`Facets`](https://github.com/zalando/shop-api-documentation/wiki/Facets/#get-all-facets-for-a-search)) will be paginated to 20 items by default. You can specify further pages with the `page` parameter and set a custom page size with the `pageSize` parameter. Note that page numbering is 1-based and that omitting the `page` parameter will return the first page.

```javascript
$ curl 'https://api.zalando.com/articles?page=5&pageSize=25'

{
  "content": [...],       // item objects of the requested resource
  "totalElements": 250,   // total number of found items
  "totalPages": 10,       // number of pages for the given pageSize
  "page": 5,              // current page number
  "size": 25              // number of items on the current page
}
```

### Customise Response

It's possible to specify which fields should be returned in the response to reduce the amount of data that is send over the network. Just send the `fields` parameter with a comma separated list of field names - this works on all endpoints. It also works for fields of sub objects as well as for objects within lists.

```javascript
$ curl 'https://api.zalando.com/articles?pageSize=1&fields=id,name,brand.name,units.id,units.size,units.price.value'

{
  "content": [{
    "id": "TH341C00E-Q12",
    "name": "CHILKAT III - Winter boots - phantom grey/paradise pink",
    "brand" {
      "name" : "The North Face"
    },
    "units" : [ {
      "id" : "TH341C00E-Q120105000",
      "size" : "8.5",
      "price" : {
        "value" : 75.0
      }
    }, {
      "id" : "TH341C00E-Q120008000",
      "size" : "6",
      "price" : {
        "value" : 75.0
      }
    }]
  }],
  "totalElements": 200,
  "totalPages": 200,
  "page": 1,
  "size": 1
}
```

### Errors

Failing responses will have an appropriate http status and a JSON body containing more details about a particular error.
The error message will always have the fields `status` and `message`. In case of validation errors it will also have a list of error objects:

**resource not found**
```javascript
$ curl 'https://api.zalando.com/articles/NA823E00N-Q21'

{
  "status" : 404,
  "message" : "article not found"
}
```

**filter is not valid**
```javascript
$ curl 'https://api.zalando.com/articles?foo=blue'

{
  "status" : 400,
  "message" : "validation errors",
  "errors" : [ {
    "name" : "foo",
    "invalidValues" : [],
    "invalidName" : true
  } ]
}
```

**filter value is not valid**
```javascript
$ curl 'https://api.zalando.com/articles?color=foo'

{
  "status" : 400,
  "message" : "validation errors",
  "errors" : [ {
    "name" : "color",
    "invalidValues" : [ "foo" ],
    "invalidName" : false
  } ]
}
```

**page or pageSize parameter is wrong**
```javascript
$ curl 'https://api.zalando.com/articles?page=-1'

{
  "status" : 400,
  "message" : "validation errors",
  "errors" : [ {
    "key" : "page",
    "value" : "must be greater than or equal to 1"
  } ]
}
```