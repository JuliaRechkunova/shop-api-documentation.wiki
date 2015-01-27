##  Welcome to the Zalando SE public API documentation!

The Zalando SE public API was created to give a programmatic access to Zalando web shop and allow basic operations, such as searching for [articles](https://github.com/zalando/shop-api-documentation/wiki/Articles), [categories](https://github.com/zalando/shop-api-documentation/wiki/Categories), [filters](https://github.com/zalando/shop-api-documentation/wiki/Filter) or [brands](https://github.com/zalando/shop-api-documentation/wiki/Brands) being offered and accessing details about them.

### API
[api.zalando.com](https://api.zalando.com/)

The API was designed to be a RESTful web service. This means that it uses standard HTTPS protocol to perform RPC function calls. The result of these calls would be some data encoded in JSON. For simple tests, one could call the API directly from a regular Web browser. As the API was designed to interact with another application and not with a human actor, it is important to have a clear definition of the expected requests and responses, so client code can reliably interact with the API.

The aim of this manual is to define in detail what requests are expected by the API and the responses you can expect in return. 

### Access the API

The API is tied to a Zalando shop. Zalando shops are grouped by country, and the particular country is significant to the delivery address you wish to ship to, and the content is localized for that country. For example, if you are using Zalando UK shop (http://www.zalando.co.uk) the language is in English and the articles visible are deliverable to the UK. You can change the [language/country] (https://github.com/zalando/shop-api-documentation/wiki/Language), but currently it is not possible to change the language independent of the country.

The API is accessible with a URL like:
https://api.zalando.com/{operation}

The current API supports only the GET method.

When explaining the syntax and operations provided by the API we won't write the full URL, as in the last example. Instead, we will specify only the part from /{operation}. All operations are supported by all the shops.

Zalando is a web retailer with presence in most countries in Europe. For each of the country there is a distinct shop which has its [language-country](https://github.com/zalando/shop-api-documentation/wiki/Language) combination, catalog of [articles](https://github.com/zalando/shop-api-documentation/wiki/Articles) deliverable to and localized for that country.

### Demo API 
[https://github.com/zalando/shop-api-demo/](https://github.com/zalando/shop-api-demo/)

### Operations

* [**Articles**](https://github.com/zalando/shop-api-documentation/wiki/Articles)

* [**Article reviews**](https://github.com/zalando/shop-api-documentation/wiki/Article-reviews)
  
* [**Brands**](https://github.com/zalando/shop-api-documentation/wiki/Brands)

* [**Categories**](https://github.com/zalando/shop-api-documentation/wiki/Categories)

* [**Domains**](https://github.com/zalando/shop-api-documentation/wiki/Domains)

* [**Facets**](https://github.com/zalando/shop-api-documentation/wiki/Facets)

* [**Filter**](https://github.com/zalando/shop-api-documentation/wiki/Filter)

* [**Language**](https://github.com/zalando/shop-api-documentation/wiki/Language)

* [**Pagination**](https://github.com/zalando/shop-api-documentation/wiki/Pagination)

* [**Recommendations**](https://github.com/zalando/shop-api-documentation/wiki/Recommendations)