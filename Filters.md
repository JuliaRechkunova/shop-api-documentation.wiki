* [Overview](#overview)
* [General filters](#general-filters)
* [Specific filters](#specific-filters)
* [API](#api)
 * [Get all filters](#get-all-filters)
 * [Get a single filter](#get-a-single-filter)
* [Additional infos](#additional-infos)
 * [upperMaterial](#uppermaterial)
 * [sports](#sports)

## Overview
We provide a set of different filters, but please note not all filters are useful for all articles or categories, therefore we provide here a list of [general filter](#general-filters)  for all articles and [filter](#specific-filters) which are more for specific article groups.

## General filters
|key|description|value|
|---|---|---|
|**articleId**|filter for article by its id||
|**articleModelId**|filter for articles of the same model||
|**articleUnitId**|filter for articles by their unit id|see [units](/zalando/shop-api-documentation/wiki/Articles#units)
|**category**|every article has at least one category|see [categories](https://github.com/zalando/shop-api-documentation/wiki/Categories)|
|**brand**|every article has one brand|see [brands](https://github.com/zalando/shop-api-documentation/wiki/Brands)|
|**brandfamily**|a brand can have a brandFamily|see [brands](https://github.com/zalando/shop-api-documentation/wiki/Brands)|
|[**size**](https://github.com/zalando/shop-api-documentation/wiki/Articles#size)|every article has at least one size|S, M, L, one size, ...|
|[**color**](https://github.com/zalando/shop-api-documentation/wiki/Articles#color)|every article has a main color, which |blue, black, which maps to 18 colorFamilies you can filter|black, yellow, green, red, ...|
|**season**|every article has a season|summer, winter, allSeason|
|**activationDate**|articles can have an activation date|this week, last week, last month|
|**price**|it is a range filter|
|**sale**|articles can have a reduced price|sale, nonSale|
|**gender**|every article has a gender male + female or null means unisex|male, female|
|**ageGroup**|every article has at least one ageGroup|babies, kids, teen, adult|
|[**upperMaterial**](#uppermaterial)|most articles have an upper material|canvas, leather, linen, wool, silk, ...|

## Specific filters
These filters are not for all products available (see description). 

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
|[**sports**](#sports)|can be used for the sports assortment|outdoor, running, football, golf, cycling, ski, ...| 
|**technology**|can be used for the sports assortment|ClimaCool (Adidas), Dri-Fit (Nike), Goretex, ...|
|**volume**|can be used for bag packs in the sports assortment|smallest, small, medium, large, largest|
|**den**|Denier is used as the measure of density of weave in tights|den15, den20, den40, ...|

## API
[https://api.zalando.com/filters](https://api.zalando.com/filters)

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
    "type": "ENUM",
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
    "type": "KEY",
    "values": []
  }
]
```
There are different types of filter:

|Type|Description|Example|
|---|---|---|
|`ENUM`|An `enum` filter will only accept values from the provided `values` list.|`ageGroup=adult`|
|`SKU`|Used for `articleId` and `articleModelId` filter.|`articleId=L3716F007-A11`<br>`articleModelId=L3716F007`|
|`KEY`|Used for `brand`, `brandFamily` and `category` filter. The filter value is expected to be the key of a brand, brandFamily or category.|`brand=N12`<br>`brandFamily=nike`<br>`category=womens-shoes`|
|`RANGE`|User for `price` filter. The filter value is expected to be in this format '[price from]-[price to]'. Currently only full integer prices are supported. Use `*` as a placeholder for open-ended searches.|`price=10-30`<br>`price=*-100`<br>`price=25-*`|
|`STRING`|User for `size` and `length` filter. Depending on the category and searched articles these filters can have different values.|`size=xxl`<br>`size=43`<br>`length=36`|

This filter can be used more then once in a search request if `multiValue` is `true`.

### Get a single filter
```
GET /filters/{name}
```
**Example:** [`https://api.zalando.com/filters/ageGroup`](https://api.zalando.com/filters/ageGroup)

**Response**
```javascript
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
}
```

## Additional infos
### upperMaterial
* we map the article materials to upperMaterial families, which you can filter

### sports
* we map 34 different sport types to 19 sport families, which you can filter
* outdoor, running, fitnes, football, skiSnow, snowboard, tennis, beach, volleyball, handball, basketball, golf, cycling, riding, sailing, skate, badminton, swimming, dance
