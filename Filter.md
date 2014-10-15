We provide a set of different filter, but please note not all filters are useful for all articles or categories, therefor we have a list of **suggestedFilter** per category. 

## general filter
|key|description|value|
|---|---|---|
|**category**|every article has at least one category|see [categories](https://github.com/zalando/shop-api-documentation/wiki/Categories)|
|**brand**|every article has one brand|see [brands](https://github.com/zalando/shop-api-documentation/wiki/Brands)|
|**brandfamily**|a brand can have a brandFamily|see [brands](https://github.com/zalando/shop-api-documentation/wiki/Brands)|
|[**size**](https://github.com/zalando/shop-api-documentation/wiki/Filter#size)|every article has at least one size|S, M, L, one size, ...|
|[**color**](https://github.com/zalando/shop-api-documentation/wiki/Filter#color)|every article has a main color, which |blue, black, which maps to 18 colorFamilies you can filter|black, yellow, green, red, ...|
|**season**|every article has a season|summer, winter, allSeason|
|**activationDate**|articles can have an activation date|this week, last week, last month|
|new|
|**price**|
|**sale**|articles can have a reduced price|sale, nonSale|
|[**gender**](https://github.com/zalando/shop-api-documentation/wiki/Filter#gender-and-agegroup)|every article has a gender male + female or null means unisex|male, female|
|**ageGroup**|every article has at least one ageGroup|babies, kids, teen, adult|
|[**upperMaterial**](https://github.com/zalando/shop-api-documentation/wiki/Filter#upperMaterial)|most articles have an upper material|canvas, leather, linen, wool, silk, ...|

## filter for specific product groups
|key|description|value|
|---|---|---|
|**length**|can be used for trouser, jeans, skirt or dress|32, 34, short, long, ...|
|**trouserRise**|can be used for trouser or jeans|low, normal, high|
|**heelForm**|can be used for shoes|block, flat, penny, wedge, ...|
|**heelHeight**|can be used for shoes|xs, s, m, l, xl|!!!
|**shoeFastener**|can be used for shoes|belt, buckle, lacing, open, velcro, zipper|
|**shoeToecap**|can be used for shoes|open, pointed, round, square|
|**shaftWidth**|can be used for boots|s, m, l|
|**shaftHeight**|can be used for boots|xs, s, m, l, xl, xxl|!!!
|**pattern**|can be used for blouse, shirts, t-shirts, dress, skirts, swimwear|floral, polkaDot, striped, ...|
|**shirtCollar**|can be used for blouse, shirts, t-shirts, jumpers, cardigan|buttonDown, poloNeck, roundNeck, vNeck, ...|
|**filling**|can be used for shoes, coat, jacket|cotton, leather, wool, down, ...|
|[**sports**](https://github.com/zalando/shop-api-documentation/wiki/Filter#sports)|can be used for the sports assortment|outdoor, running, football, golf, cycling, ski, ...| 
|**technology**|can be used for the sports assortment|ClimaCool (Adidas), Dri-Fit (Nike), Goretex, ...|
|**volume**|can be used for bag packs in the sports assortment|smallest, small, medium, large, largest|
|**den**|Denier is used as the measure of density of weave in tights|den15, den20, den40, ...|


### size
* every article has at least one size
* size translations are available for EU, FR, UK, US, IT (different sizing systems)
* e.g.: women shoes (EU: 39, FR: 39, UK: 5, US: 7.5, IT: 38), men shirts (EU: 41, FR:, UK: 16, US: L, IT: 50)

### color
* we map the article color to one of our 18 color families, which you can filter
* black, brown, beige, grey, white, blue, petrol, turquoise, green, olive, yellow, orange, red, pink, purple, gold, silver, mulitcolored

### upperMaterial
* we map the article materials to upperMaterial families, which you can filter

### sports
* we map 34 different sport types to 19 sport families, which you can filter
* outdoor, running, fitnes, football, skiSnow, snowboard, tennis, beach, volleyball, handball, basketball, golf, cycling, riding, sailing, skate, badminton, swimming, dance

### API: [filter](https://api.zalando.com/filters)
