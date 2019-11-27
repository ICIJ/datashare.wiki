Generated with https://github.com/ICIJ/fluent-http-apigen
## Get /api/batch/search
Retrieve the batch search list for the user issuing the request.

* **Return** 200 and the list of batch searches

Example :
```
curl localhost:8080/api/batch/search 
[{"uuid":"f74432db-9ae8-401d-977c-5c44a124f2c8","published":true,"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare","id":"apigen-datashare"},"name":"test1","description":"desc 1","queries":{"Skype":0,"Trump":0},"state":"SUCCESS","user":{"id":"apigen"},"date":"2019-10-15T15:41:18.634+0000","fileTypes":[],"paths":[],"fuzziness":0,"phraseMatches":true,"nbResults":0,"errorMessage":null},{"uuid":"b7bee2d8-5ede-4c56-8b69-987629742146","published":true,"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare","id":"apigen-datashare"},"name":"search1","description":"desc 1","queries":{"Skype":0,"Trump":0},"state":"SUCCESS","user":{"id":"apigen"},"date":"2019-10-15T14:01:21.008+0000","fileTypes":[],"paths":[],"fuzziness":0,"phraseMatches":true,"nbResults":0,"errorMessage":null}]
```
## Get /api/batch/search/:batchid
Retrieve the batch search with the given id

* **Parameter** batchId
* **Return** 200 and the batch search

Example :
```
curl localhost:8080/api/batch/search/b7bee2d8-5ede-4c56-8b69-987629742146 
{"uuid":"b7bee2d8-5ede-4c56-8b69-987629742146","published":true,"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare","id":"apigen-datashare"},"name":"search1","description":"desc 1","queries":{"Skype":0,"Trump":0},"state":"SUCCESS","user":{"id":"apigen"},"date":"2019-10-15T14:01:21.008+0000","fileTypes":[],"paths":[],"fuzziness":0,"phraseMatches":true,"nbResults":0,"errorMessage":null}
```
## Options /api/batch/search
preflight request

* **Return** 200 DELETE
## Options /api/batch/search/:batchid
preflight resquest for removal of one batchsearch

* **Parameter** batchId
* **Return** 200 DELETE
## Delete /api/batch/search/:batchid
Delete batch search with the given id and its results.

Returns 204 (No Content) if rows have been removed and 404 if nothing has been done (i.e. not found).

* **Return** 204 or 404

Example :
```
curl -i -XDELETE localhost:8080/api/batch/search/f74432db-9ae8-401d-977c-5c44a124f2c8
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: *
Content-Length: 0
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:43 GMT; max-age=2147483647

```

## Patch /api/batch/search/:batchid
Update batch search with the given id.

Returns 200 and 404 if there is no batch id
If the user issuing the request is not the same as the batch owner in database, it will do nothing (thus returning 404)

* **Return** 200 or 404

Example :
```
curl -i -XPATCH localhost:8080/api/batch/search/f74432db-9ae8-401d-977c-5c44a124f2c8 -H 'Content-Type: application/json' -d '{"data": {"published": true}}'
HTTP/1.1 404 Not Found
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:43 GMT; max-age=2147483647

{"error":""}
```

## Post /api/batch/search/:project
Creates a new batch search. This is a multipart form with 8 fields :
name, description, csvFile, published, fileTypes, paths, fuzziness, phrase_matches

No matter the order. The name and csv file are mandatory else it will return 400 (bad request)

To do so with bash you can create a text file like :
```
--BOUNDARY
Content-Disposition: form-data; name="name"

my batch search
--BOUNDARY
Content-Disposition: form-data; name="description"

search description
--BOUNDARY
Content-Disposition: form-data; name="csvFile"; filename="search.csv"
Content-Type: text/csv

Obama
skype
test
query three
--BOUNDARY--
Content-Disposition: form-data; name="published"

true
--BOUNDARY--
```
Then replace `\n` with `\r\n` with a sed like this:

`sed -i 's/$/^M/g' ~/multipart.txt`

TThen make a curl request with this file :
```
curl -i -XPOST localhost:8080/api/batch/search/prj -H 'Content-Type: multipart/form-data; boundary=BOUNDARY' --data-binary @/home/dev/multipart.txt
```
* **Parameter** projectId
* **Parameter** context : the request body
* **Return** 200 or 400
## Post /api/batch/search/result/:batchid
Retrieve the results of a batch search as JSON.

It needs a Query json body with the parameters :

- from : index offset of the first document to return (mandatory)
- size : window size of the results (mandatory)
- queries: list of queries to be downloaded (default null)
- sort: field to sort ("doc_nb", "doc_id", "root_id", "doc_name", "creation_date", "content_type", "content_length", "creation_date") (default "doc_nb")
- order: "asc" or "desc" (default "asc")

If from/size are not given their default values are 0, meaning that all the results are returned.
* **Parameter** batchId
* **Parameter** webQuery
* **Return** 200

Example :
```
curl -XPOST localhost:8080/api/batch/search/result/b7bee2d8-5ede-4c56-8b69-987629742146 -d "{\"from\":0, \"size\": 2}"
[{"query":"Skype","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","rootId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","documentName":"doc1.txt","contentType":"text/plain","contentLength":854,"creationDate":null,"documentNumber":0},{"query":"Trump","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","rootId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","documentName":"doc1.txt","contentType":"text/plain","contentLength":854,"creationDate":null,"documentNumber":0}]
```
## Get /api/batch/search/result/csv/:batchid
Retrieve the results of a batch search as a CSV file.

The search request is by default all results of the batch search.

* **Parameter** batchId
* **Return** 200 and the CSV file as attached file

Example :
```
curl -i localhost:8080/api/batch/search/result/csv/f74432db-9ae8-401d-977c-5c44a124f2c8
HTTP/1.1 500 Internal Server Error
Content-Type: application/json;charset=UTF-8
ETag: fa57987eb1808435206c2a9bd209b6a2
Content-Length: 66
Connection: keep-alive

{"error":"java.lang.IndexOutOfBoundsException: Index: 0, Size: 0"}
```
## Delete /api/batch/search
Delete batch searches and results for the current user.

Returns 204 (No Content) if rows have been removed and 404 if nothing has been done (i.e. not found).

* **Return** 204 or 404

Example :
```
curl -XDELETE localhost:8080/api/batch/search

```
## Get /api/config
gets the private datashare configuration with user's information

* **Return** 200 and the json config

Example :
```
curl -i localhost:8080/api/config
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: 48cd4b6dfda5871596cc349a86375f82
Content-Length: 620
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:43 GMT; max-age=2147483647

{"parserParallelism":"1","oauthAuthorizeUrl":"http://xemx:3001/oauth/authorize","dataSourceUrl":"jdbc:sqlite:file:/home/dev/src/datashare/doc/apigen/apigen.db","cors":"*","oauthTokenUrl":"http://xemx:3001/oauth/token","defaultUserName":"apigen","dataDir":"doc/apigen/docs","parallelism":"8","protectedUriPrefix":"/api/","tcpListenPort":"8080","mode":"LOCAL","queueName":"extract:queue","oauthApiUrl":"http://xemx:3001/api/v1/me.json","userProjects":["apigen-datashare"],"clusterName":"datashare","stages":"SCAN,INDEX,NLP","nlpParallelism":"1","defaultProject":"apigen-datashare","ocr":"true","sessionTtlSeconds":"43200"}
```
## Patch /api/config
update the datashare configuration with provided body. It will save the configuration on disk.

Returns 404 if configuration is not found. It means that the configuration file has not been set (or is not readable)

The configuration priority is basically -c file > classpath:datashare.properties > command line. I.e. :

- if a file is given (w/ -c path/to/file) to the command line it will be read and used (it can be empty or not present)
- if no file is given, we are looking for datashare.properties in the classpath (for example in /dist)
- if none of the two above cases is fulfilled we are taking the default CLI parameters (and those given by the user)
- if there are common parameters in CLI and a config file, the config file "wins"
- if a config file is not writable then 404 will be returned (and a WARN will be logged at start)

* **Return** 200 or 404

Example :
```
curl -i -XPATCH -H 'Content-Type: application/json' localhost:8080/api/config -d '{"data":{"foo":"bar"}}'
HTTP/1.1 404 Not Found
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:43 GMT; max-age=2147483647

{"error":""}
```
## Get /api/:project/documents/src/:id?routing=:routing
Returns the file from the index with the index id and the root document (if embedded document).

The routing can be omitted if it is a top level document, or it can be the same as the id.

Returns 404 if it doesn't exist

Returns 403 if the user has no access to the requested index.

* **Parameter** project
* **Parameter** id
* **Parameter** routing
* **Return** 200 or 404 or 403 (Forbidden)

Example :

```
curl -i http://localhost:8080/api/apigen-datashare/documents/src/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
HTTP/1.1 200 OK
Content-Disposition: attachment;filename="doc1.txt"
Access-Control-Allow-Origin: *
Content-Type: text/plain
ETag: 8f1cdb75be4a54bfc6bcfe8be5a2c6f4
Content-Length: 854
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:43 GMT; max-age=2147483647

This is an embedded doc test on behalf of our client 'Skype Ltd.'.

What is Skype Ltd. ?

Skype Ltd. is for doing things together, whenever you’re apart. 

With Skype Ltd., you can share a story, celebrate a birthday, learn a language, hold a meeting, work with colleagues – just about anything you need to do together every day. You can use Skype Ltd. on whatever works best for you - on your phone or computer or a TV with Skype Ltd. on it. It is free to start using Skype Ltd. - to speak, see and instant message other people on Skype Ltd. for example. You can even try out group video, with the latest version of Skype Ltd.

Skype is heavily used by a lot of people around the world. For example Trump is using frequently skype app to discuss all political issues with his advisors.

Don't hesitate to contact us on contact@skype.com.
```
## Post /api/:project/documents/batchUpdate/star
Group star the documents. The id list is passed in the request body as a json list.

It answers 200 if the change as been done and the number of documents updated in the response body.
* **Parameter** projectId
* **Parameter** docIds as json
* **Return** 200 and the number of documents updated

Example :
```
curl -i -XPOST -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/batchUpdate/star -d '["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f"]'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: c4ca4238a0b923820dcc509a6f75849b
Content-Length: 1
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

1
```
## Post /api/:project/documents/batchUpdate/unstar
Group unstar the documents. The id list is passed in the request body as a json list.

It answers 200 if the change as been done and the number of documents updated in the response body.

* **Parameter** projectId
* **Parameter** docIds as json in body
* **Return** 200 and the number of documents unstarred

Example :
```
curl -i -XPOST -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/batchUpdate/unstar -d '["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f", "unknownId"]'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: c4ca4238a0b923820dcc509a6f75849b
Content-Length: 1
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

1
```
## Get /api/:project/documents/starred
Retrieves the list of starred document for all projects.

This service needs to have the document stored in the database.

* **Parameter** projectId
* **Return** 200

Example :
```
curl -i localhost:8080/api/apigen-datashare/documents/starred
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: d751713988987e9331980363e24189ce
Content-Length: 2
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

[]
```
## Options /api/:project/documents/tags/:docId
preflight request

* **Parameter** projectId
* **Parameter** docId
* **Return** 200 PUT
## Put /api/:project/documents/tags/:docId?routing=:routing

* **Parameter** projectId
* **Parameter** docId
* **Parameter** routing
* **Parameter** tags
* **Return** 201 if created else 200

Example :
```
curl localhost:8080/api/apigen-datashare/documents/tags/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f -d '[\"tag1\",\"tag2\"]'
{"error":""}
```
## Get /api/:project/documents/tags/:docId
Gets all the tags from a document with the user and timestamp.
* **Parameter** projectId
* **Parameter** docId
* **Return** 200 and the list of tags

Example :
```
curl  http://localhost:8080/api/apigen-datashare/documents/tags/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
[]
```
## Post /api/:projectId/documents/batchUpdate/tag
Group tag the documents. The document id list and the tag list are passed in the request body.

It answers 200 if the change has been done.

* **Parameter** projectId
* **Parameter** query
* **Return** 200

Example :
```
curl -i -XPOST  -H "Content-Type: application/json"  localhost:8080/api/apigen-datashare/documents/batchUpdate/tag -d '{"docIds": ["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f", "7473df320bee9919abe3dc179d7d2861e1ba83ee7fe42c9acee588d886fe9aef0627df6ae26b72f075120c2c9d1c9b61"], "tags": ["foo", "bar"]}'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Length: 0
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

```
## Post /api/:project/documents/batchUpdate/untag
Group untag the documents. The document id list and the tag list are passed in the request body.

It answers 200 if the change has been done.

* **Parameter** projectId
* **Parameter** query
* **Return** 200

Example :
```
curl -i -XPOST  -H "Content-Type: application/json"  localhost:8080/api/documents/apigen-datashare/batchUpdate/untag -d '{"docIds": ["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f", "7473df320bee9919abe3dc179d7d2861e1ba83ee7fe42c9acee588d886fe9aef0627df6ae26b72f075120c2c9d1c9b61"], "tags": ["foo", "bar"]}'
HTTP/1.1 404 Not Found
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

{"error":""}
```
## Options /api/:project/documents/untag/:docId
preflight request

* **Parameter** projectId
* **Parameter** docId
* **Return** 200 PUT
## Put /api/:project/documents/untag/:docId?routing=:routing
Untag one document

* **Parameter** projectId
* **Parameter** docId
* **Parameter** routing
* **Parameter** tags
* **Return** 201 if untagged else 200

```
curl -i -XPUT localhost:8080/api/apigen-datashare/documents/untag/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
HTTP/1.1 500 Internal Server Error
Content-Type: application/json;charset=UTF-8
ETag: bcfd044bfab2d6e03b638afa2709efcc
Content-Length: 68
Connection: keep-alive

{"error":"java.lang.IllegalArgumentException: Unable to parse json"}
```
## Get /api/documents/starred
Retrieves the list of starred document for all projects.

This service needs to have the document stored in the database.

* **Return** 200 and the list of Documents

```
curl localhost:8080/api/documents/starred
[]
```
## Options /api/documents/star/:docId
preflight request
* **Parameter** docId
* **Return** 200 PUT
## Put /api/documents/star/:docId
Star the document with id docId
* **Parameter** docId
* **Return** 201 if the document has been starred else 200

```
curl localhost:8080/api/documents/star/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
{"error":""}
```
## Options /api/documents/unstar/:docId
preflight request
* **Parameter** docId
* **Return** 200 PUT
## Put /api/documents/unstar/:docId
Star the document with id docId
* **Parameter** docId
* **Return** 201 if the document has been starred else 200
```
curl localhost:8080/api/document/unstar/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
{"error":""}
```
## Put /api/index/:index
Create the index for the current user if it doesn't exist.

* **Return** 201 (Created) or 200 if it already exists

Example :
```
curl -i -XPUT localhost:8080/api/index/apigen-datashare
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Length: 0
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

```
## Options /api/index/:index
Preflight for index creation.

* **Parameter** index
* **Return** 200 with PUT
## Post /api/index/search/:index/:path:
The search endpoint is just a proxy in front of Elasticsearch, everything sent is forwarded to Elasticsearch. DELETE method is not allowed.

Warn: Normally with elasticsearch, the search url is of the form : http://elasticsearch:9200/index/_search with search request in the body.
Datashare is appending the user to the index. So if you request http://dsenv:8080/api/search/datashare/_search then the url
requested in elasticsearch will be http://dsenv:8080/api/index/search/apigen-datashare/_search
because in local mode, the default user is called `local`

The type requested is "doc" that is the default type of the datashare mapping.
* **Parameter** index
* **Parameter** path
* **Return** 200 or http error from Elasticsearch

Example :
```
curl -XPOST -H 'Content-Type: application/json' http://dsenv:8080/api/index/search/datashare/_search -d '{}'
{"error":"net.codestory.http.errors.UnauthorizedException"}
```
## Get /api/index/search/:index/:path:
Search GET request to Elasticsearch

* **Parameter** index
* **Parameter** path
* **Return** 200 or http error from Elasticsearch

Example :
```
curl -H 'Content-Type: application/json' http://dsenv:8080/api/index/search/datashare/_search?q=type:NamedEntity
{"error":"net.codestory.http.errors.UnauthorizedException"}
```
## Head /api/index/search/:index/:path:
Head request useful for JS api (for example to test if an index exists)

* **Parameter** index
* **Parameter** path
* **Return** 200
## Options /api/index/search/:index/:path:
Prefligth option request

* **Parameter** index
* **Parameter** path
* **Return** 200
## Get /api/:project/namedEntities/:id?routing=:documentId
Returns the named entity with given id and document id.

* **Parameter** id
* **Parameter** documentId the root document
* **Return** 200

Example :
```
 curl "localhost:8080/api/apigen-datashare/namedEntities/4c262715b69f33e9ba69c794cc37ce6a90081fa124ca2ef67ab4f0654c72cb250e08f1f8455fbf8e4331f8955300c83a?routing=bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f"
{"category":"ORGANIZATION","mention":"Skype Ltd.","offset":54,"documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","extractor":"CORENLP","extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","id":"4c262715b69f33e9ba69c794cc37ce6a90081fa124ca2ef67ab4f0654c72cb250e08f1f8455fbf8e4331f8955300c83a","partsOfSpeech":null,"hidden":false}
```
## Options /api/:project/namedEntities/hide/:mentionNorm
preflight request for hide
* **Parameter** mentionNorm
* **Return** 200 PUT
## Put /api/:project/namedEntities/hide/:mentionNorm
hide all named entities with the given normalized mention

* **Parameter** mentionNorm
* **Parameter** project
* **Return** 200

Example :
```
curl -i -XPUT localhost:8080/api/namedEntities/hide/xlsx
HTTP/1.1 404 Not Found
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

{"error":""}
```
## Post /ner/findNames/:pipeline
When datashare is launched in NER mode (without index) it exposes a name finding HTTP API. The text is sent with the HTTP body.

* **Parameter** pipeline to use
* **Parameter** text to analyse
* **Return**

Example :
```
curl -XPOST http://dsenv:8080/ner/findNames/CORENLP -d "Please find attached a PDF copy of the advance tax clearance obtained for our client"
{"error":""}
```
## Get /api/project/:id
Gets the project information for the given project id.

* **Parameter** id
* **Return** 200 and the project from database if it exists else a transient one

Example :

```
curl -H 'Content-Type:application/json' localhost:8080/api/project/apigen-datashare
{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare","id":"apigen-datashare"}
```
)
## Get /api/project/isDownloadAllowed/:id
Returns if the project is allowed with this network route : in datashare database
there is the project table that can specify an IP mask that is allowed per project.
If the client IP is not in the range, then the file download will be forbidden.

* **Parameter** id
* **Return** 200 or 403 (Forbidden)

Example :
```
curl -H 'Content-Type:application/json' localhost:8080/api/project/isDownloadAllowed/apigen-datashare

```
Example :
```
curl -H 'Content-Type:application/json' localhost:8080/api/project/isDownloadAllowed/disallowed-project

```
## Options /api/project/:id
Preflight option request
* **Parameter** id
* **Return** 200 DELETE
## Delete /api/project/:id
Delete the project from database and elasticsearch indices.

It returns 204 (no content) when something has been removed (index and/or database), or
404 if nothing has been removed (i.e. index and database don't exist).

If the project id is not the current user project (local-datashare in local mode),
then it will return 401 (unauthorized)

* **Parameter** id
* **Return** 204 (no content) or 404

Example :
```
curl -I -XDELETE -H 'Content-Type:application/json' localhost:8080/api/project/unknown-project
HTTP/1.1 401 Unauthorized
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

```
## Get /config
gets the public (i.e. without user's information) datashare configuration parameters.

* **Return** 200

Example :
```
curl -i localhost:8080/config
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: 78151819fa9c21122558901fde85b8ed
Content-Length: 596
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

{"parserParallelism":"1","oauthAuthorizeUrl":"http://xemx:3001/oauth/authorize","dataSourceUrl":"jdbc:sqlite:file:/home/dev/src/datashare/doc/apigen/apigen.db","cors":"*","oauthTokenUrl":"http://xemx:3001/oauth/token","defaultUserName":"apigen","dataDir":"doc/apigen/docs","parallelism":"8","foo":"bar","protectedUriPrefix":"/api/","tcpListenPort":"8080","mode":"LOCAL","queueName":"extract:queue","oauthApiUrl":"http://xemx:3001/api/v1/me.json","clusterName":"datashare","stages":"SCAN,INDEX,NLP","nlpParallelism":"1","defaultProject":"apigen-datashare","ocr":"true","sessionTtlSeconds":"43200"}
```
## Get /version
Gets the versions (front/back/docker) of datashare.

* **Return** 200

Example :
```
curl -i localhost:8080/version
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: 10fe8c5edbf31faac4c13a36b7a6b73a
Content-Length: 755
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Mon, 15-Dec-2087 12:30:44 GMT; max-age=2147483647

{"git.build.user.email":"bthomas@icij.org","git.build.host":"dev","git.dirty":"false","git.remote.origin.url":"git@github.com:ICIJ/datashare.git","git.closest.tag.name":"","git.commit.id.describe-short":"01a5fac","git.commit.user.email":"bthomas@icij.org","git.commit.time":"2019-11-27T09:04:04+0000","git.commit.message.full":"[#310] adds doc for PATCH","git.build.version":"4.21.8","git.commit.message.short":"[#310] adds doc for PATCH","git.commit.id.abbrev":"01a5fac","git.branch":"master","git.build.user.name":"Bruno Thomas","git.closest.tag.commit.count":"","git.commit.id.describe":"01a5fac","git.commit.id":"01a5faca75eab7f9836f27684cdc643d130ea1a8","git.tags":"","git.build.time":"2019-11-27T09:04:15+0000","git.commit.user.name":"Bruno Thomas"}
```
## Get /api/task/all
gets all the user tasks

* **Return** 200 and the list of tasks

Example :
```
curl localhost:8080/api/task/all
[]
```
## Get /api/task/:name
gets one task with its id

* **Parameter** id
* **Return** 200

Example :
```
curl localhost:8080/api/task/21148262
{"error":"java.lang.NullPointerException"}
```
## Post /api/task/batchUpdate/index
index files from the queue

* **Parameter** optionsWrapper wrapper for options json
* **Return** 200 and json task

Example :
```
curl -XPOST localhost:8080/api/task/batchUpdate/index -d '{}'
{"error":"org.redisson.client.RedisConnectionException: Unable to connect to Redis server: 127.0.0.1/127.0.0.1:6379"}
```
## Post /api/task/batchUpdate/index/file
Indexes files in a directory (with docker, it is the mounted directory that is scanned)

* **Parameter** optionsWrapper
* **Return** 200 and the list of tasks created

Example :
```
curl -XPOST localhost:8080/api/task/batchUpdate/index/file
{"error":"java.lang.IllegalArgumentException: Unable to parse json"}
```
## Post /api/task/batchUpdate/index/:filePath:
Indexes all files of a directory with the given path.

* **Parameter** filePath
* **Parameter** optionsWrapper
* **Return** 200 and the list of created tasks

Example $(curl -XPOST localhost:8080/api/task/batchUpdate/index/home/dev/myfile.txt)
## Post /api/task/batchUpdate/scan/:filePath:
Scans recursively a directory with the given path

* **Parameter** filePath
* **Parameter** optionsWrapper
* **Return** 200 and the task created

Example :
```
curl -XPOST localhost:8080/api/task/batchUpdate/index/home/dev/mydir
{"error":"java.lang.IllegalArgumentException: Unable to parse json"}
```
## Post /api/task/clean
Cleans all DONE tasks.

* **Return** 200 and the list of removed tasks

Example :
```
curl -XPOST -d '{}' http://dsenv:8080/api/task/clean/
{"error":""}
```
## Post /api/task/batchSearch
Run batch searches

* **Return** 200 and the created task

Example :
```
curl -XPOST localhost:8080/api/task/batchSearch
{"name":"org.icij.datashare.tasks.BatchSearchRunner@76aad905","state":"RUNNING","progress":0.0}
```
## Put /api/task/stop/:taskId:
Cancels the task with the given name. It answers 200 with the cancellation status `true|false`

* **Parameter** taskId
* **Return**
## Put /api/task/stopAll
Cancels the running tasks. It returns a map with task name/stop statuses.
If the status is false, it means that the thread has not been stopped.

* **Return** 200 and the tasks stop result map

Example :
curl -XPUT localhost:8080/api/task/stopAll
## Post /api/task/findNames/:pipeline
Find names using the given pipeline :

- OPENNLP
- CORENLP
- IXAPIPE
- GATENLP
- MITIE

This endpoint is going to find all Documents that are not taggued with the given pipeline,
and extract named entities for all these documents.

* **Parameter** pipeline
* **Parameter** optionsWrapper
* **Return** 200 and the list of created tasks

Example :
```
curl -XPOST http://dsenv:8080/api/task/findNames/CORENLP
{"error":"java.lang.IllegalArgumentException: Unable to parse json"}
```
