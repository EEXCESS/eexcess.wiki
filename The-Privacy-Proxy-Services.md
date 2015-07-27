Four types of service are made available on the Privacy Proxy:
- Recommendation
- Logging
- PEAS
- Miscellaneous

# Recommendation services

- **Get registered partners.** This service forwards the request to the Federated Recommender and returns the list of partners currently registered with some statistics. 
 - URL: `{server-url}/eexcess-privacy-proxy-1.0-SNAPSHOT/api/v1/getRegisteredPartners`, 
 - Method: GET, 
 - Input: None, 
 - Output: JSON (see [documentation](Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy#get-the-registered-partners-and-their-statistics)).

- **Get recommendations.** This service forwards the query to the Federated Recommender and return the recommendations.  
 - URL: `{server-url}/eexcess-privacy-proxy-1.0-SNAPSHOT/api/v1/recommend`
 - Method: POST, 
 - Input: JSON (see [documentation](Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy#request-formats)), 
 - Output: JSON (see [documentation](Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy#response-formats)). 

- **Get details.** This service forwards the query to the Federated Recommender and return the detailed results.
 - URL: `{server-url}/eexcess-privacy-proxy-1.0-SNAPSHOT/api/v1/getDetails`, 
 - Method: POST, 
 - Input: JSON (see [documentation](Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy#details-request-format)), 
 - Output: JSON (see [documentation](Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy#details-response-format)). 

# Logging services

This service is used to log on the Privacy Proxy the interaction with the user. It is accessible through `{server-url}/eexcess-privacy-proxy/api/v1/log/{InteractionType}`. All the details are given [here](logging-on-privacy-proxy). 

# PEAS services

You can reach this service by calling `{host}:{port}/eexcess-privacy-proxy/api/v1/disambiguate`. The service is used to suggest DBpedia categories when the user specifies interests on the profile page. It forwards the query to another REST API (hosted by Passau) that does the job and return suggestions of DBpedia-categories. 

`{server-url}/eexcess-privacy-proxy-1.0-SNAPSHOT/api/v1/getCliques`
`{server-url}/eexcess-privacy-proxy-1.0-SNAPSHOT/api/v1/getCoOccurrenceGraph`

# Miscellaneous services

- The service is used to suggest DBpedia categories when the user specifies interests on the profile page. It forwards the query to another REST API (hosted by Passau) that does the job and return suggestions of DBpedia-categories.
`{server-url}/eexcess-privacy-proxy-1.0-SNAPSHOT/api/v1/disambiguate`
`{server-url}/eexcess-privacy-proxy-1.0-SNAPSHOT/api/v1/categorysuggestion`