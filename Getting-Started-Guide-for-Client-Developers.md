# Getting Started Guide for Client Developers

If you want to develop a client for the EEXCESS services you will find all information you need to develop your first simple client on this page.

You will learn about the three important ingredients

* The request format, i.e., how to ask for results from the server.
* The response format, i.e., how the responses from the server look like.
* The server endpoint, i.e. to whom to talk to when wanting responses.
 
We will do this in a step by step fashion. 
## Step-by-Step Tutorial
### Step 1: The minimal request
The minimal request only requires a search phrase and the origin of the requesting component, we will use "Douglas Adams" as an example. You could use any values to describe your requesting components, but they should be indicative and describe your component in a sensible way.
The json object for the minimal request looks like the following:

```javascript
{
   "contextKeywords":[
      {
         "text":"Douglas Adams",
      }
   ],
   "origin": {
      "clientType": "My super client", 
      "clientVersion": "0.1",
      "module": "curl command line",
      "userID": "9384324107084"
   }
}
```
You might want to copy and past this json code and save it as "simple-request.json".
Alternatively, you might download [simple example json](https://github.com/EEXCESS/eexcess/files/10625/simple-request.json.txt) and remove the .txt file ending.

### Step 2: Sending the request to the server
An installation of the EEXCESS server components is located at the server 
>http://eexcess-dev.joanneum.at/

We need to talk to the privacy proxy component, which is reachable via the directory
>eexcess-privacy-proxy-issuer-1.0-SNAPSHOT/issuer/

Also, from the privacy proxy component, we need to ask for recommendations, thus the full server endpoint is as follows 
> https://eexcess-dev.joanneum.at/eexcess-privacy-proxy-issuer-1.0-SNAPSHOT/issuer/recommend

Further, the endpoint uses the HTTP POST method, understands json, and returns json. We need to set this in the header of the request. 

With the command line tool [CURL]( http://curl.haxx.se/), we are now ready to issue our first request:
```
curl -X POST -d @simple-request.json \
--header "Accept: application/json" --header "Content-Type:application/json" \
https://eexcess-dev.joanneum.at/eexcess-privacy-proxy-issuer-1.0-SNAPSHOT/issuer/recommend
```

If you have python installed you can get a prettier output when using
```
curl -X POST -d @simple-request.json \
--header "Accept: application/json" --header "Content-Type:application/json" \
https://eexcess-dev.joanneum.at/eexcess-privacy-proxy-issuer-1.0-SNAPSHOT/issuer/recommend \
| python -mjson.tool
```
At first the output might look large and messy, have a look a the prettily-printed output of the [first response](https://github.com/EEXCESS/eexcess/files/10626/first-response.json.txt).

### Step 3: Understanding the response from the server

```javascript
```
## Further Resources

* The request format in detail https://github.com/EEXCESS/eexcess/wiki/%5B21.09.2015%5D-Request-and-Response-format/
* The response format in detail https://github.com/EEXCESS/eexcess/wiki/%5B21.09.2015%5D-Request-and-Response-format/)
* The server endpoints in detail https://github.com/EEXCESS/eexcess/wiki/The-Privacy-Proxy-Services 