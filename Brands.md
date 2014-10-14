We sell a huge number of different brands, e.g. adidas, Nike, converse,...   
We provide a list of active brands per [language](https://github.com/zalando/shop-api-documentation/wiki/Language) with following informations. Please note for legal reasons we have not all brand data in each country.

### brands
Each article has one brand and a brand can have a brandfamily.
* name
* code
* urlKey
* logo_path
* brandfamilyName

### brandfamilies
A brandfamily can have a different name than all assigned brands or the same name with one assigned brand.
* name
* urlKey

### examples 

|**brandfamily**|**assigned brands**|
|---|---|
|adidas|adidas originals, adidas performance, adidas golf, adidas by StellaMcCartney, adidas SLVR|
|Tiger of Sweden|Tiger of Sweden, Tiger of Sweden Jeans|

### API: [brands](https://api.zalando.com/brands) 