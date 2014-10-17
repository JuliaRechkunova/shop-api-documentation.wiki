Requests that return multiple items (except [`/filters`](https://github.com/zalando/shop-api-documentation/wiki/Filter/#get-all-filters) and [`/facets`](https://github.com/zalando/shop-api-documentation/wiki/Facets/#get-all-facets-for-a-search)) will be paginated to 20 items by default. You can specify further pages with the `page` parameter and set a custom page size with the `pageSize` parameter. Note that page numbering is 1-based and that omitting the `page` parameter will return the first page.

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
