We sell a huge number of different brands, e.g. adidas, Nike, converse,...   
We provide a list of active brands per [language](https://github.com/zalando/shop-api-documentation/wiki/Language) with following informations. Please note for legal reasons we have not all brand data in each country.

### brands
Each [article](https://github.com/zalando/shop-api-documentation/wiki/Articles) has one brand and a brand can have a brandfamily.   

This operation brings a list of all available brands, the following information will be presented:

|operation template|description|
|---|---|
|**name**|the human readable name of the brand|
|**code**|a code that uniquely identifies the brand|
|**urlKey**|the part of the URL used in the Web shop to present the articles of the brand|
|**logo_path**|if present it will be a complete URL pointing to a picture of the brand logo|
|**brandfamilyName**|if present it will show the assigned brandfamily name|

### brandfamilies
A brandfamily can have a different name than all assigned brands or the same name with one assigned brand.

|operation template|description|
|---|---|
|**name**|the human readable name of the brandfamily|
|**urlKey**|the part of the URL used in the Web shop to present the articles of the brandfamily|

### examples 

|**brandfamilyName**|**assigned brands**|
|---|---|
|adidas|adidas originals, adidas performance, adidas golf, adidas by StellaMcCartney, adidas SLVR|
|Tiger of Sweden|Tiger of Sweden, Tiger of Sweden Jeans|

### API: [brands](https://api.zalando.com/brands) 