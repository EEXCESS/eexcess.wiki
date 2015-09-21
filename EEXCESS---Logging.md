# Overview

The format described in the following will replace the old logging format mentioned [here](https://github.com/EEXCESS/eexcess/wiki/logging-on-privacy-proxy). The following interactions can be logged on the Privacy Proxy (all including a timestamp, userID and origin):

* query/details query sent by the client (+ whole user profile as shown below)
* response/details response from the federated recommender (+ weighted query keywords, federated response and queryID)
* open/close a module (+ name and optionally duration)
* Interactions with an item:
    - open/close an item (+ documentBadge, queryID and optionally duration)
    - cite an item (as image, text or hyperlink and queryID)
    - rate an item (+ documentBadge, rating value and queryID)

Two types of logging are performed on the Privacy Proxy.
 
1. Queries and responses are logged _implicitly_. This means, the Privacy Proxy logs all queries and responses that it forwards. This also applies to details-queries and details-responses.  
2. All other information is logged by _explicitly_ calling methods of the logging-API provided by the Privacy Proxy. These endpoints are:
    - **/log/moduleOpened** module opened by the user
    - **/log/moduleStatisticsCollected** logs collected by a module
    - **/log/moduleClosed** module closed by the user
    - **/log/itemOpened** items opened by the user
    - **/log/itemClosed** items closed by the user
    - **/log/itemCitedAsImage** items are cited in a document as an image
    - **/log/itemCitedAsText** items are cited in a document as an text
    - **/log/itemCitedAsHyperlink** items are cited in a document as an hyperlink
    - **/log/itemRated** rating of an item

Notes:
- A **module** refers to any self-contained component on the client, which allows user interactions. For example: _SearchResultList_, _Dashboard_, _Facetscape_, etc.
- An **item** refers to any resource delivered by the EEXCESS-framework

## Important attributes

In the query and response format between a client and the Privacy Proxy, there are three attributes that are particularly important for the logging functionality. Developers are required to provide these attributes when they send queries or make calls to the logging endpoints:
* **origin** An object, identifying the client, module and user. **Required for all queries and calls to logging endpoints.**
    - `clientType`: A String that identifies the client.  
For example: "EEXCESS - Google Docs Plugin", "EEXCESS - Moodle Plugin", "EEXCESS - WordPress Plugin", etc. You are free to choose the name of your client.
    - `clientVersion`: A String for versioning the client. 
    - `module`: A String that identifies the module.  
One of `{"SearchResultList", "Dashboard", "Facetscape", "QueryCrumbs"}`
    - `userID`: A string that identifies the user.  
To generate a globally unique ID for a user, compute a hash of (`clientType` + `something that identifies a user on your client`)
```javascript
"origin": {
    "clientType": "EEXCESS - Google Chrome Extension",
    "clientVersion": "2.0",
    "module": "SearchResultList",
    "userID": "E993A29B-A063-426D-896E-131F85193EB7"
}
```

* **queryID** A string identifying the query. The `queryID` is generated on the Privacy Proxy and returned as an attribute in the response format. **Required for detailed-queries and calls to logging-endpoints.**

```javascript
"queryID": "A33B29B-BC67-426B-786D-322F85182DA6"
```

* **loggingLevel** An integer, specifying if the query should be logged. **Optional for all queries.**

```javascript
/* If the attribute is not provided or the value is set to 0, the query and response will be logged by default.*/
/* Logging can be disabled by explicitly setting loggingLevel = 1*/
"loggingLevel": 0
```

Client-developers *need to* provide a static `origin`-object for each module they use and include this object in all queries and logging-calls.  
Client-developers *need to* keep track of the `queryID` returned in the response to each query. It must be included in all detailed-queries and logging-calls.  
Client-developers *can* include `loggingLevel` in the query format to suppress implicit logging of queries.


## Query Format

## Response Format

# Logging-API

## Information required on the client

## Client-side

## Server-side