*Overview*

This wiki page summarizes the discussion on the improvement of the query strategy for long tail content, analyses the corresponding challenges and aims to outline a future roadmap.

* The Semantic View of the Query Generation Workflow*
(see [Profile Definition](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy) and  [Query Strategy Page](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy) for details as well as [issue 13](https://github.com/EEXCESS/recommender/issues/13) ) 

The clients extract:

- Noun Phrases
- Entities (locations, persons)
- Time
- Keywords

The [profile](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy)  is filled based on the personal preferences of a user (e.g. personalized Noun Phrase, Entity, Time and Keyword selection) and send to the recommender. The recommender creates a query per partner system following the [query generation strategy](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy).

* Problem Setting: *
As discussed in [Chrome Extension Issue 14](https://github.com/EEXCESS/chrome-extension/issues/14) our queries are still to broad because of the following reasons:
1. Queries cover multiple topics
2. Sources do not provide a broad coverage of all topics. Hence there is a fine balance between returning irrelevant results and no results at all.
3. Heterogeneity of the ranking and tuning of partner systems poses a challenge to creating a query. It has been shown that ranking based partner systems with items containing larger text fields provide a better ranking.

*** Example: *** 
The following image shows an example of the query flow: 
![Example of a query flow](http://eexcess.github.io/img/wiki/query-quality-example.png)

* Solution Space *
