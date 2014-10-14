We provide a set of different filter, but please note not all filters are useful for all articles or categories, therefor we have a list of **suggestedFilter** per category. 

## general filter
|filter|description|values|
|---|---|---|
|**category**|every article has at least one category|see [categories](https://github.com/zalando/shop-api-documentation/wiki/Categories)|
|**brand**|every article has one brand|see [brands](https://github.com/zalando/shop-api-documentation/wiki/Brands)|
|**brandfamily**|a brand can have a brand family|see [brands](https://github.com/zalando/shop-api-documentation/wiki/Brands)|
|[**size**](https://github.com/zalando/shop-api-documentation/wiki/Filter#size)|every article has at least one size|S, M, L, one size, ...|
|[**color**](https://github.com/zalando/shop-api-documentation/wiki/Filter#color)|every article has one main color|blue, black, white, yellow, green, red, ...|
|**season**|every article has a season|spring/summer, autumn/winter|
|**activationDate**|articles can have an activation date|this week, last week, last month|
|new|
|**price-from**|
|**price-to**|
|**sale**|articles can have a reduced price|true, false|
|[**upperMaterial**](https://github.com/zalando/shop-api-documentation/wiki/Filter#upperMaterial)|most articles have an upper material|canvas, leather, linen, wool, silk, ...|

## filter for specific product groups
|filter|description|values|
|---|---|---|
|**length**|can be used for trouser, jeans, skirt or dress|32, 34, short, long, ...|
|**trouserRise**|can be used for trouser or jeans|low, normal, high|
|**heelForm**|can be used for shoes|flat, stiletto, wedge, ...|
|**heelHeight**|can be used for shoes|low, mid, high|
|**shoeFastener**|can be used for shoes|belt, buckle, lacing, open, velcro, zipper|
|**shoeToecap**|can be used for shoes|open, pointed, round, square|
|**shaftWidth**|can be used for boots|S, M, L|
|**shaftHeight**|can be used for boots|low, mid, high, overknee|
|**pattern**|can be used for blouse, shirts, t-shirts, dress, skirts, swimwear|floral, polka dot, striped, ...|
|**shirtCollar**|can be used for blouse, shirts, t-shirts, jumpers, cardigan|button down, polo neck, round neck, ...|
|**filling**|can be used for shoes, coat, jacket|cotton, leather, wool, down, ...|
|[**gender**](https://github.com/zalando/shop-api-documentation/wiki/Filter#gender-and-agegroup)|can be used for the kids assortment|bit mask|
|[**ageGroup**](https://github.com/zalando/shop-api-documentation/wiki/Filter#gender-and-agegroup)|can be used for the kids assortment|bit mask|
|[**sports**](https://github.com/zalando/shop-api-documentation/wiki/Filter#sports)|can be used for the sports assortment|outdoor, running, football, golf, cycling, ski, ...| 
|**technology**|can be used for the sports assortment|ClimaCool (Adidas), Dri-Fit (Nike), Goretex, ...|
|**volume**|can be used for bag packs in the sports assortment|0-15 L, 16-30 L, ...|
|**den**|Denier is used as the measure of density of weave in tights|10, 15, 20, 40, ...|


### size
* every article has at least one size
* size translations are available for EU, FR, UK, US, IT (different sizing systems)
* e.g.: women shoes (EU: 39, FR: 39, UK: 5, US: 7.5, IT: 38), men shirts (EU: 41, FR:, UK: 16, US: L, IT: 50)

### color
* we map the article color to one of our 18 color families, which you can filter
* black, brown, beige, grey, white, blue, petrol, turquoise, green, olive, yellow, orange, red, pink, purple, gold, silver, mulitcolored

### upperMaterial
* we map the article materials to upperMaterial families, which you can filter

### gender and ageGroup
|value|bit|
|---|---|
|male|1|
|female|2|
|baby|4|
|kids|8|
|teens|16|

### sports
* we map 34 different sport types to 19 sport families, which you can filter
* outdoor, running, fitnes, football, ski, snowboard, tennis, beach/surf, volleyball, handball, basketball, golf, cycling, riding, sailing, skating, badminton, swimming, dance

### API: [filter](https://api.zalando.com/filters)
