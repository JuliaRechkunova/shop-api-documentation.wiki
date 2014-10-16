The purpose of this operation is to peek one single article on a given [language-country](https://github.com/zalando/shop-api-documentation/wiki/Language) combination and present detailed information about it. The [search](https://github.com/zalando/shop-api-documentation/wiki/Search) operation also returns information about articles but with less detail.

|key|description|
|---|---|
|**name**|human readable name of the article in the language (supplier name - article classification - specific color)|
|[**sku**](https://github.com/zalando/shop-api-documentation/wiki/Articles#sku)|the SKU of the article|
|[**brand**](https://github.com/zalando/shop-api-documentation/wiki/Brands)|the brand to which the article belongs|
|[**colorFamily**](https://github.com/zalando/shop-api-documentation/wiki/Articles#color)|generic color of the article, like 'gray'|
|otherColors|a collection with the SKU of similar articles but in different colors|
|urlKey|the URL key to access the article directly on the shop|
|**image**|brings the images of the article (detail or thumbnail)|
|**price**|current price of the article|
|**priceOriginal**|original price of the article, without discounts|
|[**sizes**](https://github.com/zalando/shop-api-documentation/wiki/Articles#size)|all available sizes of that article|
|category|a collection with the URL key of each category related to the article|
|description|if present short descriptive text about the article|
|averageRating|A number ranging from 0 to 5 with the average of the ratings provided by customer reviews over the article. If there are no reviews for the article, the rating will be 0 by default.|
|reviews|customer reviews over the article. The list presents reviews not only for the queried article itself, but also reviews for articles of  otherColors.|
|simples||

Some concepts related to articles must be explained in advance:

### sku
The Stock Keeping Unit (SKU) describes an article stored in one of our warehouses. Within our systems we use it to distinctly identify an article. A SKU is alphanumerical.

### color
* we map the specific article color to one of our 18 color families, which you can filter
* black, brown, beige, grey, white, blue, petrol, turquoise, green, olive, yellow, orange, red, pink, purple, gold, silver, mulitcolored

### size
* every article has at least one size
* size translations are available for EU, FR, UK, US, IT (different sizing systems)
* e.g.: women shoes (EU: 39, FR: 39, UK: 5, US: 7.5, IT: 38), men shirts (EU: 41, FR:, UK: 16, US: L, IT: 50)

