### Twitter API
 Twitter API is used in project for for two main purposes:
* **1) User Profile:**  User login to system via Twitter account. In order to create or verify profile, TwitterID is requested from Twitter API     
* **2) TweetNode Entitiy:** Users can relate a tweet with a node via TweetIDs. Content of the tweets is shown in UI through Twitter API.  

### WikiData API
WikiData API is used for identify the elements in the system structure. Nodes can be seperated from each other with their WikiData contents which are provided by WikiData API. Relations between Nodes are also represented with WikiData properties.

### Elucidate Server
Elucidate Server is a Web Annotation Protocol compliant which is used as annotation API by the LinkyWay. 

#### Retrieving Container's Annotations
http://a435e4c8.ngrok.io/annotation/w3c/eb57522b-3d6c-4374-9129-bf9f9cc6af8c/ is the address of the annotation container created for LinkyWay usage. The container Id is "eb57522b-3d6c-4374-9129-bf9f9cc6af8c". Sending a request with GET method to this address will result return a JSON-LD which contains annotations contained by the container.

#### Annotation Creation
to create Annotation following example request can be used with `Content-Type: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"` header field: 

1. `{
   "type":"Annotation",
   "body":{
      "type":"TextualBody",
      "value":"https://www.wikidata.org/wiki/Q46611"
   },
   "@context":"http://www.w3.org/ns/anno.jsonld",
   "target":{
      "selector":{
         "prefix":"Margaret Hamilton's keynote at #ICSE2018. She was an integral part of NASA's ",
         "exact":"Apollo mission",
         "type":"TextQuoteSelector",
         "suffix":"."
      },
      "source":"https://twitter.com/xennygrimmato_/status/1003494674365968389"
   }
}`

2. `{
   "type":"Annotation",
   "body":{
      "type":"TextualBody",
      "value":"https://www.wikidata.org/wiki/Q46611"
   },
   "@context":"http://www.w3.org/ns/anno.jsonld",
   "target":{
      "selector":{
         "prefix":"",
         "exact":"Margaret Hamilton",
         "type":"TextQuoteSelector",
         "suffix":"'s keynote at #ICSE2018. She was an integral part of NASA's Apollo mission."
      },
      "source":"https://twitter.com/xennygrimmato_/status/1003494674365968389"
   }
}`
 
#### Retrieving Annotations by Source
Sending a request with GET method to [http://a435e4c8.ngrok.io/annotation/w3c/services/search/body?value={source}&fields=source&strict=false](http://a435e4c8.ngrok.io/annotation/w3c/services/search/body?value=h&fields=source&strict=false) will result return a JSON-LD which contains annotations linked to the annotated source.


