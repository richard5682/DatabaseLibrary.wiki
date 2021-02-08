# AJAXML.js
- Must be treated as a XMLCONNECTION object
## AJAXConnection Object
## AJAXConnection(string url,array id(string),function XMLRecieve)
### Variables
- xmlConnection : the request connection of the XMLHttp
- id : array of id string of elements.
- url : string of the PHP reciever
- XML : the XML document
### Methods
- send() : use to send the XMLRequest to the PHP

### METHODS

## getData(data,index)
### Variables
- data : the XMLdata that you want to extract
- index : the index of the data you want to extract
- **return** : the data extracted.

## getValue(data,index)
### Variables
- data : the XMLdata that you want to extract
- index : the index of the data you want to extract
- **return** : the value of the data extracted.

## processXML()
- the function use to send data

## constructURL(url,id)
### Variables
- url : the url of the PHP file
- id : the array of id in the document where it will get the value

## getXML(connection)
### Variables
- connection : the XML connection where you want to get the response
-**return** : boolean ( true if successful, else false )

## getXMLConnection()
- **return** : return the XMLHttpRequest.

# XMLRECIEVER.php
## Methods
### writeXML()
- write the XML header and footer and the implemented function writeData() 