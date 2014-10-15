The purpose of this operation is to peek one single article on a given [language-country](https://github.com/zalando/shop-api-documentation/wiki/Language) combination and present detailed information about it. The [search](https://github.com/zalando/shop-api-documentation/wiki/Search) operation also returns information about articles but with less detail.

|value|description|
|---|---|
|name|human readable name of the article in the language|
|sku|the SKU of the article|
|urlKey|the URL key to access the article directly on the shop|
|brandCode|the code of the brand to which the article belongs|
|color|the specific color of the article, like 'dark gray'|
|colorFamily|generic color of the article, like 'gray'|
|otherColors|a collection with the SKU of similar articles but in different colors|
|image_url|brings the images of the article|
|price|current price of the article|
|priceOriginal|original price of the article, without discounts|
|category|a collection with the URL key of each category related to the article|
|description|if present short descriptive text about the article|
|averageRating|A number ranging from 0 to 5 with the average of the ratings provided by customer reviews over the article. If there are no reviews for the article, the rating will be 0 by default.|
|reviews|customer reviews over the article. The list presents reviews not only for the queried article itself, but also reviews for articles of  otherColors.|
|sizes||
|simples||

Some concepts related to articles must be explained in advance:

**SKU:** The Stock Keeping Unit (SKU) describes an article stored in one of our warehouses. Within our systems we use it to distinctly identify an article. A SKU is alphanumerical.