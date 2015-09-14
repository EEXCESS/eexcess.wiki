# Overview

This wiki page summarizes the discussion on the improvement of the query strategy for long tail content, analyses the corresponding challenges and aims to outline a future roadmap.

## The Semantic View of the Query Generation Workflow
(see [Profile Definition](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy) and  [Query Strategy Page](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy) for details as well as [issue 13](https://github.com/EEXCESS/recommender/issues/13) ) 

The clients extract:

- Noun Phrases
- Entities (locations, persons)
- Time
- Keywords

The [profile](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy)  is filled based on the personal preferences of a user (e.g. personalized Noun Phrase, Entity, Time and Keyword selection) and send to the recommender. The recommender creates a query per partner system following a _(not transparently defined) query generation strategy_. The [request and response exchange format]
(https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy)
are the same for the partner recommenders and the federated recommender.



# Problem Setting: 
As discussed in [Chrome Extension Issue 14](https://github.com/EEXCESS/chrome-extension/issues/14) our queries are still to broad because of the following reasons:
1. Profile covers multiple topics
2. Sources do not provide a broad coverage of all topics. Hence there is a fine balance between returning irrelevant results and no results at all.
3. Heterogeneity of the ranking and tuning of partner systems poses a challenge to creating a query. It has been shown that ranking based partner systems with items containing larger text fields provide a better ranking.

**Example:**
The following image shows an example of the query flow: 
![Example of a query flow](http://eexcess.github.io/img/wiki/query-quality-example.png)

We will analyze the challenges above in detail, before discussing the space of possible solutions.

## Profiles cover multiple topics

Profiles are generated based on the history/long term profile of the user, i.e. her interests, and the current context, i.e. the current page. In order to make the profile more specific the page context is narrowed down to the paragraph level. Although the entity extraction quality is quite high, a paragraph contains in general multiple topics. For example, a paragraph on the history of a place will most likely be involved in several historic events (e.g. epochs, wars, visits of important people, changes in geography). Generating a perfect profile out of such a paragraph yields a query containing all events and the place. Given the current query strategy all events and the place will be "OR"ed, resulting in a broad query.

## Sources do not provide a broad coverage of queries.

Given a broad, "OR"ed query of multiple topics does not necessarily imply bad results. It depends on (i) the ranking of the search engine, (ii) the aggregation strategy and (iii) the coverage of the topics in the search engine. 

In combination, the aggregation strategy and the coverage of a search engine can yield to very bad examples. Consider a query consisting of *k* topics. Now assume that search engine A contains items covering all topics, while search engine B contains items covering  only 1 topic. When the results of both are merged without considering the number of items matched, results of both engines end up in the result list although engine A might contain the more relevant results. Now expand the example towards a set of search engines where every engine is specialized in one of the k topics. The aggregated results will be even more diverse and, given the semantic of the query, rather uncontextualised.

### Heterogenity of rankings 

The ranking also plays a crucial role. Consider a boolean search engine searching in all metadata fields of a catalog. Assume further that result item A contains two terms once, while result item B contains one term multiple time. Giving that such things like document frequency are similar, item B will be returned. This can be problematic yielding to uncontextualised results. 

However, while some partner systems provide different ranking functions than others, the query strategy should also change to yield more specific queries and hence better results. 


# Solution Space 

The goal of the improvement is to generate more specific partner queries from a user profile, while still returning results. Precision has to be preferred over recall.

The solution space can be structured into the following parts

1. Source Selection (WP 3)
2. Restrictions of fields to be queried (WP 3)
3. Supporting different kinds of queries (WP 3 + WP 5)
4. Introducing additional structural elements to a profile  (WP3 + WP 5)
5. Explaining the returned results (WP 3)
6. Capturing the paragraph context better (WP 5)

## Source Selection

Source selected tries to select the source which fits best. However, not all cases could be covered. For example, giving a query on `Liestal` source selection must include the KIM Portal. However, a large fraction of items in the KIM Collection are related to Liestal and so the results returned will be unspecific.

## Restrictions of fields to be queried

This seems to be one of the low hanging fruits. A number of wrong results occur due to what i call "term in context disambiguity". Consider the query 

   Klepht OR Armatoloi OR (Ottoman AND Empire) OR Christian OR Greece OR (Murad AND II) OR Balkans OR (Yannis AND Makriyannis) OR (Macedonia AND (region)) OR Thessaly

Here `Christian` is ambiguous since in the [original text](https://en.wikipedia.org/wiki/Greek_War_of_Independence) it refers to the religion, while in the resulting search on KIM it is interpreted as forename (see an [example result item returned](https://www.kgportal.bl.ch/sammlungen#b13a3b95-402a-1c21-72a9-32927f3e7a12)]. The forename also occurs in the "fotograf" field, i.e. who has taken the picture. Excluding such metadata fields in the search can significantly improve the quality (of course recall will drop, but you can not get both). 

## Supporting different kinds of queries

Kinds of queries are for example searching for persons (a single or a group of persons) only, searching for locations only, searching for images only, searching in a particular time frame (e.g. year).

In particular we should distinguish between **semantically different queries**, e.g. persons, locations, time and **restrictions on result types**, e.g. images, videos, only items with an valid date. If a particular partner is not supporting a particular kind of query, the partner will be ignored. 

Ideally we would have
- image search (or media search)
- results with valid date only
- locations and persons
- time span (e.g. years should be sufficient).

_Note:_ This is not to be confused with the search result filtering (by type, by provider, by locations, etc.). This will be implemented additionally in SOME clients (e.g. the Chrome extension). Thus we can not rely on the user to filter the results accordingly but have to do it automatically before it reaches the user.

## Structural Elements

Currently the profile consists of a weighted list of entities, whereas entities are categorized in persons, locations, organizations and general entities. The current structure limits the possible query creation strategies. In order to overcome this, we might need to introduce further elements, for example

- indicating a main topic (resulting in a query like `"Main Topic" AND (Topic_1 OR Topic_2 ...)`)
- groups of topics

_Note_: this would lead to a change in the API (request format), and all current clients would have to be notified if they need to adapt their request. 

## Explaining the returned results

Overall we will not be able to avoid all `odd` results, because the definition of an `odd` result depends on the user. Hence it is important that a users can understand why certain items have been returned. Some kind of KWIC summary of the result would be interesting. 

To illustrate the importance consider the following query:
   
   Klepht OR Armatoloi OR (Ottoman AND Empire) OR Christian OR Greece OR (Murad AND II) OR Balkans OR (Yannis AND Makriyannis) OR (Macedonia AND (region)) OR Thessaly

The query returns 27 results for KIM including a image of [Schloss Wildenstein](https://www.kgportal.bl.ch/sammlungen#4003b715-4f3f-18c8-8ca3-aa908c579c07). It happens because of matching the term "Christian" in the image. 

_Note:_ The feasibility/expressiveness of the explanation also depends on the privacy level. We would go for "as if there were no privacy" first, and then evaluate the influence of the privacy component.

## Capturing the paragraph context better

Paragraphs are differently structured. This is well known from writing styles and can be seen easily when browsing Wikipedia. For example a paragraph on Demographics focuses on numbers and locations, whereas a paragraph on history is organized according to dates and entities. The structure of a paragraph directly influences the kind of query. Hence we should consider the extraction of different paragraph structures and subsequently invoke different kinds of queries on the structure. 

# Testbed
An important next step is to create corresponding test data that allows to compare different strategies. 
That is because all the above mentioned possible solutions are justified, but their impact is not quantifiable yet. A test data set would allow exactly this - to quantify status and effect of changes.  
