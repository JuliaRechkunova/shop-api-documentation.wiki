# Welcome to the Zalando SE public API documentation!

The Zalando SE public API was created to give a programmatic access to Zalando web shop and allow the most basic operations, such as looking for articles, categories, filters or brands being offered and accessing details about them.

### API: [api.zalando.com](https://api.zalando.com/)
The API was designed to be a RESTful web service. This means that it uses standard HTTPS protocol to perform RPC function calls. The result of these calls would be some data encoded in JSON. For simple tests, one could call the API directly from a regular Web browser. In real world we would have some client application doing requests to the API and parsing the results. As the API was designed to interact with another application and not with a human actor, it is important to have a clear definition of the expected requests and responses, so a client code could reliably interact with the API.

The aim of this manual is to define in detail what requests are expected by the API and the responses that should be generated. We don't intend to explain internals of Zalando code structures but we believe that the API is clear and independent enough to be understood without those informations.

This is a content-related documentation, you will find a technical documentation here: !!!!!!!

### Access the API

The API should be a service tied to the Zalando shop. Suppose you are using Zalando UK shop (http://www.zalando.co.uk) as default. Of corse you can change the [language/country] (https://github.com/zalando/shop-api-documentation/wiki/Language). 

The API would be accessible with some URL like the following:
https://api.zalando.com/{operation}

The API is ready to answer GET method.

When explaining the syntax and operations provided by the API we won't write the full URL, as in the last example. Instead, we will specify only the part from /{operation}

Zalando is a web retailer with presence in several countries. For each of these countries the shop has its [language-country](https://github.com/zalando/shop-api-documentation/wiki/Language) combination, catalog of [articles](https://github.com/zalando/shop-api-documentation/wiki/Articles), theme, etc, i.e., there is a different site for each country.

### Operations

* [**Articles**](https://github.com/zalando/shop-api-documentation/wiki/Articles)
  
* [**Brands**](https://github.com/zalando/shop-api-documentation/wiki/Brands)

* [**Categories**](https://github.com/zalando/shop-api-documentation/wiki/Categories)

* [**Filter**](https://github.com/zalando/shop-api-documentation/wiki/Filter)

* [**Language**](https://github.com/zalando/shop-api-documentation/wiki/Language)

* [**Search**](https://github.com/zalando/shop-api-documentation/wiki/Search)