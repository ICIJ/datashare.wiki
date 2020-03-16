Generated with https://github.com/ICIJ/fluent-http-apigen
# Table of Content
- [/api/batch](#/api/batch)
  - [Get /api/batch/search](#get__api_batch_search)
  - [Get /api/batch/search/:batchid](#get__api_batch_search__batchid)
  - [Options /api/batch/search](#options__api_batch_search)
  - [Options /api/batch/search/:batchid](#options__api_batch_search__batchid)
  - [Delete /api/batch/search/:batchid](#delete__api_batch_search__batchid)
  - [Patch /api/batch/search/:batchid](#patch__api_batch_search__batchid)
  - [Post /api/batch/search/:project](#post__api_batch_search__project)
  - [Post /api/batch/search/result/:batchid](#post__api_batch_search_result__batchid)
  - [Get /api/batch/search/result/csv/:batchid](#get__api_batch_search_result_csv__batchid)
  - [Delete /api/batch/search](#delete__api_batch_search)
- [/api/config](#/api/config)
  - [Get /api/config](#get__api_config)
  - [Options /api/config](#options__api_config)
  - [Patch /api/config](#patch__api_config)
- [/api](#/api)
  - [Get /api/:project/documents/src/:id?routing=:routing](#get__api__project_documents_src__id?routing=_routing)
  - [Post /api/:project/documents/batchUpdate/star](#post__api__project_documents_batchupdate_star)
  - [Post /api/:project/documents/batchUpdate/unstar](#post__api__project_documents_batchupdate_unstar)
  - [Get /api/:project/documents/starred](#get__api__project_documents_starred)
  - [Get /api/:projects/documents/tagged/:coma](#get__api__projects_documents_tagged__coma)
  - [Options /api/:project/documents/tags/:docId](#options__api__project_documents_tags__docid)
  - [Put /api/:project/documents/tags/:docId?routing=:routing](#put__api__project_documents_tags__docid?routing=_routing)
  - [Get /api/:project/documents/tags/:docId](#get__api__project_documents_tags__docid)
  - [Post /api/:projectId/documents/batchUpdate/tag](#post__api__projectid_documents_batchupdate_tag)
  - [Post /api/:project/documents/batchUpdate/untag](#post__api__project_documents_batchupdate_untag)
  - [Options /api/:project/documents/untag/:docId](#options__api__project_documents_untag__docid)
  - [Put /api/:project/documents/untag/:docId?routing=:routing](#put__api__project_documents_untag__docid?routing=_routing)
  - [Get /api/documents/starred](#get__api_documents_starred)
  - [Options /api/documents/star/:docId](#options__api_documents_star__docid)
  - [Put /api/documents/star/:docId](#put__api_documents_star__docid)
  - [Options /api/documents/unstar/:docId](#options__api_documents_unstar__docid)
  - [Put /api/documents/unstar/:docId](#put__api_documents_unstar__docid)
  - [Get /api/:project/documents/markedRead/:docId](#get__api__project_documents_markedread__docid)
  - [Post /api/documents/markRead/:docId](#post__api_documents_markread__docid)
  - [Post /api/documents/unmarkRead/:docId](#post__api_documents_unmarkread__docid)
  - [Post /api/:projectId/documents/batchUpdate/markRead](#post__api__projectid_documents_batchupdate_markread)
  - [Post /api/:project/documents/batchUpdate/unmarkRead](#post__api__project_documents_batchupdate_unmarkread)
- [/api/index](#/api/index)
  - [Put /api/index/:index](#put__api_index__index)
  - [Options /api/index/:index](#options__api_index__index)
  - [Post /api/index/search/:index/:path:](#post__api_index_search__index__path_)
  - [Get /api/index/search/:index/:path:](#get__api_index_search__index__path_)
  - [Head /api/index/search/:index/:path:](#head__api_index_search__index__path_)
  - [Options /api/index/search/:index/:path:](#options__api_index_search__index__path_)
- [/api](#/api)
  - [Get /api/:project/namedEntities/:id?routing=:documentId](#get__api__project_namedentities__id?routing=_documentid)
  - [Options /api/:project/namedEntities/hide/:mentionNorm](#options__api__project_namedentities_hide__mentionnorm)
  - [Put /api/:project/namedEntities/hide/:mentionNorm](#put__api__project_namedentities_hide__mentionnorm)
- [/ner](#/ner)
  - [Post /ner/findNames/:pipeline](#post__ner_findnames__pipeline)
- [/api](#/api)
  - [Get /api/:project/notes/:path:](#get__api__project_notes__path_)
  - [Get /api/:project/notes](#get__api__project_notes)
- [/api/project](#/api/project)
  - [Get /api/project/:id](#get__api_project__id)
  - [Get /api/project/isDownloadAllowed/:id](#get__api_project_isdownloadallowed__id)
  - [Options /api/project/:id](#options__api_project__id)
  - [Delete /api/project/:id](#delete__api_project__id)
- [/](#/)
  - [Get /](#get__)
  - [Get /config](#get__config)
  - [Get /version](#get__version)
- [/api/task](#/api/task)
  - [Get /api/task/all](#get__api_task_all)
  - [Get /api/task/:name](#get__api_task__name)
  - [Post /api/task/batchUpdate/index](#post__api_task_batchupdate_index)
  - [Post /api/task/batchUpdate/index/file](#post__api_task_batchupdate_index_file)
  - [Post /api/task/batchUpdate/index/:filePath:](#post__api_task_batchupdate_index__filepath_)
  - [Post /api/task/batchUpdate/scan/:filePath:](#post__api_task_batchupdate_scan__filepath_)
  - [Post /api/task/clean](#post__api_task_clean)
  - [Post /api/task/batchSearch](#post__api_task_batchsearch)
  - [Put /api/task/stop/:taskId:](#put__api_task_stop__taskid_)
  - [Put /api/task/stopAll](#put__api_task_stopall)
  - [Post /api/task/findNames/:pipeline](#post__api_task_findnames__pipeline)
  - [JsonInclude /api/taskJsonInclude](#jsoninclude__api_taskjsoninclude)
- [/api/users](#/api/users)
  - [Get /api/users/me](#get__api_users_me)


# <a name="/api/batch"></a>/api/batch
## <a name="get__api_batch_search"></a> Get /api/batch/search
Retrieve the batch search list for the user issuing the request.

* **Return** 200 and the list of batch searches

Example :
```
curl localhost:8080/api/batch/search 
[{"uuid":"f74432db-9ae8-401d-977c-5c44a124f2c8","published":true,"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare"},"name":"test1","description":"desc 1","queries":{"Skype":0,"Trump":0},"state":"SUCCESS","user":{"id":"apigen"},"date":"2019-10-15T15:41:18.634+0000","fileTypes":[],"paths":[],"fuzziness":0,"phraseMatches":true,"nbResults":0,"errorMessage":null},{"uuid":"b7bee2d8-5ede-4c56-8b69-987629742146","published":true,"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare"},"name":"search1","description":"desc 1","queries":{"Skype":0,"Trump":0},"state":"SUCCESS","user":{"id":"apigen"},"date":"2019-10-15T14:01:21.008+0000","fileTypes":[],"paths":[],"fuzziness":0,"phraseMatches":true,"nbResults":0,"errorMessage":null}]
```
## <a name="get__api_batch_search__batchid"></a> Get /api/batch/search/:batchid
Retrieve the batch search with the given id

* **Parameter** batchId
* **Return** 200 and the batch search

Example :
```
curl localhost:8080/api/batch/search/b7bee2d8-5ede-4c56-8b69-987629742146 
{"uuid":"b7bee2d8-5ede-4c56-8b69-987629742146","published":true,"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare"},"name":"search1","description":"desc 1","queries":{"Skype":0,"Trump":0},"state":"SUCCESS","user":{"id":"apigen"},"date":"2019-10-15T14:01:21.008+0000","fileTypes":[],"paths":[],"fuzziness":0,"phraseMatches":true,"nbResults":0,"errorMessage":null}
```
## <a name="options__api_batch_search"></a> Options /api/batch/search
preflight request

* **Return** 200 DELETE
## <a name="options__api_batch_search__batchid"></a> Options /api/batch/search/:batchid
preflight resquest for removal of one batchsearch

* **Parameter** batchId
* **Return** 200 DELETE
## <a name="delete__api_batch_search__batchid"></a> Delete /api/batch/search/:batchid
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:10 GMT; max-age=2147483647

```

## <a name="patch__api_batch_search__batchid"></a> Patch /api/batch/search/:batchid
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:10 GMT; max-age=2147483647

{"error":""}
```

## <a name="post__api_batch_search__project"></a> Post /api/batch/search/:project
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
## <a name="post__api_batch_search_result__batchid"></a> Post /api/batch/search/result/:batchid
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
## <a name="get__api_batch_search_result_csv__batchid"></a> Get /api/batch/search/result/csv/:batchid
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
## <a name="delete__api_batch_search"></a> Delete /api/batch/search
Delete batch searches and results for the current user.

Returns 204 (No Content) if rows have been removed and 404 if nothing has been done (i.e. not found).

* **Return** 204 or 404

Example :
```
curl -XDELETE localhost:8080/api/batch/search

```
# <a name="/api/config"></a>/api/config
## <a name="get__api_config"></a> Get /api/config
gets the private datashare configuration with user's information

* **Return** 200 and the json config

Example :
```
curl -i localhost:8080/api/config
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: a973b8360346138271326b94b46999f3
Content-Length: 882
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:10 GMT; max-age=2147483647

{"parserParallelism":"1","cors":"*","dataDir":"doc/apigen/docs","parallelism":"8","scrollSlices":"1","backHost":"http://localhost:8888","elasticsearchDataPath":"/home/datashare/es","redisPoolSize":"1","protectedUriPrefix":"/api/","mode":"LOCAL","previewHost":"http://localhost:5000","clusterName":"datashare","nlpParallelism":"1","busType":"memory","defaultProject":"apigen-datashare","scrollSize":"1000","ocr":"true","oauthAuthorizeUrl":"http://xemx:3001/oauth/authorize","dataSourceUrl":"jdbc:sqlite:file:/home/dev/src/datashare/doc/apigen/apigen.db","oauthTokenUrl":"http://xemx:3001/oauth/token","defaultUserName":"apigen","frontHost":"http://localhost:","tcpListenPort":"8080","queueName":"extract:queue","oauthApiUrl":"http://xemx:3001/api/v1/me.json","stages":"SCAN,SCANIDX,DEDUPLICATE,INDEX,NLP","queueType":"memory","filterSet":"extract:filter","sessionTtlSeconds":"43200"}
```
## <a name="options__api_config"></a> Options /api/config
Preflight for config.

* **Parameter** context
* **Return** 200 with PATCH
## <a name="patch__api_config"></a> Patch /api/config
update the datashare configuration with provided body. It will save the configuration on disk.

Returns 404 if configuration is not found. It means that the configuration file has not been set (or is not readable)

The configuration priority is basically
DS_DOCKER_* variables > -c file > classpath:datashare.properties > command line. I.e. :

- DS_DOCKER_* variables will be taken and override all keys (if any similar keys exist)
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:10 GMT; max-age=2147483647

{"error":""}
```
# <a name="/api"></a>/api
## <a name="get__api__project_documents_src__id?routing=_routing"></a> Get /api/:project/documents/src/:id?routing=:routing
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:10 GMT; max-age=2147483647

This is an embedded doc test on behalf of our client 'Skype Ltd.'.

What is Skype Ltd. ?

Skype Ltd. is for doing things together, whenever you’re apart. 

With Skype Ltd., you can share a story, celebrate a birthday, learn a language, hold a meeting, work with colleagues – just about anything you need to do together every day. You can use Skype Ltd. on whatever works best for you - on your phone or computer or a TV with Skype Ltd. on it. It is free to start using Skype Ltd. - to speak, see and instant message other people on Skype Ltd. for example. You can even try out group video, with the latest version of Skype Ltd.

Skype is heavily used by a lot of people around the world. For example Trump is using frequently skype app to discuss all political issues with his advisors.

Don't hesitate to contact us on contact@skype.com.
```
## <a name="post__api__project_documents_batchupdate_star"></a> Post /api/:project/documents/batchUpdate/star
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:10 GMT; max-age=2147483647

1
```
## <a name="post__api__project_documents_batchupdate_unstar"></a> Post /api/:project/documents/batchUpdate/unstar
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:10 GMT; max-age=2147483647

1
```
## <a name="get__api__project_documents_starred"></a> Get /api/:project/documents/starred
Retrieves the list of starred document for a given project.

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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:10 GMT; max-age=2147483647

[]
```
## <a name="get__api__projects_documents_tagged__coma"></a> Get /api/:projects/documents/tagged/:coma
Retrieves the list of tagged document with tag "tag" for the given project id.

This service doesn't need to have the document stored in the database (no join is made)

* **Parameter** projectId
* **Parameter** comaSeparatedTags
* **Return** 200

Example :
```
curl -i localhost:8080/api/apigen-datashare/documents/tagged/tag_01,tag_02
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: d751713988987e9331980363e24189ce
Content-Length: 2
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:10 GMT; max-age=2147483647

[]
```
## <a name="options__api__project_documents_tags__docid"></a> Options /api/:project/documents/tags/:docId
preflight request

* **Parameter** projectId
* **Parameter** docId
* **Return** 200 PUT
## <a name="put__api__project_documents_tags__docid?routing=_routing"></a> Put /api/:project/documents/tags/:docId?routing=:routing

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
## <a name="get__api__project_documents_tags__docid"></a> Get /api/:project/documents/tags/:docId
Gets all the tags from a document with the user and timestamp.
* **Parameter** projectId
* **Parameter** docId
* **Return** 200 and the list of tags

Example :
```
curl  http://localhost:8080/api/apigen-datashare/documents/tags/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
[]
```
## <a name="post__api__projectid_documents_batchupdate_tag"></a> Post /api/:projectId/documents/batchUpdate/tag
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:11 GMT; max-age=2147483647

```
## <a name="post__api__project_documents_batchupdate_untag"></a> Post /api/:project/documents/batchUpdate/untag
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:11 GMT; max-age=2147483647

{"error":""}
```
## <a name="options__api__project_documents_untag__docid"></a> Options /api/:project/documents/untag/:docId
preflight request

* **Parameter** projectId
* **Parameter** docId
* **Return** 200 PUT
## <a name="put__api__project_documents_untag__docid?routing=_routing"></a> Put /api/:project/documents/untag/:docId?routing=:routing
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
## <a name="get__api_documents_starred"></a> Get /api/documents/starred
Retrieves the list of starred document for all projects.

This service needs to have the document stored in the database.

* **Return** 200 and the list of Documents

```
curl localhost:8080/api/documents/starred
[]
```
## <a name="options__api_documents_star__docid"></a> Options /api/documents/star/:docId
preflight request
* **Parameter** docId
* **Return** 200 PUT
## <a name="put__api_documents_star__docid"></a> Put /api/documents/star/:docId
Star the document with id docId
* **Parameter** docId
* **Return** 201 if the document has been starred else 200

```
curl localhost:8080/api/documents/star/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
{"error":""}
```
## <a name="options__api_documents_unstar__docid"></a> Options /api/documents/unstar/:docId
preflight request
* **Parameter** docId
* **Return** 200 PUT
## <a name="put__api_documents_unstar__docid"></a> Put /api/documents/unstar/:docId
Star the document with id docId
* **Parameter** docId
* **Return** 201 if the document has been starred else 200
```
curl localhost:8080/api/document/unstar/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
{"error":""}
```
## <a name="get__api__project_documents_markedread__docid"></a> Get /api/:project/documents/markedRead/:docId
Get all users who marked read a document
* **Parameter** projectId
* **Parameter** docId
* **Return** 200 and the list of tags

Example :
```
curl  http://localhost:8080/api/apigen-datashare/documents/markedRead/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
[]
```
## <a name="post__api_documents_markread__docid"></a> Post /api/documents/markRead/:docId
Mark the document read by the user with id docId
* **Parameter** docId
* **Return** 201 if the document has been marked else 200
```
curl -i -XPOST localhost:8080/api/document/markRead/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
HTTP/1.1 404 Not Found
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:11 GMT; max-age=2147483647

{"error":""}
```
## <a name="post__api_documents_unmarkread__docid"></a> Post /api/documents/unmarkRead/:docId
Unmark the document read by the user with id docId
* **Parameter** docId
* **Return** 201 if the document has been unmarked else 200
```
curl -i -XPOST localhost:8080/api/document/unmarkRead/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
HTTP/1.1 404 Not Found
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:11 GMT; max-age=2147483647

{"error":""}
```
## <a name="post__api__projectid_documents_batchupdate_markread"></a> Post /api/:projectId/documents/batchUpdate/markRead
Group mark the documents "read". The id list is passed in the request body as a json list.

It answers 200 if the change as been done and the number of documents updated in the response body.
* **Parameter** projectId
* **Parameter** docIds as json
* **Return** 200 and the number of documents marked

Example :
```
curl -i -XPOST -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/batchUpdate/markRead -d '["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f"]'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: c4ca4238a0b923820dcc509a6f75849b
Content-Length: 1
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:11 GMT; max-age=2147483647

1
```
## <a name="post__api__project_documents_batchupdate_unmarkread"></a> Post /api/:project/documents/batchUpdate/unmarkRead
Group unmark the documents. The id list is passed in the request body as a json list.

It answers 200 if the change as been done and the number of documents updated in the response body.

* **Parameter** projectId
* **Parameter** docIds as json
* **Return** 200 and the number of documents unmarked

Example :
```
curl -i -XPOST -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/batchUpdate/unmarkRead -d '["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f", "unknownId"]'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: c4ca4238a0b923820dcc509a6f75849b
Content-Length: 1
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:11 GMT; max-age=2147483647

1
```
# <a name="/api/index"></a>/api/index
## <a name="put__api_index__index"></a> Put /api/index/:index
Create the index for the current user if it doesn't exist.

* **Return** 201 (Created) or 200 if it already exists

Example :
```
curl -i -XPUT localhost:8080/api/index/apigen-datashare
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Length: 0
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:11 GMT; max-age=2147483647

```
## <a name="options__api_index__index"></a> Options /api/index/:index
Preflight for index creation.

* **Parameter** index
* **Return** 200 with PUT
## <a name="post__api_index_search__index__path_"></a> Post /api/index/search/:index/:path:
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
## <a name="get__api_index_search__index__path_"></a> Get /api/index/search/:index/:path:
Search GET request to Elasticsearch

* **Parameter** index
* **Parameter** path
* **Return** 200 or http error from Elasticsearch

Example :
```
curl -H 'Content-Type: application/json' http://dsenv:8080/api/index/search/datashare/_search?q=type:NamedEntity
{"error":"net.codestory.http.errors.UnauthorizedException"}
```
## <a name="head__api_index_search__index__path_"></a> Head /api/index/search/:index/:path:
Head request useful for JS api (for example to test if an index exists)

* **Parameter** index
* **Parameter** path
* **Return** 200
## <a name="options__api_index_search__index__path_"></a> Options /api/index/search/:index/:path:
Prefligth option request

* **Parameter** index
* **Parameter** path
* **Return** 200
# <a name="/api"></a>/api
## <a name="get__api__project_namedentities__id?routing=_documentid"></a> Get /api/:project/namedEntities/:id?routing=:documentId
Returns the named entity with given id and document id.

* **Parameter** id
* **Parameter** documentId the root document
* **Return** 200

Example :
```
 curl "localhost:8080/api/apigen-datashare/namedEntities/4c262715b69f33e9ba69c794cc37ce6a90081fa124ca2ef67ab4f0654c72cb250e08f1f8455fbf8e4331f8955300c83a?routing=bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f"
{"category":"ORGANIZATION","mention":"Skype Ltd.","offset":54,"documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","extractor":"CORENLP","extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","id":"4c262715b69f33e9ba69c794cc37ce6a90081fa124ca2ef67ab4f0654c72cb250e08f1f8455fbf8e4331f8955300c83a","partsOfSpeech":null,"hidden":false}
```
## <a name="options__api__project_namedentities_hide__mentionnorm"></a> Options /api/:project/namedEntities/hide/:mentionNorm
preflight request for hide
* **Parameter** mentionNorm
* **Return** 200 PUT
## <a name="put__api__project_namedentities_hide__mentionnorm"></a> Put /api/:project/namedEntities/hide/:mentionNorm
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:11 GMT; max-age=2147483647

{"error":""}
```
# <a name="/ner"></a>/ner
## <a name="post__ner_findnames__pipeline"></a> Post /ner/findNames/:pipeline
When datashare is launched in NER mode (without index) it exposes a name finding HTTP API. The text is sent with the HTTP body.

* **Parameter** pipeline to use
* **Parameter** text to analyse in the request body
* **Return** list of NamedEntities annotations

Example :
```
curl -XPOST http://dsenv:8080/ner/findNames/CORENLP -d "Please find attached a PDF copy of the advance tax clearance obtained for our client John Doe."
[{"category":"PERSON","mention":"John Doe","offset":85,"documentId":"inline","rootDocument":"inline","extractor":"CORENLP","extractorLanguage":"ENGLISH","mentionNorm":"john doe","id":"0f3d791ebfdb2e5ff8f496f7ea7a209831d468732e7237795df9036cf4f7e30565dac54a515f03e75a93e5beb390ec3c","partsOfSpeech":null,"hidden":false}]
```
# <a name="/api"></a>/api
## <a name="get__api__project_notes__path_"></a> Get /api/:project/notes/:path:
Gets the list of notes for a project and a document path.

if we have on disk:

```
/a/b/doc1
/a/c/doc2
/d/doc3
```

And in database

projectId | path | note | variant
--- | --- | --- | ---
p1 | a | note A | info
p1 | a/b | note B | danger

then :
- `GET /api/p1/notes/a/b/doc1` will return note A and B
- `GET /api/p1/notes/a/c/doc2` will return note A
- `GET /api/p1/notes/d/doc3` will return an empty list

If the user doesn't have access to the project she gets a 403 Forbidden

* **Parameter** project the project the note belongs to
* **Parameter** documentPath the document path
* **Parameter** context HTTP context containing the user
* **Return** list of Note that match the document path

Example:
```
curl localhost:8080/api/apigen-datashare/notes/path/to/note/for/doc.txt
[{"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare"},"path":"path/to/note","note":"this is a note","variant":"info"}]
```
## <a name="get__api__project_notes"></a> Get /api/:project/notes
Gets the list of notes for a project.

If the user doesn't have access to the project she gets a 403 Forbidden

* **Parameter** project the project the note belongs to
* **Parameter** context HTTP context containing the user
* **Return** list of Note related to the project

Example:
```
curl localhost:8080/api/apigen-datashare/notes
[{"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare"},"path":"path/to/note","note":"this is a note","variant":"info"}]
```
# <a name="/api/project"></a>/api/project
## <a name="get__api_project__id"></a> Get /api/project/:id
Gets the project information for the given project id.

* **Parameter** id
* **Return** 200 and the project from database if it exists else a transient one

Example :

```
curl -H 'Content-Type:application/json' localhost:8080/api/project/apigen-datashare
{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare"}
```
)
## <a name="get__api_project_isdownloadallowed__id"></a> Get /api/project/isDownloadAllowed/:id
Returns if the project is allowed with this network route : in datashare database
there is the project table that can specify an IP mask that is allowed per project.
If the client IP is not in the range, then the file download will be forbidden.

* **Parameter** id
* **Return** 200 or 403 (Forbidden)

Example :
```
curl -i -H 'Content-Type:application/json' localhost:8080/api/project/isDownloadAllowed/apigen-datashare
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Length: 0
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:17 GMT; max-age=2147483647

```
Example :
```
curl -i -H 'Content-Type:application/json' localhost:8080/api/project/isDownloadAllowed/disallowed-project
HTTP/1.1 403 Forbidden
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:17 GMT; max-age=2147483647

{"error":""}
```
## <a name="options__api_project__id"></a> Options /api/project/:id
Preflight option request
* **Parameter** id
* **Return** 200 DELETE
## <a name="delete__api_project__id"></a> Delete /api/project/:id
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
HTTP/1.1 500 Internal Server Error
Content-Type: application/json;charset=UTF-8
ETag: c5eb8c95b0f9d9607f0ca0dbb7e50f0b
Content-Length: 66
Connection: keep-alive

```
# <a name="/"></a>/
## <a name="get__"></a> Get /
gets the root of the front-end app ie: ./app/index.html

if pluginsDir is set, it will add in the index the tag <script src="plugins/my_plugin/index.js"></script>
else it will return the index.html content as is

* **Return** the content of index.html file
## <a name="get__config"></a> Get /config
gets the public (i.e. without user's information) datashare configuration parameters.

* **Return** 200

Example :
```
curl -i localhost:8080/config
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: 4426e23b2b0b8533c4be546295d51c4a
Content-Length: 894
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:17 GMT; max-age=2147483647

{"parserParallelism":"1","cors":"*","dataDir":"doc/apigen/docs","parallelism":"8","foo":"bar","scrollSlices":"1","backHost":"http://localhost:8888","elasticsearchDataPath":"/home/datashare/es","redisPoolSize":"1","protectedUriPrefix":"/api/","mode":"LOCAL","previewHost":"http://localhost:5000","clusterName":"datashare","nlpParallelism":"1","busType":"memory","defaultProject":"apigen-datashare","scrollSize":"1000","ocr":"true","oauthAuthorizeUrl":"http://xemx:3001/oauth/authorize","dataSourceUrl":"jdbc:sqlite:file:/home/dev/src/datashare/doc/apigen/apigen.db","oauthTokenUrl":"http://xemx:3001/oauth/token","defaultUserName":"apigen","frontHost":"http://localhost:","tcpListenPort":"8080","queueName":"extract:queue","oauthApiUrl":"http://xemx:3001/api/v1/me.json","stages":"SCAN,SCANIDX,DEDUPLICATE,INDEX,NLP","queueType":"memory","filterSet":"extract:filter","sessionTtlSeconds":"43200"}
```
## <a name="get__version"></a> Get /version
Gets the versions (front/back/docker) of datashare.

* **Return** 200

Example :
```
curl -i localhost:8080/version
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: 3553b8efee761788311ca4544138d6c8
Content-Length: 739
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:17 GMT; max-age=2147483647

{"git.build.user.email":"bthomas@icij.org","git.build.host":"dev","git.dirty":"false","git.remote.origin.url":"git@github.com:ICIJ/datashare.git","git.closest.tag.name":"","git.commit.id.describe-short":"26fb5a2","git.commit.user.email":"bthomas@icij.org","git.commit.time":"2020-03-16T16:29:43+0000","git.commit.message.full":"[release] 5.9.0","git.build.version":"5.9.0","git.commit.message.short":"[release] 5.9.0","git.commit.id.abbrev":"26fb5a2","git.branch":"master","git.build.user.name":"Bruno Thomas","git.closest.tag.commit.count":"","git.commit.id.describe":"26fb5a2","git.commit.id":"26fb5a273ba36dd61597809d236c81082025e7eb","git.tags":"5.9.0","git.build.time":"2020-03-16T16:42:55+0000","git.commit.user.name":"Bruno Thomas"}
```
# <a name="/api/task"></a>/api/task
## <a name="get__api_task_all"></a> Get /api/task/all
gets all the user tasks

* **Return** 200 and the list of tasks

Example :
```
curl localhost:8080/api/task/all
[]
```
## <a name="get__api_task__name"></a> Get /api/task/:name
gets one task with its id

* **Parameter** id
* **Return** 200

Example :
```
curl localhost:8080/api/task/21148262
{"error":"java.lang.NullPointerException"}
```
## <a name="post__api_task_batchupdate_index"></a> Post /api/task/batchUpdate/index
index files from the queue

* **Parameter** optionsWrapper wrapper for options json
* **Return** 200 and json task

Example :
```
curl -XPOST localhost:8080/api/task/batchUpdate/index -d '{}'
{"name":"org.icij.datashare.tasks.IndexTask@30ab01c0","state":"RUNNING","progress":"NaN"}
```
## <a name="post__api_task_batchupdate_index_file"></a> Post /api/task/batchUpdate/index/file
Indexes files in a directory (with docker, it is the mounted directory that is scanned)

* **Parameter** optionsWrapper
* **Return** 200 and the list of tasks created

Example :
```
curl -XPOST localhost:8080/api/task/batchUpdate/index/file -d '{}'
[{"name":"org.icij.datashare.tasks.ScanTask@811d20a","state":"RUNNING","progress":-2.0},{"name":"org.icij.datashare.tasks.IndexTask@4d146c57","state":"RUNNING","progress":0.0}]
```
## <a name="post__api_task_batchupdate_index__filepath_"></a> Post /api/task/batchUpdate/index/:filePath:
Indexes all files of a directory with the given path.

* **Parameter** filePath
* **Parameter** optionsWrapper
* **Return** 200 and the list of created tasks

Example $(curl -XPOST localhost:8080/api/task/batchUpdate/index/home/dev/myfile.txt)
## <a name="post__api_task_batchupdate_scan__filepath_"></a> Post /api/task/batchUpdate/scan/:filePath:
Scans recursively a directory with the given path

* **Parameter** filePath
* **Parameter** optionsWrapper
* **Return** 200 and the task created

Example :
```
curl -XPOST localhost:8080/api/task/batchUpdate/index/home/dev/mydir
{"error":"java.lang.IllegalArgumentException: Unable to parse json"}
```
## <a name="post__api_task_clean"></a> Post /api/task/clean
Cleans all DONE tasks.

* **Return** 200 and the list of removed tasks

Example :
```
curl -XPOST -d '{}' http://dsenv:8080/api/task/clean/
{"error":""}
```
## <a name="post__api_task_batchsearch"></a> Post /api/task/batchSearch
Run batch searches

* **Return** 200 and the created task

Example :
```
curl -XPOST localhost:8080/api/task/batchSearch
{"name":"org.icij.datashare.tasks.BatchSearchRunner@79f5afe8","state":"RUNNING","progress":0.0}
```
## <a name="put__api_task_stop__taskid_"></a> Put /api/task/stop/:taskId:
Cancels the task with the given name. It answers 200 with the cancellation status `true|false`

* **Parameter** taskId
* **Return**
## <a name="put__api_task_stopall"></a> Put /api/task/stopAll
Cancels the running tasks. It returns a map with task name/stop statuses.
If the status is false, it means that the thread has not been stopped.

* **Return** 200 and the tasks stop result map

Example :
curl -XPUT localhost:8080/api/task/stopAll
## <a name="post__api_task_findnames__pipeline"></a> Post /api/task/findNames/:pipeline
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
## <a name="jsoninclude__api_taskjsoninclude"></a> JsonInclude /api/taskJsonInclude
# <a name="/api/users"></a>/api/users
## <a name="get__api_users_me"></a> Get /api/users/me
gets the user's session information

* **Return** 200 and the user map

Example :
```
curl -i localhost:8080/api/users/me
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: 3331a627f41770a679789897c3daecd3
Content-Length: 57
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Sat, 03-Apr-2088 19:59:19 GMT; max-age=2147483647

{"datashare_indices":["apigen-datashare"],"uid":"apigen"}
```
