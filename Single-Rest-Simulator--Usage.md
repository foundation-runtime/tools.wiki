
README

************************************************************************************************
starting:

in the config.properties set the port the simulator will run on

example:
restSimulator.http.port = 5000

if using the simulator as a .jar call 
com.cisco.oss.foundation.tools.simulator.rest.startup.SingleRestSimulatorStartup

if using as rpm start the service
************************************************************************************************

Usage:

simulator resource (8888 is the port you want to simulate):
http://HOST:PORT/simulator/8888

add simultor example:

POST /simulator/8888 HTTP/1.1
Host: localhost:5000
Cache-Control: no-cache
_________________________________________

Add to simulator example:

PUT /simulator/8888 HTTP/1.1
Host: localhost:5000
Content-Type: application/json
Cache-Control: no-cache

{
  "expectedMethod" : "GET",
  "expectedHeaders":{"Sync-Mode":"true","Content-Type":"application/json"},
  "expectedQueryParams":{"metadata":["true","false","sometimes"],"blabla":["false"]},
  "expectedBody":"",
  "expectedUrl":"/expected/url",
  "responseCode":200,
  "responseHeaders":{"My-Header":"My-Header-Val","Location":"www.google.com"},
  "responseBody":"responseBodyStr",
  "latencyMs":0
}

______________________________________________


************************************************************************************************
Regular Expressions usage:

Path params: the body will be replaced with path params which match the regex by groups: {$1} first match {$2} second match etc.
Query params: the body will be replaced with query params which match the regex by param name:  {@areYouSure} will be replaced by the value of the areYouSure param in the url.


Example:

Insert to the simulator:

PUT /simulator/8888 HTTP/1.1
Host: localhost:1414
Content-Type: application/json
Cache-Control: no-cache

{
  "expectedMethod" : "GET",
  "expectedHeaders":{"Sync-Mode":"true","Content-Type":"application/json"},
  "expectedQueryParams":{"howAreYou":["(\\w*)"],"areYouSure":["(\\w*)"]},
  "expectedBody":"",
  "expectedUrl":"pps/households/(\\w*)/catalog/(\\w*)",
  "responseCode":200,
  "responseHeaders":{"My-Header":"My-Header-Val","Location":"www.google.com"},
  "responseBody":"household {$1} catalog-item {$2}. (hh={$1})\nI am {@howAreYou}. {@areYouSure}, I am sure",
  "latencyMs":0
}



Call the simulator:

http://localhost:8888/pps/households/1234/catalog/abcde?howAreYou=Happy&howAreYou=Sababa&areYouSure=Yes

will give you the response:

household 1234 catalog-item abcde. (hh=1234)
I am Happy. Yes, I am sure
************************************************************************************************