# Overview

This section describes the request and response formats used between the client and Privacy Proxy and between the Privacy Proxy and the Federated Recommender. As a client-developer, you should design your application to only query the Privacy Proxy, which then forwards the requests to the Federated Recommender.

* [Format to interact with the Federated Recommender](#format-to-interact-with-the-federated-recommender)
    - [Query Format](#query-format)
    - [Response Format](#response-format)
    - [Details Query Format](#details-query-format)
    - [Details Response Format](#details-response-format)
    - [Registered Partners Format](#registered-partners-format)
* [Format to interact with the Privacy Proxy (PP)](#format-to-interact-with-the-privacy-proxy)
    - [PP Query Format](#pp-query-format)
    - [PP Response Format](#pp-response-format)
    - [PP Details Query Format](#pp-details-query-format)
    - [PP Details Response Format](#pp-details-response-format)
    - [PP Registered Partners Format](#pp-registered-partners-format)
* [Interactively inspecting the Response](#interactively-inspecting-the-response)

# Format to interact with the Federated Recommender

Notes:
* In principle all fields are optional, and can be either not sent or left blank.

The Federated Recommender provides an API at

`http://{SERVER}/eexcess-federated-recommender-web-service-1.0-SNAPSHOT/recommender`

and accepts parameters as `application/json`. There are the following endpoints available:
* **/recommend** Receives a query and returns a list of results collected from the registered partners   
Method: POST  
Input format: [Query Format](#query-format)   
Output format: [Response Format](#response-format)

* **/getDetails** Receives a list of resource identifiers and returns a list of additional information on each of the resources.  
Method: POST  
Input format: [Details Query Format](#details-query-format)  
Output format: [Details Response Format](#details-response-format)

* **/getRegisteredPartners** Returns a list of registered Partner Providers  
Method: POST  
Input format: -  
Output format: [Registered Partners Format](#registered-partners-format)

* **/getPartnerFavIcon?partnerId={systemID}** Get the favIcons of the partners  
Method: GET  
Input Format: {systemID} = the partner's system ID which can be retrieved by calling `/getRegisteredPartners`  
Output Format: `image/png`

* **/getPreviewImage?type={type}** Get the EEXCESS preview images if the media is not available  
Method: GET  
Input Format: {type} is one of {'other', 'unknown', 'text', 'audio', '3d', 'image', 'video'}  
Output Format: `image/png`

## Query Format
POST: http://{SERVER}/eexcess-federated-recommender-web-service-1.0-SNAPSHOT/recommender/recommend
application/json
```javascript
{
   /*List of selected partners for this query. */
   /*If the list is empty all registered partners, except if source selection is switched on, are queried. May be left empty.*/
   /*Considered is only the SystemID of the given partnerbadge which has to be unique.*/
   /*Datatype: PartnerBadge*/
   "partnerList":[
      {
         /*System ID of the partner. Has to be unique in the system.*/
         /*Datatype: String*/
         "systemId":"Europeana"
      }
   ],
   /*List of Partners that are "protected" by a partnerKey to query them. May be left empty.*/
   /*Datatype: PartnerBadge.*/
   "protectedPartnerList":[
         {
         /*System ID of the partner. Has to be unique in the system.*/
         /*Datatype: String*/
         "systemId":"Europeana"
         /*Partner Key of the partner.*/
         /*Datatype: String*/
         "partnerKey":"ycz!djklasnbm2ia"
         }
   ],
   /* AgeRange of the user: child (0), young adult (1) or adult (2). May be left empty (default is 2).*/
   /*Datatype: Integer*/
   "ageRange":2,
   /*Amount of items the result should return. Default is 10*/
   /*Datatype: Integer*/
   "numResults":10,
   /*Gender of the User. May be left empty.*/
   /*Datatype: String*/
   "gender":"female",
   /*Address of the User. May be left empty.*/
   /*Datatype: Address*/ 
   "address":{
      /*Country of the user. May be left empty.*/
      /*Datatype: String*/
      "country":"testcountry",
      /*City of the user. May be left empty.*/
      /*Datatype: String*/
      "city":"testcity"
   },
   /*Time range of the query if supported by the partners search engine. May be left empty.*/
   /*Datatype: TimeRange*/
   "timeRange":{
      /*Start date of the query*/
      /*Datatype: String*/
      "start":"1980",
      /*End date of the query*/
      /*Datatype: String*/
      "end":"2000"
   },
   /*Spoken language of the user. Partners that don't support the language will be left out. May be left empty.*/
   /*Datatype: Language*/
   "languages":[
      {
         /*Language in iso format.*/
         /*Datatype: String*/
         "iso2":"de",
         /*Level of competence for weighting.*/
         /*Datatype: Double*/
         "languageCompetenceLevel":0.1
      },
      {
         "iso2":"en",
         "languageCompetenceLevel":0.1
      }
   ],
   /*List of Partners that are "protected" by a partnerKey to query them. May be left empty.*/
   /*Datatype: PartnerBadge*/
   "userCredentials":[
      {
         /*System ID of the partner. Has to be unique in the system.*/
         /*Datatype: String*/
         "systemId":"Wissenmedia",
         /*Login name*/
         /*Datatype: String*/
         "login":"me@partner.x",
         /*Security Token or password*/
         /*Datatype: String*/
         "securityToken":"sdjalkej21!#"
      }
   ],
   /*The actual query terms. At least one has to be there*/
   /*Datatype: Contextkeyword*/
   "contextKeywords":[
      {
         /*Keyword or phrase, phrases might be handled differently depending on the partner (as conjunctive query).*/
         /*Datatype: String*/
         "text":"women",
         /*type of the entity (person, location, organization, misc) [optional] */
         /*Datatype: String*/
         "type":"misc",
         /*Uri of the entity [optional]*/
         /*Datatype: String*/
         "uri":"http://dbpedia.com/resource/woman",
         /* Indicator, if the keywordt is a main topic */
         /* Datatype:Boolean */
		"isMainTopic":false
      }
   ],
   /*The context of the given contextkeywords. May be left empty.*/
   /*Datatype: Context*/
   "context":{
      /*Reason for the query generation. Might be automaticly extraced or manualy entered.*/
      /*Datatype: String*/
      "reason":"manual",
      /*Additional value. E.g. the Page from which the query was generated*/
      /*Datatype: String*/
      "value":"www.wikipedia.at"
   },
   /*Interests of the user. Might be added to the query depending on the used query formulation algorithms. May be left empty.*/
   /*Datatype: Interest*/
   "interests":[
      {
         /*Entered interest text*/
         /*Datatype: String*/
         "text":"text",
         /*User might give a weight to the interest. May be left empty.*/
         /*Datatype: String*/
         "weight":0.1,
         /*User might give a confidence of the competence level. May be left empty.*/
          /*Datatype: String*/
         "confidence":0.1,
         /*User might give a competence level. May be left empty.*/
         /*Datatype: Double*/
         "competenceLevel":0.1
         /*Possible source of the interest. May be left empty.*/
         /*Datatype: String*/,
         "source":"source",
         /*Possible URI to the interest*/
         /*Datatype: String*/
         "uri":"http://dsjkdjas.de"
      },
      {
         "text":"text2",
         "weight":0.2,
         "confidence":0.2,
         "competenceLevel":0.2,
         "source":"source2",
         "uri":"http://google.de"
      }
   ],
   /*Preferences of the user. Here a frontend or the user itself can state preferences about the returned content of the system. Depending on the ranking algorithm the corresponding content might be boosted within the result list or filtered. */
   /*Datatype: FeatureVector*/
   "preferences":{
         "text": 0.0,
         "video": 0.0,
         "picture": 43.0,
         "openLicence": 0.0,
         "expertLevel": 0.0}

}
```
## Response Format
```javascript
{
   /*Might contain further information how the system generated the given result list*/
    /*Datatype: String*/
   "provider":"federated",
   /*Amout of returned results*/
    /*Datatype: Integer*/
   "totalResults":10,
   /*Contains information which partner returned results and why if it didn't return results*/
   /*Datatype:  PartnerResponseState*/
   "partnerResponseState":[
      {  
         /*The unique system id of the partner.*/
         /*Datatype:  String*/
         "systemID":"Deutsche Digitale Bibliothek",
         /*Returns if the partner had some error.*/
         /*Datatype:  Boolean*/
         "success":false,
         /*Errormessage of the system if there was some error.*/
         /*Datatype:  String*/
         "errorMessage":"Waited too long for partner system 'Deutsche Digitale Bibliothek' to respond 2972 ms "
      },
      {
         "systemID":"Europeana",
         "success":true
      },
      {
         "systemID":"Wikipedia-Local",
         "success":false,
         "errorMessage":"Waited too long for partner system 'Wikipedia-Local' to respond 2972 ms "
      },
      {
         "systemID":"Wissenmedia",
         "success":true
      },
      {
         "systemID":"Mendeley",
         "success":true
      },
      {
         "systemID":"ZBW",
         "success":false,
         "errorMessage":"Timeout"
      },
      {
         "systemID":"KIMPortal",
         "success":true
      }
   ],
   /*Returned Results of the partner systems aggregated in one list.*/
   /*Datatype: Result*/
   "result":[
      {  
         /*Group of too similar results that didn't end up in the result list for that reason.*/
         /*Datatype: Result*/
         "resultGroup":[
            {
               "documentBadge":{
                  "id":"sl23394330",
                  "uri":"http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23394330&s=BEP&v=eexcess&w=EEXCESS",
                  "provider":"Wissenmedia"
               },
               "mediaType":"unknown",
               "previewImage":"http://service.wissens-server.com/wissensserver/media/?a=v&c=file-system&v=ws-mediensuche&reswidth=98&resheight=98&width=100&height=100&origin=center&border=1x1&background=FAFAFA&bordercolor=ddd&u=jadis/incoming/1569868.jpg",
               "title":"Computer",
               "description":"ComputerComputer [kɔmˈpjuːtər; englisch, zu to compute »(be)rechnen«, von lateinisch computare] der, -s/-, Rechner, Datenverarbeitungsanlage, Abkürzung DVA, elektronisch arbeitende Einrichtung, die Probleme dadurch löst, dass sie...",
               "date":"2014-04-28T07:55:00Z",
               "language":"de",
               "licence":"restricted"
            }
         ],
         /*The indentifier of the document.*/
         /*Datatype: DocumentBadge*/
         "documentBadge":{
            /*Document identifier*/
            /*Datatype: String*/
            "id":"sl23394330",
            /*Uri of the document*/
            /*Datatype: String*/
            "uri":"http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23394330&s=BEP&v=eexcess&w=EEXCESS",
            /*Source which produced the result./
            /*Datatype: String*/
            "provider":"Wissenmedia"
         },
         /*Media type like image or video and so on.*/
         /*Datatype: String*/
         "mediaType":"unknown",
         /*Link to a previewimage if avaiable.*/
         /*Datatype: String*/
         "previewImage":"http://service.wissens-server.com/wissensserver/media/?a=v&c=file-system&v=ws-mediensuche&reswidth=98&resheight=98&width=100&height=100&origin=center&border=1x1&background=FAFAFA&bordercolor=ddd&u=jadis/incoming/1569868.jpg",
         /*Title of the document.*/
         /*Datatype: String*/
         "title":"Computer",
         /*Description or snippet of the document.*/
         /*Datatype: String*/
         "description":"ComputerComputer [kɔmˈpjuːtər; englisch, zu to compute »(be)rechnen«, von lateinisch computare] der, -s/-, Rechner, ...",
         /*Date of the document dependent on which date the source has in the.*/
         /*Datatype: String*/
         "date":"2014-04-28T07:55:00Z",
         /*Language of the document, should be in ISO 639-1 format*/
         /*Datatype: String*/
         "language":"de",
         /*Licence of the given document*/
         /*Datatype: String*/
         "licence":"restricted"
      },
      {
         "resultGroup":[

         ],
         "documentBadge":{
            "id":"/9200386/BibliographicResource_3000095846216",
            "uri":"http://europeana.eu/resolve/record/9200386/BibliographicResource_3000095846216",
            "provider":"Europeana"
         },
         "mediaType":"unknown",
         "previewImage":"http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fbsb0mdz-upload.bsb.lrz.de%2F%7Eeuropeana%2Fbsb11072436%2Fdownload%2Fthumbs%2Fbsb11072436_00023.jpg&size=LARGE&type=TEXT",
         "title":"The works of Lord Byron complete in one volumeThe works",
         "date":"unknown",
         "language":"de",
         "licence":"http://www.europeana.eu/rights/out-of-copyright-non-commercial/"
      },
      {
         "resultGroup":[

         ],
         "documentBadge":{
            "id":"DIST_000004550",
            "uri":"http://www.kim.bl.openinteractive.ch/sammlungen#6a06900a-68fa-4d5f-82d5-6290264cafaa",
            "provider":"KIMPortal"
         },
         "mediaType":"unknown",
         "previewImage":"https://kgapi.bl.ch/media/kim-collect/resources/images/thumbs/6a06900a-68fa-4d5f-82d5-6290264cafaa_0001.jpg",
         "title":"Fotografie, Zeichnung von Georg Herwegh (Foto)",
         "description":"Burg (oder Stadteingang) über Mauer und Fels. Davor freies Feld mit Bauer, Kuh und Ziege. Im Hintergrund ein rosses Kreuz. Auf der Rückseite handschriftlicher Eintrag .....",
         "date":"unknown",
         "language":"de",
         "licence":"\n\t\t\t\t\t\t\t    http://creativecommons.org/licenses/by-nc-sa/4.0/\n\t\t\t\t\t\t\t"
      },
      {
         "resultGroup":[

         ],
         "documentBadge":{
            "id":"/9200386/BibliographicResource_3000044999678",
            "uri":"http://europeana.eu/resolve/record/9200386/BibliographicResource_3000044999678",
            "provider":"Europeana"
         },
         "mediaType":"unknown",
         "previewImage":"http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fbsb0mdz-upload.bsb.lrz.de%2F%7Eeuropeana%2Fbsb10745363%2Fdownload%2Fthumbs%2Fbsb10745363_00027.jpg&size=LARGE&type=TEXT",
         "title":"The Works of Lord Byron complete in one volumeThe works",
         "date":"unknown",
         "language":"de",
         "licence":"http://www.europeana.eu/rights/out-of-copyright-non-commercial/"
      },
      {
         "resultGroup":[

         ],
         "documentBadge":{
            "id":"10001571124",
            "uri":"http://www.econbiz.de/Record/10001571124",
            "provider":"ZBW"
         },
         "mediaType":"unknown",
         "title":"Frauen - Technik - Evaluation : Frauenförderung als Qualitätskriterium in technisch-naturwissenschaftlichen Studiengängen; Bonn, 6./7. Juli 2000 ; [diese Publikation ist im Rahmen des Projektes Qualitätssicherung entstanden]",
         "date":"2001",
         "language":"de",
         "licence":"restricted"
      },
      {
         "resultGroup":[

         ],
         "documentBadge":{
            "id":"34a40c2f-7850-365a-af5b-1253dfc0e028",
            "uri":"http://www.mendeley.com/research/critique-lovelace-metaanalysis",
            "provider":"mendeley"
         },
         "mediaType":"unknown",
         "title":"Critique of Lovelace Meta-Analysis",
         "date":"2007",
         "language":"unknown",
         "licence":"https://creativecommons.org/licenses/by/3.0/legalcode"
      },
      {
         "resultGroup":[

         ],
         "documentBadge":{
            "id":"DIST_000003457",
            "uri":"http://www.kim.bl.openinteractive.ch/sammlungen#9ef343c7-aa70-487f-bcbe-64a5bdf1affa",
            "provider":"KIMPortal"
         },
         "mediaType":"unknown",
         "title":"Notizbuch",
         "description":"Notizbuch (kleinformatig), brauner Ledereinband und goldener Verschluss. Text auf 52 Seiten.",
         "date":"unknown",
         "language":"de",
         "licence":"\n\t\t\t\t\t\t\t    http://creativecommons.org/licenses/by-nc-sa/4.0/\n\t\t\t\t\t\t\t"
      },
      {
         "resultGroup":[

         ],
         "documentBadge":{
            "id":"1ec04663-27ad-3292-aff5-163b9bea9fab",
            "uri":"http://www.mendeley.com/research/byrons-voice",
            "provider":"mendeley"
         },
         "mediaType":"unknown",
         "title":"Byron's Voice",
         "date":"2010",
         "language":"unknown",
         "licence":"https://creativecommons.org/licenses/by/3.0/legalcode"
      },
      {
         "resultGroup":[

         ],
         "documentBadge":{
            "id":"10010480859",
            "uri":"http://www.econbiz.de/Record/10010480859",
            "provider":"ZBW"
         },
         "mediaType":"unknown",
         "title":"Taking the Lord's Name in Vain: The Impact of Connected Directors on 19th Century British Banks",
         "description":"This paper utilizes data on the presence of prominent individualsthat is, those with political (e.g., Members of Parliament) and aristocratic titles (e.g., lords)--...",
         "date":"2014",
         "language":"de",
         "licence":"restricted"
      },
      {
         "resultGroup":[

         ],
         "documentBadge":{
            "id":"/9200386/BibliographicResource_3000045256289",
            "uri":"http://europeana.eu/resolve/record/9200386/BibliographicResource_3000045256289",
            "provider":"Europeana"
         },
         "mediaType":"unknown",
         "previewImage":"http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fbsb0mdz-upload.bsb.lrz.de%2F%7Eeuropeana%2Fbsb10701385%2Fdownload%2Fthumbs%2Fbsb10701385_00025.jpg&size=LARGE&type=TEXT",
         "title":"The poetical works of Lord Byron With Life. 6 engravings on steel",
         "date":"unknown",
         "language":"de",
         "licence":"http://www.europeana.eu/rights/out-of-copyright-non-commercial/"
      }
   ]
}
```

## Details Query Format
The request has to be a list of given documentBadges:
POST: http://{SERVER}/eexcess-federated-recommender-web-service-1.0-SNAPSHOT/recommender/getDetails
application/json
```javascript

{  
   /*List of document badges for which the system should return the detail.*/
   /*Datatype: DocumentBadge*/
   "documentBadge":[
      {
            /*Document identifier*/
            /*Datatype: String*/
            "id":"sl23394330",
            /*Uri of the document*/
            /*Datatype: String*/
            "uri":"http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23394330&s=BEP&v=eexcess&w=EEXCESS",
            /*Source which produced the result./
            /*Datatype: String*/
            "provider":"Wissenmedia"
      },
      {
         "id":"sl23428166",
         "uri":"http://service.wissens-server.com/wissensserver/view.html?a=t&r=CURRENT&i=sl23428166&s=BEP&v=eexcess&w=EEXCESS",
         "provider":"wissenmedia"
      },
      {
         "id":"/9200134/BibliographicResource_2000000012526",
         "uri":"http://europeana.eu/resolve/record/9200134/BibliographicResource_2000000012526",
         "provider":"Europeana"
      },
      {
         "id":"995eb36f-151d-356c-b00c-4ef419bc2124",
         "uri":"http://www.mendeley.com/research/hellenism-homoeroticism-shelley-circle",
         "provider":"Mendeley"
      },
      {
         "id":"DIST_000003457",
         "uri":"http://www.kim.bl.openinteractive.ch/sammlungen#9ef343c7-aa70-487f-bcbe-64a5bdf1affa",
         "provider":"KIM.Portal"
      }
   ]
}
```

## Details Response Format

```javascript
{
   /*List of document badges containing the details.*/
   /*Datatype: DocumentBadge*/
   "documentBadge":[
      {
         "id":"/9200134/BibliographicResource_2000000012526",
         "uri":"http://europeana.eu/resolve/record/9200134/BibliographicResource_2000000012526",
         "provider":"Europeana",
         "detail":"..."
      },
      {
         "id":"/9200134/BibliographicResource_2000000012526",
         "uri":"http://europeana.eu/resolve/record/9200134/BibliographicResource_2000000012526",
         "provider":"Europeana",
         "detail":"..."
      },
      {
         "id":"995eb36f-151d-356c-b00c-4ef419bc2124",
         "uri":"http://www.mendeley.com/research/hellenism-homoeroticism-shelley-circle",
         "provider":"Mendeley",
         "detail":"..."
      }
   ]
}
```

## Registered Partners Format
Get the registered partners and their statistics  
GET: http://{SERVER}/eexcess-federated-recommender-web-service-1.0-SNAPSHOT/recommender/getRegisteredPartners
application/json
```javascript
/*List of partners registered in the system.*/
/*Datatype: PartnerBadgeList*/
{
  /*Number of partners registered in the system*/
  /*Datatype: Integer*/
  "totalPartners": 8,
  /*List of the partners with statistics*/
  /*Datatype: PartnerBadge*/
  "partner": [
    {
      "systemId": "Wikipedia-Local",
      "queryGeneratorClass": "eu.eexcess.partnerrecommender.reference.LuceneQueryGenerator",
      "partnerConnectorEndpoint": "http://127.0.0.1/eexcess-partner-reference-wikipedia-local-1.0-SNAPSHOT/partner/",
      "shortTimeStats": {
        "requestCount": 4,
        "failedRequestCount": 1,
        "failedRequestTimeoutCount": 0,
        "lastQueries": [
          {
            "partnerQuery": "query",
            "partnerCallTime": 1202,
            "firstTransformationTime": 0,
            "secondTransformationTime": 0,
            "enrichmentTime": 0,
            "resultCount": 9
          }
        ],
        "shortTimeResponseTimes": 470
      },
      "longTimeStats": {
        "requestCount": 5118,
        "failedRequestCount": 1560,
        "failedRequestTimeoutCount": 1556,
        "lastQueries": []
      },
      "languageContent": [
        "en"
      ]
    },
    {
      "systemId": "Deutsche Digitale Bibliothek",
      "queryGeneratorClass": "eu.eexcess.partnerrecommender.reference.OrQueryGeneratorFieldTermConjunction",
      "partnerConnectorEndpoint": "http://127.0.0.1/eexcess-partner-ddb-1.0-SNAPSHOT/partner/",
      "shortTimeStats": {
        "requestCount": 0,
        "failedRequestCount": 0,
        "failedRequestTimeoutCount": 0,
        "lastQueries": []
      },
      "longTimeStats": {
        "requestCount": 22,
        "failedRequestCount": 22,
        "failedRequestTimeoutCount": 2,
        "lastQueries": []
      },
      "languageContent": []
    },
    {
      "systemId": "KIMPortal",
      "queryGeneratorClass": "eu.eexcess.kimportal.recommender.KIMPortalQueryGenerator",
      "partnerConnectorEndpoint": "http://127.0.0.1/eexcess-partner-kimportal-1.0-SNAPSHOT/partner/",
      "shortTimeStats": {
        "requestCount": 0,
        "failedRequestCount": 0,
        "failedRequestTimeoutCount": 0,
        "lastQueries": []
      },
      "longTimeStats": {
        "requestCount": 437,
        "failedRequestCount": 128,
        "failedRequestTimeoutCount": 46,
        "lastQueries": []
      },
      "languageContent": []
    },
    {
      "systemId": "Mendeley",
      "queryGeneratorClass": "eu.eexcess.partnerrecommender.reference.LuceneQueryGeneratorFieldTermConjunction",
      "partnerConnectorEndpoint": "http://127.0.0.1/eexcess-partner-mendeley-1.0-SNAPSHOT/partner/",
      "shortTimeStats": {
        "requestCount": 0,
        "failedRequestCount": 0,
        "failedRequestTimeoutCount": 0,
        "lastQueries": []
      },
      "longTimeStats": {
        "requestCount": 5845,
        "failedRequestCount": 1369,
        "failedRequestTimeoutCount": 1205,
        "lastQueries": []
      },
      "languageContent": [
        "en"
      ]
    },
    {
      "systemId": "Europeana",
      "queryGeneratorClass": "eu.eexcess.partnerrecommender.reference.OrQueryGeneratorFieldTermConjunction",
      "partnerConnectorEndpoint": "http://127.0.0.1/eexcess-partner-europeana-1.0-SNAPSHOT/partner/",
      "shortTimeStats": {
        "requestCount": 0,
        "failedRequestCount": 0,
        "failedRequestTimeoutCount": 0,
        "lastQueries": []
      },
      "longTimeStats": {
        "requestCount": 6715,
        "failedRequestCount": 2527,
        "failedRequestTimeoutCount": 2093,
        "lastQueries": []
      },
      "languageContent": []
    },
    {
      "systemId": "Wissenmedia",
      "queryGeneratorClass": "eu.eexcess.partnerrecommender.reference.LuceneQueryGeneratorFieldTermConjunction",
      "partnerConnectorEndpoint": "http://127.0.0.1/eexcess-partner-wissenmedia-1.0-SNAPSHOT/partner/",
      "shortTimeStats": {
        "requestCount": 0,
        "failedRequestCount": 0,
        "failedRequestTimeoutCount": 0,
        "lastQueries": []
      },
      "longTimeStats": {
        "requestCount": 6700,
        "failedRequestCount": 2040,
        "failedRequestTimeoutCount": 1836,
        "lastQueries": []
      },
      "languageContent": []
    },
    {
      "systemId": "ZBW",
      "queryGeneratorClass": "eu.eexcess.partnerrecommender.reference.OrQueryGeneratorFieldTermConjunction",
      "partnerConnectorEndpoint": "http://127.0.0.1/eexcess-partner-zbw-1.0-SNAPSHOT/partner/",
      "shortTimeStats": {
        "requestCount": 0,
        "failedRequestCount": 0,
        "failedRequestTimeoutCount": 0,
        "lastQueries": []
      },
      "longTimeStats": {
        "requestCount": 6654,
        "failedRequestCount": 2618,
        "failedRequestTimeoutCount": 2258,
        "lastQueries": []
      },
      "languageContent": []
    },
    {
      "systemId": "Opensearch",
      "queryGeneratorClass": "eu.eexcess.opensearch.querygenerator.OpensearchQueryGenerator",
      "partnerConnectorEndpoint": "http://127.0.0.1/eexcess-partner-reference-opensearch-1.0-SNAPSHOT/partner/",
      "shortTimeStats": {
        "requestCount": 0,
        "failedRequestCount": 0,
        "failedRequestTimeoutCount": 0,
        "lastQueries": []
      },
      "longTimeStats": {
        "requestCount": 6483,
        "failedRequestCount": 1387,
        "failedRequestTimeoutCount": 1325,
        "lastQueries": []
      },
      "languageContent": []
    }
  ]
}
```

# Format to interact with the Privacy Proxy

The formats for interacting with the Privacy Proxy are almost identical to the formats for the Federated Recommender with only minor differences. Therefore, this section only highlights the differences to the format described above. The Privacy Proxy serves two purposes: It prevents the Recommender in the backend from inferring knowledge about individual users and it provides logging functionality for internal usage. The minor changes in the format are due to these two purposes.

The Privacy Proxy provides an API at `http://{SERVER}/eexcess-privacy-proxy-1.0-SNAPSHOT/api/v1` (** NEW URL : https://eexcess-dev.joanneum.at/eexcess-privacy-proxy-issuer-1.0-SNAPSHOT/issuer **) and accepts parameters as `application/json`. The available endpoints are described [here](https://github.com/EEXCESS/eexcess/wiki/The-Privacy-Proxy-Services). 

## PP Query Format

In all queries to the Privacy Proxy you need to additionally include an `origin` attribute, and a `loggingLevel` attribute (optional):
```javascript
{
   ...
   /* Mandatory attribute. */
   "origin": {
      "clientType": "EEXCESS - Google Chrome Extension", 
      "clientVersion": "2.0",
      "module": "SearchResultList",
      "userID": "965cd01be44c33396bacafad6b2a701a"
   },
   /* Optional attribute. If not provided, its value is set to 0 (= logging enabled). */
   "loggingLevel": 1, // 1=logging disabled
   ...
}
```
These are required for [logging](https://github.com/EEXCESS/eexcess/wiki/EEXCESS---Logging) on the Privacy Proxy.

There are two query formats supported by the Privacy Proxy: PP-QF1 and PP-QF2. The only difference between the two comes from `contextKeywords` attribute. 

### PP-QF1

PP-QF1 is identical to the [Query Format](#query-format) for interacting with the Federated Recommender: 
```javascript
{
   ...
   "origin": {
      "clientType": "EEXCESS - Google Chrome Extension", 
      "clientVersion": "2.0",
      "module": "SearchResultList",
      "userID": "965cd01be44c33396bacafad6b2a701a"
   },
   "contextKeywords":[
      {
         "text":"women", 
         "type":"misc", 
         "uri":"http://dbpedia.com/resource/woman", 
         "isMainTopic": false
      }, {
         "text":"Ada",
          "type":"person", 
          "uri":"http://dbpedia.com/resource/Ada_Lovelace", 
          "isMainTopic": true
      }
   ],
   ...
}
```

### PP-QF2

PP-QF2 allows defining obfuscated queries by considering bags of keywords. In this case, two artificially generated fake queries have been appended to the original query. Thus, `contextKeywords` is a list of keyword-lists in PP-QF2, whereas in PP-QF1, it is just a keyword-list.
```javascript
{
   ...
   "origin": {
      "clientType": "EEXCESS - Google Chrome Extension", 
      "clientVersion": "2.0",
      "module": "SearchResultList",
      "userID": "965cd01be44c33396bacafad6b2a701a"
   },
   "contextKeywords":[
      [
          {
             "text":"women", 
             "type":"misc", 
             "uri":"http://dbpedia.com/resource/woman", 
             "isMainTopic": false
          }, {
             "text":"Ada",
             "type":"person", 
             "uri":"http://dbpedia.com/resource/Ada_Lovelace", 
             "isMainTopic": true
          }
      ], [
          {
             "text":"paris", 
             "type":"location", 
             "uri":"http://dbpedia.com/resource/paris_city", 
             "isMainTopic": false
          }, {
             "text":"history",
             "type":"misc", 
             "uri":"http://dbpedia.com/resource/history", 
             "isMainTopic": true
          }
      ], [
          {
             "text":"sport", 
             "type":"misc", 
             "uri":"http://dbpedia.com/resource/sport", 
             "isMainTopic": false
          }, {
             "text":"soccer",
             "type":"misc", 
             "uri":"http://dbpedia.com/resource/soccer", 
             "isMainTopic": true
          }
      ]
   ],
   ...
}
```

## PP Response Format

Again, the PP Response Format is almost identical to the [Response Format](#response-format) of the Federated Recommender with minor differences as described in the following.

In all responses from the Privacy Proxy, you receive a `queryID`. Which allows you to associate user interactions with queries for [Logging](https://github.com/EEXCESS/eexcess/wiki/EEXCESS---Logging)-purposes.
```javascript
{
    ...
    "queryID": "519639a73f8b9681f58e207c9d392485",
    ...
}
```

There are two formats for the responses: PP-RF1 and PP-RF2. They correspond to the query formats [PP-QF1](#pp-query-format) and [PP-QF2](#pp-query-format). The only difference comes from the `result` attribute. 

### PP-RF1

PP-RF1 is identical to the [Response Format](#response-format) of the Federated Recommender: 
```javascript
{
   "queryID": "519639a73f8b9681f58e207c9d392485",
   "result":[
      { ... },
      { ... }
   ], 
   "provider": "...", 
   ...
}
```

### PP-RF2

PP-RF2 embeds several result sets. Each result set correspond to a bag of keyword defined in the obfuscated query (i.e., the number of set of keywords in the query is equal to the number of result sets in the response). PP-RF2 is defined as: 
```javascript
{
   ...
   "queryID": "519639a73f8b9681f58e207c9d392485",
   "results":[{
      "result": [{ ... }, { ... }, { ... }], 
      "provider": "...",
      ...
   }, {
      "result": [{ ... }, { ... }, { ... }], 
      "provider": "...",
      ...
   }, {
      "result": [{ ... }, { ... }, { ... }], 
      "provider": "...",
      ...
   }]
}
```

## PP Details Query Format

This format is almost identical to the [Details Query Format](#details-query-format) for the Federated Recommender, but additionally requires the `origin` and `queryID` attributes:
```javascript
{
   ...
   "origin": {
      "clientType": "EEXCESS - Google Chrome Extension", 
      "clientVersion": "2.0",
      "module": "SearchResultList",
      "userID": "965cd01be44c33396bacafad6b2a701a"
   },
   "documentBadge": [
            {
                "id": "/09003/4A65C4999F4077781A1F9CF2510EE512CD6571B9",
                "uri": "http://europeana.eu/resolve/record/09003/4A65C4999F4077781A1F9CF2510EE512CD6571B9",
                "provider": "Europeana"
            }
        ],
   "queryID": "519639a73f8b9681f58e207c9d392485",
   ...
}
```
These attributes are further explained in the article about [Logging](https://github.com/EEXCESS/eexcess/wiki/EEXCESS---Logging).

## PP Details Response Format

This format is almost identical to the [Details Response Format](#details-response-format) of the Federated Recommender, but additionally returns the `queryID` attribute:
```javascript
{
   ...
   "queryID": "519639a73f8b9681f58e207c9d392485",
   ...
}
```
This attribute is further explained in the article about [Logging](https://github.com/EEXCESS/eexcess/wiki/EEXCESS---Logging).

## PP Registered Partners Format

This format is identical to the [Registered Partners Format](#registered-partners-format) for the Federated Recommender.

# Interactively inspecting the Response

In order to interactively inspect the service's response you can use this command pipeline:
```bash
curl -v -H "Accept: application/json" -H "Content-Type: application/json" -d @<JSON FILE> \
<SERVER URL> 2>/dev/null | python -m json.tool | less
```
Where <JSON FILE> is a file corresponding to the request format and <SERVER URL> is a URL pointing to a federated recommender service.
This assumes you are using a Unix-like system and have `curl`, `python` and `less` installed.