# Welcome to the Zalando api-documentation!

blabla einleitung

## App domains  
You can choose a country-language combination by app domain ID. For legal reasons we have not all article or brand data in each country. Here an overview of provided app domains and some infos:   

Tabelle einfügen   

## Brands 
We have a huge number of different brands, e.g. adidas, Nike, converse,...   

Each article has one brand and a brand can have a brand family. A brand family can have a different name than all assigned brands or the same name with one assigned brand.   

We provide a list of active brands per app domain with following informations:

**brands**
* name
* urlKey
* logo_path
* brand_family_name

**brand families**
* name
* urlKey

**e.g.:**
    
**brand family:** adidas   
**assigned brands:** adidas originals, adidas performance, adidas golf, adidas by StellaMcCartney, adidas SLVR    

**brand family:** Tiger of Sweden   
**assigned brands:** Tiger of Sweden, Tiger of Sweden Jeans  


## Categories  
We provide a list of categories per app domain with following informations:
* displayName
* urlKey
* parentUrlKey
* childUrlKeys
* sort_position
* suggested filter
* type (default, sports, premium)
* is_outlet
* is_hidden
* targetGroup (women, men, kids)

You can build a category tree via **parentUrlKey**, ** childUrlKeys** and **sort_position**.  

Not all filter are useful with every category (e.g. heel height filter for category shirts), therefore we have a list of **suggested filter** per category.  

With **type** sports and premium you can find our categories with sports and premium assortment.

All categories with **is_outlet** = true contains of articles from last seasons. 

Via **targetGroup** you can identify women,men or kids categories.

## Filter   
We provide a set of different filter, but please note not all filters are useful for all articles.  



for what kind of articles  


## Articles  
model  
confic  
simple  