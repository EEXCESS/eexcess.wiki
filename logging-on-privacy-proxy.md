--- 

**This page is obsolete (and will be deleted soon). The up-to-date documentation can be found [here](https://github.com/EEXCESS/eexcess/wiki/EEXCESS---Logging).**

---

This file describes the logging on privacy-proxy level. It applies for the version deployed on the development server (http://eexcess-dev.joanneum.at/eexcess-privacy-proxy/api/v1/).

The following interactions are currently logged on the privacy proxy (all including a timestamp, origin and ip):
* query (+ whole user profile as shown below)
* activated query (when the user decides to display results of an automatic query executed in the background)
* results (+ weighted query keywords and federated response)
* show/hide extension (+ current url)
* open/close result (+ result url, corresponding query, duration)
* rating (+ resource url, rating value [1|2])
* FacetScape {mode:<"selection" | "deselection" | "include" | "exclude" | "move">,facetName,facetValue,uuid} in separate logfile

_**NOTE: Applications, which do not transmit an "origin"-attribute by default should add it explicitly, either in the request header or in the json-body!**_ (see [log/rview](#logrview) for an example with the "origin"-attribute in the body)


The user profile logged along with a query is basically identical to the [request format of the federated recommender](https://github.com/EEXCESS/documentation/wiki/json-exchange-format#request-format). Depending on the privacy policy, some attributes may not be given.
In addition, the following adaptations are made if the query is sent by the extension:
* the attribute **reason** in the entries of **contextKeywords** is omitted
* an additional attribute **uuid** is added
* an additional attribute **context** is added, which covers the following scenarios:
	* A query is triggered automatically by visiting a web page
	```javascript
"context" : {
	"reason" : "page", // "page" indicates that the search was triggered automatically by visiting a web page
	"context" : "http://en.wikipedia.org/wiki/Loom" // the url of the visited page
}
```
	* A query is triggered automatically by selecting a piece of text
	```javascript
"context" : {
	"reason" : "selection", // "selection" indicates that the search was triggered automatically by a text selection
	"context" : "A loom is a device used to weave cloth" // the selected text
}
```
	* A query is triggered manually
	```javascript
"context" : {
	"reason" : "manual", // "manual" indicates the query is given explicitly by the user
	"context" : "A loom is a device used to weave cloth", // contains a text selection (if any)
	"text" : "weaving" // the actual query
}
```


User Profile example logged along with a query (not all possible attributes present):
```javascript
{
	"history" : [{
			"lastVisitTime" : "1405586857413",
			"title" : "Loom - Wikipedia, the free encyclopedia",
			"typedCount" : 0,
			"url" : "http://en.wikipedia.org/wiki/Loom",
			"visitCount" : 7
		}, {
			"lastVisitTime" : "1405586696229",
			"title" : "Options - EEXCESS",
			"typedCount" : 0,
			"url" : "chrome-extension://hciiebglncblkihpbfmohaihobfhlgpp/options/options.html",
			"visitCount" : 13
		}
	],
	"firstName" : "hilde",
	"lastName" : "maier",
	"gender" : "female",
	"birthDate" : "2013-05-07",
	"address" : {
		"country" : "im nirgendwo",
		"city" : "irgendwo",
		"line1" : "hinterm",
		"line2" : "berg"
	},
	"interests" : [],
	"contextKeywords" : [{
			"weight" : 1,
			"text" : "loom",
		}, {
			"weight" : 0.4673913043478261,
			"text" : "looms",
		}, {
			"weight" : 0.34782608695652173,
			"text" : "shuttle",
		}, {
			"weight" : 0.33695652173913043,
			"text" : "weaving",
		}, {
			"weight" : 0.32608695652173914,
			"text" : "warp",
		}, {
			"weight" : 0.21739130434782608,
			"text" : "shed",
		}, {
			"weight" : 0.20652173913043478,
			"text" : "weft",
		}, {
			"weight" : 0.17391304347826086,
			"text" : "threads",
		}, {
			"weight" : 0.16304347826086957,
			"text" : "heddles",
		}, {
			"weight" : 0.15217391304347827,
			"text" : "weaver",
		}
	],
	"uuid" : "52BD5C8C-C7FA-4BB5-9908-ED382C44AF6A",
	"context" : {
		"reason" : "page",
		"context" : "http://en.wikipedia.org/wiki/Loom" 
	}
}
```

# logging endpoints
The logs for query and result do not require a specific endpoint (samples can be found at the bottom). Other logging endpoints:
* **/log/rating** rating of a resource
* **/log/rview** detail view of a resource opened
* **/log/rclose** detail view of a resource closed
* **/log/show_hide** visibility of the sidebar toggled
* **/log/facetScape** facetScape interaction
* **/log/query_activated** user decided to view results of a query executed in the background

## /log/rating
input:
```javascript
{
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7",
	"rating" : {
		"resource" : "http://europeana.eu/resolve/record/2022350/542DF28412FF874428B9FAB96756B2AE88B3A680",
		"timestamp" : 1404209532893,
		"context" : {
			"query" : "loom"
		},
		"beenRecommended" : true,
		"type" : "rating",
		"annotation" : {
			"@context" : "http://www.w3.org/ns/oa-context-20130208.json",
			"@type" : "oa:Annotation",
			"hasTarget" : {
				"@id" : "http://europeana.eu/resolve/record/2022350/542DF28412FF874428B9FAB96756B2AE88B3A680"
			},
			"hasBody" : {
				"http://purl.org/stuff/rev#rating" : 2,
				"http://purl.org/stuff/rev#minRating" : 1,
				"http://purl.org/stuff/rev#maxRating" : 2
			}
		}
	}
}
```
log entry:  
```
2014-07-01 12:12:12,899 [RATING] [userID:E993A29B-A063-426D-896E-131F85193EB7] [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
{
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7",
	"rating" : {
		"resource" : "http://europeana.eu/resolve/record/2022350/542DF28412FF874428B9FAB96756B2AE88B3A680",
		"timestamp" : 1404209532893,
		"context" : {
			"query" : "loom"
		},
		"beenRecommended" : true,
		"type" : "rating",
		"annotation" : {
			"@context" : "http://www.w3.org/ns/oa-context-20130208.json",
			"@type" : "oa:Annotation",
			"hasTarget" : {
				"@id" : "http://europeana.eu/resolve/record/2022350/542DF28412FF874428B9FAB96756B2AE88B3A680"
			},
			"hasBody" : {
				"http://purl.org/stuff/rev#rating" : 2,
				"http://purl.org/stuff/rev#minRating" : 1,
				"http://purl.org/stuff/rev#maxRating" : 2
			}
		}
	}
}
```

<a href="view"></a>
## /log/rview
input:
```javascript
{
	"resource" : "http://www.econbiz.de/Record/10009492734",
	"timestamp" : 1404209607918,
	"type" : "view",
	"context" : {
		"query" : "loom"
	},
	"beenRecommended" : true,
	"action" : "result-view",
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7",
	"origin" : "WP" // optional, indicates that the request originated from a wordpress-plugin in this case. Should be either specified in the request body (as in this example), or as an additional attribute in the request header.
}
```
log entry:  
```
2014-07-01 12:13:27,958 [RESULT_VIEW] [userID:E993A29B-A063-426D-896E-131F85193EB7] [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
{
	"resource" : "http://www.econbiz.de/Record/10009492734",
	"timestamp" : 1404209607918,
	"type" : "view",
	"context" : {
		"query" : "loom"
	},
	"beenRecommended" : true,
	"action" : "result-view",
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```
Currently, for `log/rview`, there are three values for the "action" parameter (in the context of the Wordpress plugin) in use:
* cited
* image_embedded
* detail_view

## /log/rclose
input:
```javascript
{
	"resource" : "http://www.econbiz.de/Record/10009492734",
	"timestamp" : 1404209607918,
	"type" : "view",
	"context" : {
		"query" : "loom"
	},
	"beenRecommended" : true,
	"id" : 9,
	"duration" : 3451,
	"action" : "result-close",
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```
log entry:  
```
2014-07-01 12:13:31,376 [RESULT_CLOSE] [userID:E993A29B-A063-426D-896E-131F85193EB7] [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
{
	"resource" : "http://www.econbiz.de/Record/10009492734",
	"timestamp" : 1404209607918,
	"type" : "view",
	"context" : {
		"query" : "loom"
	},
	"beenRecommended" : true,
	"id" : 9,
	"duration" : 3451,
	"action" : "result-close",
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```

## /log/show_hide
input ("visible:false" means, the sidebar was turned off at the currentPage):
```javascript
{
	"visible" : false,
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7",
	"currentPage" : "http://en.wikipedia.org/wiki/Loom"
}
```
log entry ("visible:false" means, the sidebar was turned off at the currentPage):  
```
2014-07-01 12:14:27,280 [SHOW_HIDE] [userID:E993A29B-A063-426D-896E-131F85193EB7] [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
{
	"visible" : false,
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7",
	"currentPage" : "http://en.wikipedia.org/wiki/Loom"
}
```

## /log/facetScape
inputs:
```javascript
{
	"mode" : "move",
	"facetName" : "language",
	"facetValue" : null,
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```
```javascript
{
	"mode" : "selection",
	"facetName" : "year",
	"facetValue" : "2013",
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```
```javascript
{
	"mode" : "exclude",
	"facetName" : "provider",
	"facetValue" : null,
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```
```javascript
{
	"mode" : "include",
	"facetName" : "provider",
	"facetValue" : null,
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```
log entries:  
```
2014-07-01 12:15:54,608 [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
	{
		"mode" : "move",
		"facetName" : "language",
		"facetValue" : null,
		"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
	}
```
```
2014-07-01 12:15:57,092 [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
{
	"mode" : "selection",
	"facetName" : "year",
	"facetValue" : "2013",
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```
```
2014-07-01 12:15:59,468 [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
{
	"mode" : "exclude",
	"facetName" : "provider",
	"facetValue" : null,
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```
```
2014-07-01 12:16:55,760 [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
{
	"mode" : "include",
	"facetName" : "provider",
	"facetValue" : null,
	"uuid" : "E993A29B-A063-426D-896E-131F85193EB7"
}
```

## /log/query_activated
input:
```javascript
{
	"uuid" : "52BD5C8C-C7FA-4BB5-9908-ED382C44AF6A",
	"queryData" : {
		"query" : [{
				"weight" : 1,
				"text" : "loom",
				"reason" : "page"
			}, {
				"weight" : 0.4673913043478261,
				"text" : "looms",
				"reason" : "page"
			}, {
				"weight" : 0.34782608695652173,
				"text" : "shuttle",
				"reason" : "page"
			}, {
				"weight" : 0.33695652173913043,
				"text" : "weaving",
				"reason" : "page"
			}, {
				"weight" : 0.32608695652173914,
				"text" : "warp",
				"reason" : "page"
			}, {
				"weight" : 0.21739130434782608,
				"text" : "shed",
				"reason" : "page"
			}, {
				"weight" : 0.20652173913043478,
				"text" : "weft",
				"reason" : "page"
			}, {
				"weight" : 0.17391304347826086,
				"text" : "threads",
				"reason" : "page"
			}, {
				"weight" : 0.16304347826086957,
				"text" : "heddles",
				"reason" : "page"
			}, {
				"weight" : 0.15217391304347827,
				"text" : "weaver",
				"reason" : "page"
			}
		],
		"timestamp" : 1405587568264,
		"context" : {
			"selectedText" : "",
			"url" : "http://en.wikipedia.org/wiki/Loom"
		}
	}
}
```
log entry:
```
2014-07-17 10:59:28,305 [QUERY_ACTIVATED] [userID:52BD5C8C-C7FA-4BB5-9908-ED382C44AF6A] [origin:chrome-extension://hciiebglncblkihpbfmohaihobfhlgpp] [ip:0:0:0:0:0:0:0:1] 
{
	"uuid" : "52BD5C8C-C7FA-4BB5-9908-ED382C44AF6A",
	"queryData" : {
		"query" : [{
				"weight" : 1,
				"text" : "loom",
				"reason" : "page"
			}, {
				"weight" : 0.4673913043478261,
				"text" : "looms",
				"reason" : "page"
			}, {
				"weight" : 0.34782608695652173,
				"text" : "shuttle",
				"reason" : "page"
			}, {
				"weight" : 0.33695652173913043,
				"text" : "weaving",
				"reason" : "page"
			}, {
				"weight" : 0.32608695652173914,
				"text" : "warp",
				"reason" : "page"
			}, {
				"weight" : 0.21739130434782608,
				"text" : "shed",
				"reason" : "page"
			}, {
				"weight" : 0.20652173913043478,
				"text" : "weft",
				"reason" : "page"
			}, {
				"weight" : 0.17391304347826086,
				"text" : "threads",
				"reason" : "page"
			}, {
				"weight" : 0.16304347826086957,
				"text" : "heddles",
				"reason" : "page"
			}, {
				"weight" : 0.15217391304347827,
				"text" : "weaver",
				"reason" : "page"
			}
		],
		"timestamp" : 1405587568264,
		"context" : {
			"selectedText" : "",
			"url" : "http://en.wikipedia.org/wiki/Loom"
		}
	}
}
```

## query log entry
```
2014-07-01 09:47:56,002 [QUERY] [userID:E993A29B-A063-426D-896E-131F85193EB7] [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
{
	"history" : [{
			"lastVisitTime" : "1405586857413",
			"title" : "Loom - Wikipedia, the free encyclopedia",
			"typedCount" : 0,
			"url" : "http://en.wikipedia.org/wiki/Loom",
			"visitCount" : 7
		}, {
			"lastVisitTime" : "1405586696229",
			"title" : "Options - EEXCESS",
			"typedCount" : 0,
			"url" : "chrome-extension://hciiebglncblkihpbfmohaihobfhlgpp/options/options.html",
			"visitCount" : 13
		}
	],
	"firstName" : "hilde",
	"lastName" : "maier",
	"gender" : "female",
	"birthDate" : "2013-05-07",
	"address" : {
		"country" : "im nirgendwo",
		"city" : "irgendwo",
		"line1" : "hinterm",
		"line2" : "berg"
	},
	"interests" : [],
	"contextKeywords" : [{
			"weight" : 1,
			"text" : "loom",
			"reason" : "page"
		}, {
			"weight" : 0.4673913043478261,
			"text" : "looms",
			"reason" : "page"
		}, {
			"weight" : 0.34782608695652173,
			"text" : "shuttle",
			"reason" : "page"
		}, {
			"weight" : 0.33695652173913043,
			"text" : "weaving",
			"reason" : "page"
		}, {
			"weight" : 0.32608695652173914,
			"text" : "warp",
			"reason" : "page"
		}, {
			"weight" : 0.21739130434782608,
			"text" : "shed",
			"reason" : "page"
		}, {
			"weight" : 0.20652173913043478,
			"text" : "weft",
			"reason" : "page"
		}, {
			"weight" : 0.17391304347826086,
			"text" : "threads",
			"reason" : "page"
		}, {
			"weight" : 0.16304347826086957,
			"text" : "heddles",
			"reason" : "page"
		}, {
			"weight" : 0.15217391304347827,
			"text" : "weaver",
			"reason" : "page"
		}
	],
	"uuid" : "52BD5C8C-C7FA-4BB5-9908-ED382C44AF6A"
}
```

## result log entry
```
2014-07-01 09:47:57,706 [RESULT] [userID:E993A29B-A063-426D-896E-131F85193EB7] [origin:chrome-extension://lpelppibhjnlojepdlfpcdolbflghcfe] [ip:132.231.111.197]
{
	"results" : [{
			"provider" : "mendeley",
			"id" : "bafa34c5-b28f-33ca-8190-2304fe4d0f15"
		}, {
			"provider" : "mendeley",
			"id" : "0d42bc58-32e4-3cea-869d-cf6d23339673"
		}, {
			"provider" : "mendeley",
			"id" : "db619daf-2080-3b10-9ef1-8ae1eafe6b19"
		}, {
			"provider" : "mendeley",
			"id" : "3a50dd56-c5d6-34a4-bbed-c0711dc76da8"
		}, {
			"provider" : "mendeley",
			"id" : "c73f8232-d58f-396f-a29a-6b2f3ed665ff"
		}, {
			"provider" : "mendeley",
			"id" : "4abfd690-897b-3a3e-b7fb-ba645cd09428"
		}, {
			"provider" : "mendeley",
			"id" : "1e34c4f1-0d7b-31a9-bd05-aa427da1913b"
		}, {
			"provider" : "mendeley",
			"id" : "a2cd10c7-a885-3a15-9542-4087a3a9b022"
		}, {
			"provider" : "mendeley",
			"id" : "f92abe09-74e2-3832-82cd-09d4c035c60d"
		}, {
			"provider" : "mendeley",
			"id" : "53c12934-68c2-33ba-b43c-e9c50b95831c"
		}
	],
	"query" : [{
			"weight" : 1,
			"text" : "loom",
			"reason" : "page"
		}, {
			"weight" : 0.4673913043478261,
			"text" : "looms",
			"reason" : "page"
		}, {
			"weight" : 0.34782608695652173,
			"text" : "shuttle",
			"reason" : "page"
		}, {
			"weight" : 0.33695652173913043,
			"text" : "weaving",
			"reason" : "page"
		}, {
			"weight" : 0.32608695652173914,
			"text" : "warp",
			"reason" : "page"
		}, {
			"weight" : 0.21739130434782608,
			"text" : "shed",
			"reason" : "page"
		}, {
			"weight" : 0.20652173913043478,
			"text" : "weft",
			"reason" : "page"
		}, {
			"weight" : 0.17391304347826086,
			"text" : "threads",
			"reason" : "page"
		}, {
			"weight" : 0.16304347826086957,
			"text" : "heddles",
			"reason" : "page"
		}, {
			"weight" : 0.15217391304347827,
			"text" : "weaver",
			"reason" : "page"
		}
	]
}
``` 

### Using curl
During the developement process it is sometimes desired to test the API without writing actual code. In these cases `curl` can be used like this:
```
curl -v -H "Accept: application/json" -H "origin: WP" -H "Content-Type: application/json" -d \
'{ \
	"resource":"http://www.econbiz.de/Record/10009492734", \
	"timestamp":1404209607918, \
	"type":"view", \
	"context":{ \
		"query":"loom" \
	}, \
	"beenRecommended":true, \
	"action":"cited", \
	"uuid":"E993A29B-A063-426D-896E-131F85193EB7" \
}' \
http://<host>:<port><path><logging endpoint>
```
Where `<host>`,`<port>`, `<path>` and `<logging endpoint>` must be replaced by actual values. The `-v` switch makes the output verbose. This is required, because, if the request has been processed correctly, no output appears without this flag. The `-v` flag causes `curl` to print  (among other information) the HTTP status. When the status is equal to `HTTP/1.1 200 OK` things worked as expected, otherwise they didn't. This request adds the "origin"-attribute to the request header ("origin:WP" - the request originated from the **W**ordpress-**P**lugin [**WP**]. An alternative way would be to add it to the request body:
```
curl -v -H "Accept: application/json" -H "Content-Type: application/json" -d \
'{ \
	"resource":"http://www.econbiz.de/Record/10009492734", \
	"timestamp":1404209607918, \
	"type":"view", \
	"context":{ \
		"query":"loom" \
	}, \
	"beenRecommended":true, \
	"action":"cited", \
	"uuid":"E993A29B-A063-426D-896E-131F85193EB7", \
	"origin":"GDOCS"
}' \
http://<host>:<port><path><logging endpoint>
```
In this case, "GDOCS" indicates that the request originated from a Google-Docs-Addon.


# New logging format

The format described in the following will replace the one mentioned above. The following interactions are currently logged on the Privacy Proxy (all including a timestamp, userID and origin):
* query/details query sent by the client (+ whole user profile as shown below)
* response/details response from the federated recommender (+ weighted query keywords, federated response and queryID)
* open/close a module (+ name and optionally duration)
* iteration with an item:
    - open/close the item (+ documentBadge, queryID and optionally duration)
    - cite the item (as image, text or hyperlink and queryID)
    - rating (+ documentBadge, rating value and queryID)


Two types of logging is done on the Privacy Proxy. Queries and responses are logged in an implicit way (i.e., the privacy proxy logs all queries and answer that it forwards). All other information are logged by calling specific APIs offered by the Privacy Proxy.

## Explicit logging

APIs are provided by the Privacy Proxy to logged user activity on the client side. Developers need to user these specific logging endpoints.
* **/log/moduleOpened** module opened by the user
* **/log/moduleStatisticsCollected** logs collected by a module
* **/log/moduleClosed** module closed by the user
* **/log/itemOpened** items opened by the user
* **/log/itemClosed** items closed by the user
* **/log/itemCitedAsImage** items are cited in a document as an image
* **/log/itemCitedAsText** items are cited in a document as an text
* **/log/itemCitedAsHyperlink** items are cited in a document as an hyperlink
* **/log/itemRated** rating of an item

### Log entry

Explicit APIs log data following this format: 

```
{
	"interactionType": "query",
	"timestamp": 1234567890, 
	"IP": "132.231.111.197",
	"origin": {
		"userID": E993A29B-A063-426D-896E-131F85193EB7, 
		"clientType": "EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "facetScape"
	}, 
	"content": { … }
}
```

The attribute _interactionType_ is the name of the endpoint and thus, 9 values are available _moduleOpened_, _moduleStatisticsCollected_, _moduleClosed_, _itemOpened_, _itemClosed_, _itemCitedAsImage_, _itemCitedAsText_, _itemCitedAsHyperlink_ and _itemRated_.

The attribute _timestamp_ corresponds to the time when logs are written on the Privacy Proxy.

The attribute _IP_ is the IP address of the Client.

The attribute _origin_ is sent by users in input messages.

The attribute _content_ is different for each endpoint and defined by input messages. Examples are given bellow.

### /log/moduleOpened

Input:
```
{
	"origin": {
		"userID": "E993A29B-A063-426D-896E-131F85193EB7", 
		"clientType": “EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "dashboard"
	}, 
	"content": {
		"name": "facetScape"
	}
}
```

The attribute _name_ corresponds to the name of the module that was opened on the client. This attribute is different than the attribute _module_ in _origin_. This attribute _module_ in origin_ corresponds to the module from where the new module was opened. In the example above, the module _facetScape_ was opened from the module _dashboard_.

### /log/moduleStatisticsCollected

Input:
```
{
	"origin": {
		"userID": "E993A29B-A063-426D-896E-131F85193EB7", 
		"clientType": “EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "dashboard"
	}, 
	"content": {...}
}
```

The attribute _content_ has no specific structure. Developers can send data as they want.

### /log/moduleClosed

Input:
```
{
	"origin": {
		"userID": "E993A29B-A063-426D-896E-131F85193EB7", 
		"clientType": “EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "dashboard"
	}, 
	"content": {
		"name": "facetScape",
		"duration": 44 /* optional */
	}
}
```

The attribute _duration_ is a non-negative integer value expressed in milliseconds.

### /log/itemOpened

Input:
```
{
	"origin": {
		"userID": "E993A29B-A063-426D-896E-131F85193EB7", 
		"clientType": “EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "dashboard"
	}, 
	"content": {
		"queryID": 112354,
		"documentBadge":{
			"id": "sl23394330",
			"uri": "http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23394330&s=BEP&v=eexcess&w=EEXCESS",
			"provider": "Wissenmedia"
		}
	}
}
```

The attribute _documentBadge_ identifies uniquely an item. It is composed of 3 elements: an ID, and a URI and the provider.

### /log/itemClosed

Input:
```
{
	"origin": {
		"userID": "E993A29B-A063-426D-896E-131F85193EB7", 
		"clientType": “EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "dashboard"
	}, 
	"content": {
		"queryID": 112354,
		"documentBadge":{
			"id": "sl23394330",
			"uri": "http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23394330&s=BEP&v=eexcess&w=EEXCESS",
			"provider": "Wissenmedia"
		},
		"duration": 44 /* optional */
	}
}
```

The attribute _queryID_ was generated by the Privacy Proxy when it receives first the user request (see implicit logging bellow). This ID was then returned to the user when the Privacy Proxy forwarded the response from the Federated Recommender to the user. 

The attribute _duration_ is a non-negative integer value expressed in milliseconds.

### /log/itemCitedAsImage

Input:
```
{
	"origin": {
		"userID": "E993A29B-A063-426D-896E-131F85193EB7", 
		"clientType": “EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "dashboard"
	}, 
	"content": {
		"queryID": 112354,
		"documentBadge":{
			"id": "sl23394330",
			"uri": "http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23394330&s=BEP&v=eexcess&w=EEXCESS",
			"provider": "Wissenmedia"
		}
	}
}
```

### /log/itemCitedAsText

Input:
```
{
	"origin": {
		"userID": "E993A29B-A063-426D-896E-131F85193EB7", 
		"clientType": “EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "dashboard"
	}, 
	"content": {
		"queryID": 112354,
		"documentBadge":{
			"id": "sl23394330",
			"uri": "http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23394330&s=BEP&v=eexcess&w=EEXCESS",
			"provider": "Wissenmedia"
		}
	}
}
```

### /log/itemCitedAsHyperlink

Input:
```
{
	"origin": {
		"userID": "E993A29B-A063-426D-896E-131F85193EB7", 
		"clientType": “EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "dashboard"
	}, 
	"content": {
		"queryID": 112354,
		"documentBadge":{
			"id": "sl23394330",
			"uri": "http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23394330&s=BEP&v=eexcess&w=EEXCESS",
			"provider": "Wissenmedia"
		}
	}
}
```

### /log/itemRated

Input:
```
{
	"origin": {
		"userID": "E993A29B-A063-426D-896E-131F85193EB7", 
		"clientType": “EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "dashboard"
	}, 
	"content": {
		"queryID": 112354,
		"documentBadge": {
			"id": "sl23394330",
			"uri": "http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23394330&s=BEP&v=eexcess&w=EEXCESS",
			"provider": "Wissenmedia"
		},
		"annotation": {
			"@context" : "http://www.w3.org/ns/oa-context-20130208.json",
			"@type" : "oa:Annotation",
			"hasBody" : {
				"http://purl.org/stuff/rev#rating" : 2,
				"http://purl.org/stuff/rev#minRating" : 1,
				"http://purl.org/stuff/rev#maxRating" : 2
            		}
		}
	}
}
```

## Implicit logging

### Queries sent by users

Messages received by the Privacy Proxy from the client are logged as they are (no attributes are removed or filtered). Besides, for each request, a queryID is generated and added to the message with the timestamp. A request contains the query along with the user profile. A detailed format of this message is available [here](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy#request-formats). However, some attributes might be empty as, on the client side, users can decide their privacy policy.

### Responses returned by the federated recommender

Responses received from the Federated Recommender are logged on the Privacy Proxy. A timestamp and the queryID previously generated are added to the response. A detailed format of the response is available [here](https://github.com/EEXCESS/eexcess/wiki/Request-and-Response-format-for-call-to-federated-recommender-and-privacy-proxy#query-response-format).

### Log entry

For both cases (request and response), the log entry has this current format where _content_ value is _queryID_ together with either the request or the response.

```
{
	"interactionType": "query",
	"timestamp": 1234567890, 
	"IP": "132.231.111.197",
	"origin": {
		"userID": E993A29B-A063-426D-896E-131F85193EB7, 
		"clientType": "EEXCESS - Google Chrome Extension", 
		"clientVersion": "2beta", 
		"module": "facetScape"
	}, 
	"content": {
		...,
		"queryID": "112232"
	}
}
```

## Library

To make easier to use, a javascript library was developed. This library is accessible in "c4" (LOGconnector.js file).

