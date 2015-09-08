# Overview

This wiki page summarizes the discussion on the improvement of the query strategy for long tail content, analyses the corresponding challenges and aims to outline a future roadmap.

## The Semantic View of the Query Generation Workflow
(see [Profile Definition](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy) and  [Query Strategy Page](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy) for details as well as [issue 13](https://github.com/EEXCESS/recommender/issues/13) ) 

The clients extract:

- Noun Phrases
- Entities (locations, persons)
- Time
- Keywords

The [profile](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy)  is filled based on the personal preferences of a user (e.g. personalized Noun Phrase, Entity, Time and Keyword selection) and send to the recommender. The recommender creates a query per partner system following the [query generation strategy](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy).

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

Profiles are generated based on the history/long term profile of the user, i.e. her interests, and the current context, i.e. the current page. In order to make the profile more specific the page context is narrowed down to the paragraph level. Although the entity extraction quality is quite high, a paragraph contains in general multiple topics. For example, a paragraph on the history of a place will most likely be involved in several historic events (e.g. epochs, wars, visits of important people, changes in geography). Generating a perfect profile out of such a paragraph yields  to a query containing all events and the place. Given the current query strategy all events and the place will be ORed, resulting in a broad query.

## Sources do not provide a broad coverage of queries.

Given a broad, ORed query of multiple topics does not necessarily imply bad results. It depends on (i) the ranking of the search engine, (ii) the aggregation strategy and (iii) the coverage of the topics in the search engine. 

In combination, the aggregation strategy and the coverage of a search engine can yield to very bad examples. Consider a query consisting of *k* topics. No assume that search engine A contains items covering all topics, while search engine B contains items covering  only 1 topic. When the results of both are merged without considering the number of items matched, results of both engines end up in the result list although engine A might contain the more relevant results. Now expand the example towards a set of search engines where every engine is specialized in one of the k topics. The aggregated results will be even more diverse and, given the semantic of the query, rather uncontextualised.

The ranking also plays a cruical role. Consider a boolean search engine searching in all metadata fields of a catalog....TODO - item frequency


# Solution Space 

The goal of the improvement is to generate more specific partner queries from a user profile, while still returning results. Precision has to be preferred over recall.

The solution space can be structured into the following parts

1. Source Selection
2. Restrictions of fields to be queried
3. Supporting different kinds of queries
4. Introduction structural elements to a profile


# Testbed

An important next step is to create corresponding test data that allows to compare different strategies. 
