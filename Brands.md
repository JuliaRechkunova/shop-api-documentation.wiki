We sell a huge number of different brands, e.g. adidas, Nike, converse,...   
We provide a list of active brands per [language](https://github.com/zalando/shop-api-documentation/wiki/Language) with following informations. Please note for legal reasons we have not all brand data in each country.

### Brands
Each [article](https://github.com/zalando/shop-api-documentation/wiki/Articles) has one brand and a brand can have a brandfamily.   

This operation brings a list of all available brands, the following information will be presented:

|value|description|
|---|---|
|**code**|a code that uniquely identifies the brand|
|**name**|the human readable name of the brand|
|**logoUrl**|if present it will be a complete URL pointing to a picture of the brand logo|
|**brandFamily**|if present it will show the assigned brandFamily name|
|**shopUrl**|the part of the URL used in the Web shop to present the articles of the brand|

### Brandfamilies
A brandFamily can have a different name than all assigned brands or the same name with one assigned brand.

|value|description|
|---|---|
|**code**|a code that uniquely identifies the brandFamily|
|**name**|the human readable name of the brandFamily|
|**shopUrl**|the part of the URL used in the Web shop to present the articles of the brandFamily|

### examples 

|**brandFamily**|**assigned brands**|
|---|---|
|adidas|adidas originals, adidas performance, adidas golf, adidas by StellaMcCartney, adidas SLVR|
|Tiger of Sweden|Tiger of Sweden, Tiger of Sweden Jeans|

### API: [brands](https://api.zalando.com/brands) 