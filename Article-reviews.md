* [Overview](#overview)
* [API](#api)
 * [Article reviews](#search-articles)
 * [Article reviews summary](#article-reviews-summaries)
* [Additional infos](#additional-infos)
 * [Size rating](#size-rating)


## Overview
A User which is logged in can rate an article with a personal text, with stars and/or the size fit of the article. Users who write a review can specify whether they would recommend this article.
Users can rate each review as helpful.

We provide an article review summary, where all single reviews are combined in a star rating and a fit survey. 

## API
### Article reviews

[https://api.zalando.com/article-reviews](https://api.zalando.com/article-reviews)

This operation gives all reviews for all articles with these information:

|key|description|
|---|---|
|reviewId|unique id of the review|
|articleId||
|articleModelId||
|customerCity|user can enter a city|
|customerNickname|user can enter a nickname|
|language|language of the review|
|title|headline of the review written by the user|
|description|personal text written by the user|
|created|timestemp|
|rating|star rating from 1 to 5, the rating will be 0 by default|
|recommend|users who write a review can specify whether they would recommend this article|
|helpfulCount|users can rate each review as helpful|
|unhelpfulCount|users can rate each review as unhelpful|
|fitsurvey|user can rate the fit of the article from 1 to 5, 3 = true to size|

**Search for article review**

A specific review with reviewId: [https://api.zalando.com/article-reviews/{reviewId}](https://api.zalando.com/article-reviews/{reviewId}) 

or 

All reviews of an article with articleId: [https://api.zalando.com/articles/{articleId}/reviews](https://api.zalando.com/articles/{articleId}/reviews) 

### Article reviews summary
[https://api.zalando.com/article-reviews-summaries](https://api.zalando.com/article-reviews-summaries)

This operation gives a summary of reviews per articleModelId for all articles with these information:

|key|description|
|---|---|
|articleModelId||
|averageStarRating|average of star rating from 1 to 5, the rating will be 0 by default|
|numberOfUserReviews|number of reviews for the articleModel|
|numberOfUserRecommendations|number of user who would recommend this article|
|numberOfUserPositiveRecommendations|number of users who rate the review as helpful|
|starRatingDistribution|overview of star rating: number of 1,2,3,4,or 5 stars|
|averagefitsurvey|average of fitsurvey rating from 1 to 5, 3 = true to size|


**Search for article review summary**

A summary of all reviews of an article with articleModelId [https://api.zalando.com/article-reviews-summaries/{articleModelId}](https://api.zalando.com/article-reviews-summaries/{articleModelId})

or

A summary of all reviews of an article with articleId: [https://api.zalando.com/articles/{articleId}/reviews-summary](https://api.zalando.com/articles/{articleId}/reviews-summary)


## Additional infos


### Size rating
Depending on the article there are different size fitting ratings possible from 1 to 5: 
1-2 = too small, short, narrow, ... depending article on size rating
3 = true to size
4-5 = too big, long, wide, ... depending on article size rating

articleReview.articleSizeRatings

|size rating|translations 1 - 5|
|---|---|
|OVERALL|small - big|
|CHEST|narrow - wide|
|SLEEVES|short - long|
|SHOULDERS|narrow - wide|
|LENGTH|short - long|
|LEG_FIT|narrow - wide|
|SHOE_WIDTH|narrow - wide|
|BOOTLEG_WIDTH| |
|HIPS_OR_REAR|narrow - wide|
|CUP_SIZE|small - big|
|CHEST_GIRTH|small - wide|
|COLLAR_SIZE| |