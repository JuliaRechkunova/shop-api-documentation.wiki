# Welcome to the Zalando SE public api documentation!

blabla einleitung

host: api.zalando.com

## App domains  
You can choose a country-language combination by app domain ID. For legal reasons we have not all article or brand data in each country. Here an overview of provided app domains and some infos:   

Tabelle einfügen   

## Brands 
We have a huge number of different brands, e.g. adidas, Nike, converse,...   

Each article has one brand and a brand can have a brandfamily. A brandfamily can have a different name than all assigned brands or the same name with one assigned brand.   

We provide a list of active brands per app domain with following informations:

**brands**
* name
* code
* urlKey
* logo_path
* brand_family_name

**brandfamilies**
* name
* urlKey

**e.g.:**
    
**brandfamily:** adidas   
**assigned brands:** adidas originals, adidas performance, adidas golf, adidas by StellaMcCartney, adidas SLVR    

**brandfamily:** Tiger of Sweden   
**assigned brands:** Tiger of Sweden, Tiger of Sweden Jeans  


## Categories  
We provide a list of categories per app domain with following informations:
* displayName
* urlKey
* parentUrlKey
* childUrlKeys
* sort_position
* suggestedFilter
* type (default, sports, premium)
* is_outlet
* is_hidden
* targetGroup (women, men, kids)

You can build a category tree via **parentUrlKey**, ** childUrlKeys** and **sort_position**.  

Not all filter are useful with every category (e.g. heel height filter for category shirts), therefore we have a list of **suggestedFilter** per category.  

With **type** sports and premium you can find our categories with sports and premium assortment.

All categories with **is_outlet** = true contains of articles from last seasons. 

Via **targetGroup** you can identify women,men or kids categories.

## Filter   
We provide a set of different filter, but please note not all filters are useful for all articles or categories, therefor we have a list of **suggestedFilter** per category. 

**general filter**
* **category** - every article has at least one category (see category) link!
* **brand** - every article has one brand (see brand) link!
* **brandfamily** - every article can have a brand family (see brand) link!
* **size** - every article has at least one size (e.g.: S, M, L, one size, ...)
* **color** - every article has one main color (e.g.: blue, black, white, yellow, green, red, ...)
* **season** - every article has a season (spring/summer or autumn/winter)
* **activationDate** - articles can have an activation date (this week, last week, last month)
* new????
* **price-from** - 
* **price-to** - 
* **sale** - articles can have a reduced price (true, false)
* **upperMaterial** - most articles have an upper material (e.g.: canvas, leather, linen, wool, silk, ...)

**filter for specific product groups**
* **length** - can be used for trouser, jeans, skirt or dress (e.g.: 32, 34, short, long, ...)
* **trouserRise** - can be used for trouser or jeans (low, normal, high)
* **heelForm** - can be used for shoes (e.g.: flat, stiletto, wedge, ...)
* **heelHeight** - can be used for shoes (low, mid, high)
* **shoeFastener** - can be used for shoes (belt, buckle, lacing, open, velcro, zipper)
* **shoeToecap** - can be used for shoes (open, pointed, round, square)
* **shaftWidth** - can be used for boots (S, M, L)
* **shaftHeight** - can be used for boots (low, mid, high, overknee)
* **pattern** - can be used for blouse, shirts, t-shirts, dress, skirts, swimwear (e.g.: floral, polka dot, striped, ...)
* **shirtCollar** - can be used for blouse, shirts, t-shirts, jumpers, cardigan (e.g.: button down, polo neck, round neck, ...)
* **filling** - can be used for shoes, coat, jacket (e.g.: cotton, leather, wool, down, ...)
* **gender** - ????
* **ageGroup** -????
* **sports** - can be used for the sports assortment (e.g.: outdoor, running, football, golf, cycling, ski, ...) 
* **technology** - can be used for the sports assortment (e.g.: ClimaCool (Adidas), Dri-Fit (Nike), Goretex, ...)
* **volume** - can be used for bag packs in the sports assortment (e.g.: 0-15 L, 16-30 L, ...)
* **den** - Denier is used as the measure of density of weave in tights (e.g.: 10, 15, 20, 40, ...)

Übersicht mit Bildern ???

## Articles  

* name
* sku
* color
* additional color
* available sizes
* image_url
* price

model  
confic  
simple  