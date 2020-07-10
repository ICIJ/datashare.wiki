Generated with https://github.com/ICIJ/fluent-http-apigen
# Table of Content
- [/api/key](#/api/key)
  - [Put /api/key/create](#put__api_key_create)
- [/api/batch](#/api/batch)
  - [Get /api/batch/search](#get__api_batch_search)
  - [Get /api/batch/search/:batchid](#get__api_batch_search__batchid)
  - [Get /api/batch/search/:batchid/queries](#get__api_batch_search__batchid_queries)
  - [Options /api/batch/search](#options__api_batch_search)
  - [Options /api/batch/search/:batchid](#options__api_batch_search__batchid)
  - [Delete /api/batch/search/:batchid](#delete__api_batch_search__batchid)
  - [Patch /api/batch/search/:batchid](#patch__api_batch_search__batchid)
  - [Post /api/batch/search/:project](#post__api_batch_search__project)
  - [Post /api/batch/search/result/:batchid](#post__api_batch_search_result__batchid)
  - [Get /api/batch/search/result/csv/:batchid](#get__api_batch_search_result_csv__batchid)
  - [Delete /api/batch/search](#delete__api_batch_search)
- [/api](#/api)
  - [Get /api/:project/documents/src/:id?routing=:routing](#get__api__project_documents_src__id?routing=_routing)
  - [Post /api/:project/documents/batchUpdate/star](#post__api__project_documents_batchupdate_star)
  - [Post /api/:project/documents/batchUpdate/unstar](#post__api__project_documents_batchupdate_unstar)
  - [Get /api/:project/documents/starred](#get__api__project_documents_starred)
  - [Get /api/:projects/documents/tagged/:coma](#get__api__projects_documents_tagged__coma)
  - [Options /api/:project/documents/tags/:docId](#options__api__project_documents_tags__docid)
  - [Put /api/:project/documents/tags/:docId?routing=:routing](#put__api__project_documents_tags__docid?routing=_routing)
  - [Get /api/:project/documents/tags/:docId](#get__api__project_documents_tags__docid)
  - [Post /api/:project/documents/batchUpdate/tag](#post__api__project_documents_batchupdate_tag)
  - [Post /api/:project/documents/batchUpdate/untag](#post__api__project_documents_batchupdate_untag)
  - [Options /api/:project/documents/untag/:docId](#options__api__project_documents_untag__docid)
  - [Put /api/:project/documents/untag/:docId?routing=:routing](#put__api__project_documents_untag__docid?routing=_routing)
  - [Get /api/documents/starred](#get__api_documents_starred)
  - [Get /api/users/recommendations?project=:project](#get__api_users_recommendations?project=_project)
  - [Get /api/users/recommendationsby?project=:project](#get__api_users_recommendationsby?project=_project)
  - [Get /api/:project/documents/recommendations?userids=:coma](#get__api__project_documents_recommendations?userids=_coma)
  - [Post /api/:project/documents/batchUpdate/recommend](#post__api__project_documents_batchupdate_recommend)
  - [Post /api/:project/documents/batchUpdate/unrecommend](#post__api__project_documents_batchupdate_unrecommend)
- [/api/index](#/api/index)
  - [Put /api/index/:index](#put__api_index__index)
  - [Options /api/index/:index](#options__api_index__index)
  - [Head /api/index/search/:path:](#head__api_index_search__path_)
  - [Post /api/index/search/:path:](#post__api_index_search__path_)
  - [Get /api/index/search/:path:](#get__api_index_search__path_)
  - [Options /api/index/search/:path:](#options__api_index_search__path_)
- [/api](#/api)
  - [Get /api/:project/namedEntities/:id?routing=:documentId](#get__api__project_namedentities__id?routing=_documentid)
  - [Options /api/:project/namedEntities/hide/:mentionNorm](#options__api__project_namedentities_hide__mentionnorm)
  - [Put /api/:project/namedEntities/hide/:mentionNorm](#put__api__project_namedentities_hide__mentionnorm)
- [/api/ner](#/api/ner)
  - [Get /api/ner/pipelines](#get__api_ner_pipelines)
  - [Post /api/ner/findNames/:pipeline](#post__api_ner_findnames__pipeline)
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
  - [Get /settings](#get__settings)
  - [Get /version](#get__version)
- [/api/settings](#/api/settings)
  - [Get /api/settings](#get__api_settings)
  - [Options /api/settings](#options__api_settings)
  - [Patch /api/settings](#patch__api_settings)
- [/api](#/api)
  - [Get /api/status](#get__api_status)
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


# <a name="/api/key"></a>/api/key
## <a name="put__api_key_create"></a> Put /api/key/create
Creates a new private key and saves its 384 hash into database for current user.

"/api/key" resource is available only in SERVER mode.

Returns JSON like :
```
{"apiKey":"SrcasvUmaAD6NsZ3+VmUkFFWVfRggIRNmWR5aHx7Kfc="}
```

* **Parameter** context
* **Return** 201 (created) or error
@throws Exception
# <a name="/api/batch"></a>/api/batch
## <a name="get__api_batch_search"></a> Get /api/batch/search
Retrieve the batch search list for the user issuing the request.

* **Return** 200 and the list of batch searches

Example :
```
curl localhost:8080/api/batch/search 
[{"uuid":"f74432db-9ae8-401d-977c-5c44a124f2c8","published":true,"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare"},"name":"test1","description":"desc 1","user":{"id":"apigen","name":null,"email":null,"provider":"local","details":{},"projects":[],"jsonDetails":"{}"},"state":"SUCCESS","date":"2019-10-15T15:41:18.634+0000","nbQueries":2,"nbResults":0},{"uuid":"b7bee2d8-5ede-4c56-8b69-987629742146","published":true,"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare"},"name":"search1","description":"desc 1","user":{"id":"apigen","name":null,"email":null,"provider":"local","details":{},"projects":[],"jsonDetails":"{}"},"state":"SUCCESS","date":"2019-10-15T14:01:21.008+0000","nbQueries":2,"nbResults":0}]
```
## <a name="get__api_batch_search__batchid"></a> Get /api/batch/search/:batchid
Retrieve the batch search with the given id

* **Parameter** batchId
* **Return** 200 and the batch search

Example :
```
curl localhost:8080/api/batch/search/b7bee2d8-5ede-4c56-8b69-987629742146 
{"uuid":"b7bee2d8-5ede-4c56-8b69-987629742146","published":true,"project":{"name":"apigen-datashare","sourcePath":"file:///vault/apigen-datashare"},"name":"search1","description":"desc 1","user":{"id":"apigen","name":null,"email":null,"provider":"local","details":{},"projects":[],"jsonDetails":"{}"},"state":"SUCCESS","date":"2019-10-15T14:01:21.008+0000","nbQueries":2,"nbResults":0,"queries":{"Skype":0,"Trump":0},"fileTypes":[],"paths":[],"fuzziness":0,"phraseMatches":true,"errorMessage":null}
```
## <a name="get__api_batch_search__batchid_queries"></a> Get /api/batch/search/:batchid/queries
Retrieve the batch search queries with the given batch id and returns a list of strings UTF-8 encoded

if the request parameter format is set with csv, then it will answer with
content-disposition attachment (file downloading)

* **Parameter** batchId
* **Return** 200 and the batch search

Example :
```
curl localhost:8080/api/batch/search/b7bee2d8-5ede-4c56-8b69-987629742146/queries?format=csv 
Skype
Trump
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
curl -i -XDELETE localhost:8080/api/batch/search/unknown_id
HTTP/1.1 404 Not Found
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

{"error":""}
```

## <a name="patch__api_batch_search__batchid"></a> Patch /api/batch/search/:batchid
Update batch search with the given id.

Returns 200 and 404 if there is no batch id
If the user issuing the request is not the same as the batch owner in database, it will do nothing (thus returning 404)

* **Return** 200 or 404

Example :
```
curl -i -XPATCH localhost:8080/api/batch/search/f74432db-9ae8-401d-977c-5c44a124f2c8 -H 'Content-Type: application/json' -d '{"data": {"published": true}}'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Length: 0
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

```

## <a name="post__api_batch_search__project"></a> Post /api/batch/search/:project
Creates a new batch search. This is a multipart form with 8 fields :
name, description, csvFile, published, fileTypes, paths, fuzziness, phrase_matches

No matter the order. The name and csv file are mandatory else it will return 400 (bad request)
Queries with less than two characters are filtered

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
HTTP/1.1 200 OK
Content-Disposition: attachment;filename="f74432db-9ae8-401d-977c-5c44a124f2c8.csv"
Access-Control-Allow-Origin: *
Content-Type: text/csv
ETag: af6a4e9eda7d0238b038668b4c9bd004
Content-Length: 1081
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

"query", "documentUrl", "documentId","rootId","contentType","contentLength","documentPath","creationDate","documentNumber"
"Skype","localhost:8080/#/d/apigen-datashare/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","text/plain","854","doc1.txt","null","0"
"Trump","localhost:8080/#/d/apigen-datashare/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","text/plain","854","doc1.txt","null","0"
```
## <a name="delete__api_batch_search"></a> Delete /api/batch/search
Delete batch searches and results for the current user.

Returns 204 (No Content) if rows have been removed and 404 if nothing has been done (i.e. not found).

* **Return** 204 or 404

Example :
```
curl -XDELETE localhost:8080/api/batch/search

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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

This is an embedded doc test on behalf of our client 'Skype Ltd.'.

What is Skype Ltd. ?

Skype Ltd. is for doing things together, whenever you’re apart. 

With Skype Ltd., you can share a story, celebrate a birthday, learn a language, hold a meeting, work with colleagues – just about anything you need to do together every day. You can use Skype Ltd. on whatever works best for you - on your phone or computer or a TV with Skype Ltd. on it. It is free to start using Skype Ltd. - to speak, see and instant message other people on Skype Ltd. for example. You can even try out group video, with the latest version of Skype Ltd.

Skype is heavily used by a lot of people around the world. For example Trump is using frequently skype app to discuss all political issues with his advisors.

Don't hesitate to contact us on contact@skype.com.
```
## <a name="post__api__project_documents_batchupdate_star"></a> Post /api/:project/documents/batchUpdate/star
Group star the documents. The id list is passed in the request body as a json list.

It answers 200 if the change has been done and the number of documents updated in the response body.
* **Parameter** projectId
* **Parameter** docIds as json
* **Return** 200 and the number of documents updated

Example :
```
curl -i -XPOST -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/batchUpdate/star -d '["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f"]'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: f3e08ec610a65d7274b42ef66cfb631f
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

{"result":0}
```
## <a name="post__api__project_documents_batchupdate_unstar"></a> Post /api/:project/documents/batchUpdate/unstar
Group unstar the documents. The id list is passed in the request body as a json list.

It answers 200 if the change has been done and the number of documents updated in the response body.

* **Parameter** projectId
* **Parameter** docIds as json in body
* **Return** 200 and the number of documents unstarred

Example :
```
curl -i -XPOST -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/batchUpdate/unstar -d '["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f", "unknownId"]'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: cb9cba297da561bff19badc2a44c6b93
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

{"result":1}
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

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
curl -XPUT -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/tags/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f -d '["tag1","tag2"]'

```
## <a name="get__api__project_documents_tags__docid"></a> Get /api/:project/documents/tags/:docId
Gets all the tags from a document with the user and timestamp.
* **Parameter** projectId
* **Parameter** docId
* **Return** 200 and the list of tags

Example :
```
curl  http://localhost:8080/api/apigen-datashare/documents/tags/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
[{"label":"tag1","creationDate":"2020-07-10T08:14:06.718+0000","user":{"id":null,"name":null,"email":null,"provider":"local","details":{},"projects":[],"jsonDetails":"{}"}},{"label":"tag2","creationDate":"2020-07-10T08:14:06.718+0000","user":{"id":null,"name":null,"email":null,"provider":"local","details":{},"projects":[],"jsonDetails":"{}"}}]
```
## <a name="post__api__project_documents_batchupdate_tag"></a> Post /api/:project/documents/batchUpdate/tag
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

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
curl -i -XPUT -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/untag/bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f -d '["tag1"]'
HTTP/1.1 201 Created
Access-Control-Allow-Origin: *
Content-Length: 0
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

```
## <a name="get__api_documents_starred"></a> Get /api/documents/starred
Retrieves the list of starred document for all projects.

This service needs to have the document stored in the database.

* **Return** 200 and the list of Documents

```
curl localhost:8080/api/documents/starred
[]
```
## <a name="get__api_users_recommendations?project=_project"></a> Get /api/users/recommendations?project=:project
Retrieves the list of users who marked read a document for the given project id.

* **Parameter** projectId
* **Return** 200

Example :
```
curl -i localhost:8080/api/users/recommendations?project=apigen-datashare
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: e9309f96d7a4d1c136646d15a8112c34
Content-Length: 107
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:13 GMT; max-age=2147483647

[{"id":"apigen","name":null,"email":null,"provider":"local","details":{},"projects":[],"jsonDetails":"{}"}]
```
## <a name="get__api_users_recommendationsby?project=_project"></a> Get /api/users/recommendationsby?project=:project
Get all users who marked read a document
* **Parameter** projectId
* **Parameter** comaSeparatedDocIds
* **Return** 200 and the list of tags

Example :
```
curl  http://localhost:8080/api/users/recommendations?project=apigen-datashare&docIds=bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f
[{"id":"apigen","name":null,"email":null,"provider":"local","details":{},"projects":[],"jsonDetails":"{}"}]
```
## <a name="get__api__project_documents_recommendations?userids=_coma"></a> Get /api/:project/documents/recommendations?userids=:coma
Retrieves the set of marked read documents for the given project id and a list of users
provided in the url.

This service doesn't need to have the document stored in the database (no join is made)

* **Parameter** projectId
* **Parameter** comaSeparatedUsers
* **Return** 200

Example :
```
curl -i localhost:8080/api/apigen-datashare/documents/recommendations?userids=apigen
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: 522f24330c4e01bd4bfa8f275726b982
Content-Length: 100
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:14 GMT; max-age=2147483647

["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f"]
```
## <a name="post__api__project_documents_batchupdate_recommend"></a> Post /api/:project/documents/batchUpdate/recommend
Group mark the documents "read". The id list is passed in the request body as a json list.

It answers 200 if the change has been done and the number of documents updated in the response body.
* **Parameter** projectId
* **Parameter** docIds as json
* **Return** 200 and the number of documents marked

Example :
```
curl -i -XPOST -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/batchUpdate/recommend -d '["7473df320bee9919abe3dc179d7d2861e1ba83ee7fe42c9acee588d886fe9aef0627df6ae26b72f075120c2c9d1c9b61"]'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: cb9cba297da561bff19badc2a44c6b93
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:14 GMT; max-age=2147483647

{"result":1}
```
## <a name="post__api__project_documents_batchupdate_unrecommend"></a> Post /api/:project/documents/batchUpdate/unrecommend
Group unmark the documents. The id list is passed in the request body as a json list.

It answers 200 if the change has been done and the number of documents updated in the response body.

* **Parameter** projectId
* **Parameter** docIds as json
* **Return** 200 and the number of documents unmarked

Example :
```
curl -i -XPOST -H "Content-Type: application/json" localhost:8080/api/apigen-datashare/documents/batchUpdate/unrecommend -d '["bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f"]'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: cb9cba297da561bff19badc2a44c6b93
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:14 GMT; max-age=2147483647

{"result":1}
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:14 GMT; max-age=2147483647

```
## <a name="options__api_index__index"></a> Options /api/index/:index
Preflight for index creation.

* **Parameter** index
* **Return** 200 with PUT
## <a name="head__api_index_search__path_"></a> Head /api/index/search/:path:
Head request useful for JS api (for example to test if an index exists)

* **Parameter** path
* **Return** 200
## <a name="post__api_index_search__path_"></a> Post /api/index/search/:path:
The search endpoint is just a proxy in front of Elasticsearch, everything sent is forwarded to Elasticsearch. DELETE method is not allowed.

Path can be of the form :
* _search/scroll
* index_name/_search
* index_name/_count
* index_name/doc/_search

* **Parameter** path
* **Return** 200 or http error from Elasticsearch

Example :
```
curl -XPOST -H 'Content-Type: application/json' http://dsenv:8080/api/index/search/apigen-datashare/_search -d '{}'
{"took":1,"timed_out":false,"_shards":{"total":1,"successful":1,"skipped":0,"failed":0},"hits":{"total":13,"max_score":1.0,"hits":[{"_index":"apigen-datashare","_type":"doc","_id":"7473df320bee9919abe3dc179d7d2861e1ba83ee7fe42c9acee588d886fe9aef0627df6ae26b72f075120c2c9d1c9b61","_score":1.0,"_source":{"nerTags":["CORENLP"],"metadata":{"tika_metadata_content_encoding":"ISO-8859-1","tika_metadata_resourcename":"doc2.csv","tika_metadata_x_parsed_by":"org.apache.tika.parser.DefaultParser,org.apache.tika.parser.csv.TextAndCSVParser","tika_metadata_x_tika_digest_sha384":"7473df320bee9919abe3dc179d7d2861e1ba83ee7fe42c9acee588d886fe9aef0627df6ae26b72f075120c2c9d1c9b61","tika_metadata_content_type":"text/plain; charset=ISO-8859-1","tika_metadata_content_length":"63"},"extractionLevel":0,"language":"ENGLISH","type":"Document","dirname":"doc/apigen/docs","extractionDate":"2020-07-10T08:07:15.915Z","content":"this ,is , csv  ,file,\nfor, testing, documentation, generation,","tags":[],"path":"doc/apigen/docs/doc2.csv","contentEncoding":"ISO-8859-1","contentLength":63,"join":{"name":"Document"},"contentType":"text/plain","status":"DONE"}},{"_index":"apigen-datashare","_type":"doc","_id":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_score":1.0,"_source":{"nerTags":["CORENLP"],"metadata":{"tika_metadata_content_encoding":"UTF-8","tika_metadata_resourcename":"doc1.txt","tika_metadata_x_parsed_by":"org.apache.tika.parser.DefaultParser,org.apache.tika.parser.csv.TextAndCSVParser","tika_metadata_x_tika_digest_sha384":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","tika_metadata_content_type":"text/plain; charset=UTF-8","tika_metadata_content_length":"854"},"extractionLevel":0,"language":"ENGLISH","type":"Document","dirname":"doc/apigen/docs","extractionDate":"2020-07-10T08:07:15.936Z","content":"This is an embedded doc test on behalf of our client 'Skype Ltd.'.\r\n\r\nWhat is Skype Ltd. ?\r\n\r\nSkype Ltd. is for doing things together, whenever you’re apart. \r\n\r\nWith Skype Ltd., you can share a story, celebrate a birthday, learn a language, hold a meeting, work with colleagues – just about anything you need to do together every day. You can use Skype Ltd. on whatever works best for you - on your phone or computer or a TV with Skype Ltd. on it. It is free to start using Skype Ltd. - to speak, see and instant message other people on Skype Ltd. for example. You can even try out group video, with the latest version of Skype Ltd.\r\n\r\nSkype is heavily used by a lot of people around the world. For example Trump is using frequently skype app to discuss all political issues with his advisors.\r\n\r\nDon't hesitate to contact us on contact@skype.com.","tags":[],"path":"doc/apigen/docs/doc1.txt","contentEncoding":"UTF-8","contentLength":854,"join":{"name":"Document"},"contentType":"text/plain","status":"DONE"}},{"_index":"apigen-datashare","_type":"doc","_id":"4c262715b69f33e9ba69c794cc37ce6a90081fa124ca2ef67ab4f0654c72cb250e08f1f8455fbf8e4331f8955300c83a","_score":1.0,"_routing":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_source":{"offset":54,"extractor":"CORENLP","partsOfSpeech":null,"rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","type":"NamedEntity","mention":"Skype Ltd.","isHidden":false,"extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","id":"4c262715b69f33e9ba69c794cc37ce6a90081fa124ca2ef67ab4f0654c72cb250e08f1f8455fbf8e4331f8955300c83a","join":{"parent":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","name":"NamedEntity"},"category":"ORGANIZATION"}},{"_index":"apigen-datashare","_type":"doc","_id":"137d724fa9830ceb198a961320dab66ea680e4507e9962150ff0f1e13379f52c73ab2b7b8fc028586b66d26369546d7f","_score":1.0,"_routing":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_source":{"offset":78,"extractor":"CORENLP","partsOfSpeech":null,"rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","type":"NamedEntity","mention":"Skype Ltd.","isHidden":false,"extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","id":"137d724fa9830ceb198a961320dab66ea680e4507e9962150ff0f1e13379f52c73ab2b7b8fc028586b66d26369546d7f","join":{"parent":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","name":"NamedEntity"},"category":"ORGANIZATION"}},{"_index":"apigen-datashare","_type":"doc","_id":"4a1378c640a5df97f0107c3e6f15de74a1b788ee15103786b585cdeb876b039cc39d3d93dc529b66756c992a161621f1","_score":1.0,"_routing":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_source":{"offset":94,"extractor":"CORENLP","partsOfSpeech":null,"rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","type":"NamedEntity","mention":"Skype Ltd.","isHidden":false,"extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","id":"4a1378c640a5df97f0107c3e6f15de74a1b788ee15103786b585cdeb876b039cc39d3d93dc529b66756c992a161621f1","join":{"parent":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","name":"NamedEntity"},"category":"ORGANIZATION"}},{"_index":"apigen-datashare","_type":"doc","_id":"78125d1d967ec49e8d0c5be9ea0d799de33c59381e788e00ac58638f4fdeae724ccebb56e19d71305d76c4a6d9667d32","_score":1.0,"_routing":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_source":{"offset":167,"extractor":"CORENLP","partsOfSpeech":null,"rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","type":"NamedEntity","mention":"Skype Ltd.","isHidden":false,"extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","id":"78125d1d967ec49e8d0c5be9ea0d799de33c59381e788e00ac58638f4fdeae724ccebb56e19d71305d76c4a6d9667d32","join":{"parent":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","name":"NamedEntity"},"category":"ORGANIZATION"}},{"_index":"apigen-datashare","_type":"doc","_id":"54578106f0084c8d65d778ef3b11b4d49235126c1766c881698ba7c5fd8875bb8a009a1ecc984d9df1683e38d30ea0a0","_score":1.0,"_routing":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_source":{"offset":348,"extractor":"CORENLP","partsOfSpeech":null,"rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","type":"NamedEntity","mention":"Skype Ltd.","isHidden":false,"extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","id":"54578106f0084c8d65d778ef3b11b4d49235126c1766c881698ba7c5fd8875bb8a009a1ecc984d9df1683e38d30ea0a0","join":{"parent":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","name":"NamedEntity"},"category":"ORGANIZATION"}},{"_index":"apigen-datashare","_type":"doc","_id":"f03f59b3dfadf22f93d0ba46337558870ffd09a61388896de7e4fde7fd9088a0235ee2bd7be89570c57a633a16ab050b","_score":1.0,"_routing":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_source":{"offset":431,"extractor":"CORENLP","partsOfSpeech":null,"rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","type":"NamedEntity","mention":"Skype Ltd.","isHidden":false,"extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","id":"f03f59b3dfadf22f93d0ba46337558870ffd09a61388896de7e4fde7fd9088a0235ee2bd7be89570c57a633a16ab050b","join":{"parent":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","name":"NamedEntity"},"category":"ORGANIZATION"}},{"_index":"apigen-datashare","_type":"doc","_id":"1236b581e3b4b99ba8c626e4635eedcae566fa1ceb544c24e0312145edeccc20f9bb66934c75d44bc2832c2b7ade5b13","_score":1.0,"_routing":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_source":{"offset":475,"extractor":"CORENLP","partsOfSpeech":null,"rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","type":"NamedEntity","mention":"Skype Ltd.","isHidden":false,"extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","id":"1236b581e3b4b99ba8c626e4635eedcae566fa1ceb544c24e0312145edeccc20f9bb66934c75d44bc2832c2b7ade5b13","join":{"parent":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","name":"NamedEntity"},"category":"ORGANIZATION"}},{"_index":"apigen-datashare","_type":"doc","_id":"0dfbe517dd84c852f814b11ad44da166f813bc0dddc7d1d655463c4e19a81b95e98e36981c0339efc31792d598729b76","_score":1.0,"_routing":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_source":{"offset":538,"extractor":"CORENLP","partsOfSpeech":null,"rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","type":"NamedEntity","mention":"Skype Ltd.","isHidden":false,"extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","id":"0dfbe517dd84c852f814b11ad44da166f813bc0dddc7d1d655463c4e19a81b95e98e36981c0339efc31792d598729b76","join":{"parent":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","name":"NamedEntity"},"category":"ORGANIZATION"}}]}}
```
## <a name="get__api_index_search__path_"></a> Get /api/index/search/:path:
Search GET request to Elasticsearch

As it is a GET method, all paths are accepted.

if a body is provided, the body will be sent to ES as source=urlencoded(body)&source_content_type=application%2Fjson
in that case, request parameters are not taken into account.

* **Parameter** path
* **Return** 200 or http error from Elasticsearch

Example :
```
curl -H 'Content-Type: application/json' 'http://dsenv:8080/api/index/search/apigen-datashare/_search?q=type:NamedEntity&size=1'
{"took":1,"timed_out":false,"_shards":{"total":1,"successful":1,"skipped":0,"failed":0},"hits":{"total":11,"max_score":0.26570317,"hits":[{"_index":"apigen-datashare","_type":"doc","_id":"4c262715b69f33e9ba69c794cc37ce6a90081fa124ca2ef67ab4f0654c72cb250e08f1f8455fbf8e4331f8955300c83a","_score":0.26570317,"_routing":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","_source":{"offset":54,"extractor":"CORENLP","partsOfSpeech":null,"rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","type":"NamedEntity","mention":"Skype Ltd.","isHidden":false,"extractorLanguage":"ENGLISH","mentionNorm":"skype ltd.","documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","id":"4c262715b69f33e9ba69c794cc37ce6a90081fa124ca2ef67ab4f0654c72cb250e08f1f8455fbf8e4331f8955300c83a","join":{"parent":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","name":"NamedEntity"},"category":"ORGANIZATION"}}]}}
```
## <a name="options__api_index_search__path_"></a> Options /api/index/search/:path:
Prefligth option request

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
{"category":"ORGANIZATION","mention":"Skype Ltd.","offset":54,"documentId":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","rootDocument":"bd2ef02d39043cc5cd8c5050e81f6e73c608cafde339c9b7ed68b2919482e8dc7da92e33aea9cafec2419c97375f684f","extractor":"CORENLP","extractorLanguage":"ENGLISH","isHidden":false,"mentionNorm":"skype ltd.","id":"4c262715b69f33e9ba69c794cc37ce6a90081fa124ca2ef67ab4f0654c72cb250e08f1f8455fbf8e4331f8955300c83a","partsOfSpeech":null}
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:14 GMT; max-age=2147483647

{"error":""}
```
# <a name="/api/ner"></a>/api/ner
## <a name="get__api_ner_pipelines"></a> Get /api/ner/pipelines
Get the list of registered pipelines.

* **Return** pipeline set
Example:
```
curl http://dsenv:8080/api/ner/pipelines
["CORENLP","EMAIL"]
```
## <a name="post__api_ner_findnames__pipeline"></a> Post /api/ner/findNames/:pipeline
When datashare is launched in NER mode (without index) it exposes a name finding HTTP API. The text is sent with the HTTP body.

* **Parameter** pipeline to use
* **Parameter** text to analyse in the request body
* **Return** list of NamedEntities annotations

Example :
```
curl -XPOST http://dsenv:8080/api/ner/findNames/CORENLP -d "Please find attached a PDF copy of the advance tax clearance obtained for our client John Doe."
[{"category":"PERSON","mention":"John Doe","offset":85,"documentId":"inline","rootDocument":"inline","extractor":"CORENLP","extractorLanguage":"ENGLISH","isHidden":false,"mentionNorm":"john doe","id":"0f3d791ebfdb2e5ff8f496f7ea7a209831d468732e7237795df9036cf4f7e30565dac54a515f03e75a93e5beb390ec3c","partsOfSpeech":null}]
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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:21 GMT; max-age=2147483647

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
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:21 GMT; max-age=2147483647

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
HTTP/1.1 401 Unauthorized
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:21 GMT; max-age=2147483647

```
# <a name="/"></a>/
## <a name="get__"></a> Get /
gets the root of the front-end app ie: ./app/index.html

if pluginsDir is set, it will add in the index the tag <script src="plugins/my_plugin/index.js"></script>
else it will return the index.html content as is

* **Return** the content of index.html file
## <a name="get__settings"></a> Get /settings
gets the public (i.e. without user's information) datashare settings parameters.

* **Return** 200

Example :
```
curl -i localhost:8080/settings
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: 7ac1d9cbee1adf8a1054b1eef77001bf
Content-Length: 656
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:21 GMT; max-age=2147483647

{"parserParallelism":"1","cors":"*","defaultUserName":"apigen","dataDir":"/home/dev/src/datashare/doc/apigen/docs","parallelism":"8","frontHost":"http://localhost:","scrollSlices":"1","backHost":"http://localhost:8888","elasticsearchDataPath":"/home/datashare/es","redisPoolSize":"1","protectedUriPrefix":"/api/","tcpListenPort":"8080","mode":"LOCAL","queueName":"extract:queue","previewHost":"http://localhost:5000","clusterName":"datashare","queueType":"memory","nlpParallelism":"1","browserOpenLink":"false","busType":"memory","defaultProject":"apigen-datashare","filterSet":"extract:filter","scrollSize":"1000","ocr":"true","sessionTtlSeconds":"43200"}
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
ETag: 7fb40fe866e04aad84349b51646fe1f6
Content-Length: 785
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:21 GMT; max-age=2147483647

{"git.build.user.email":"bthomas@icij.org","git.build.host":"dev","git.dirty":"true","git.remote.origin.url":"git@github.com:ICIJ/datashare.git","git.closest.tag.name":"","git.commit.id.describe-short":"559684f-dirty","git.commit.user.email":"bthomas@icij.org","git.commit.time":"2020-07-09T13:40:41+0000","git.commit.message.full":"[fix] nullPointer when task unknown","git.build.version":"7.1.4","git.commit.message.short":"[fix] nullPointer when task unknown","git.commit.id.abbrev":"559684f","git.branch":"master","git.build.user.name":"Bruno Thomas","git.closest.tag.commit.count":"","git.commit.id.describe":"559684f-dirty","git.commit.id":"559684f95e801c9e4efc921e79bcaedf6809953a","git.tags":"","git.build.time":"2020-07-09T14:00:28+0000","git.commit.user.name":"Bruno Thomas"}
```
# <a name="/api/settings"></a>/api/settings
## <a name="get__api_settings"></a> Get /api/settings
gets the private datashare settings with user's information

* **Return** 200 and the json settings

Example :
```
curl -i localhost:8080/api/settings
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: 7ac1d9cbee1adf8a1054b1eef77001bf
Content-Length: 656
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:21 GMT; max-age=2147483647

{"parserParallelism":"1","cors":"*","defaultUserName":"apigen","dataDir":"/home/dev/src/datashare/doc/apigen/docs","parallelism":"8","frontHost":"http://localhost:","scrollSlices":"1","backHost":"http://localhost:8888","elasticsearchDataPath":"/home/datashare/es","redisPoolSize":"1","protectedUriPrefix":"/api/","tcpListenPort":"8080","mode":"LOCAL","queueName":"extract:queue","previewHost":"http://localhost:5000","clusterName":"datashare","queueType":"memory","nlpParallelism":"1","browserOpenLink":"false","busType":"memory","defaultProject":"apigen-datashare","filterSet":"extract:filter","scrollSize":"1000","ocr":"true","sessionTtlSeconds":"43200"}
```
## <a name="options__api_settings"></a> Options /api/settings
Preflight for settings.

* **Parameter** context
* **Return** 200 with PATCH
## <a name="patch__api_settings"></a> Patch /api/settings
update the datashare settings with provided body. It will save the settings on disk.

Returns 404 if settings is not found. It means that the settings file has not been set (or is not readable)
Returns 403 if we are in SERVER mode

The settings priority is basically
DS_DOCKER_* variables > -c file > classpath:datashare.properties > command line. I.e. :

- DS_DOCKER_* variables will be taken and override all keys (if any similar keys exist)
- if a file is given (w/ -c path/to/file) to the command line it will be read and used (it can be empty or not present)
- if no file is given, we are looking for datashare.properties in the classpath (for example in /dist)
- if none of the two above cases is fulfilled we are taking the default CLI parameters (and those given by the user)
- parameters are common between CLI and settings file, the settings file "wins"
- if a settings file is not writable then 404 will be returned (and a WARN will be logged at start)

* **Return** 200 or 404 or 403

Example :
```
curl -i -XPATCH -H 'Content-Type: application/json' localhost:8080/api/settings -d '{"data":{"foo":"bar"}}'
HTTP/1.1 404 Not Found
Access-Control-Allow-Origin: *
Content-Type: application/json;charset=UTF-8
ETag: b71633c3c6c82e3d187d0ef9cde9ad65
Content-Length: 12
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:21 GMT; max-age=2147483647

{"error":""}
```
# <a name="/api"></a>/api
## <a name="get__api_status"></a> Get /api/status
Retrieve the status of databus connection, database connection, shared queues and index.
Adding "format=openmetrics" parameter to the url will return the status witn openmetrics format.

* **Return** the status of datashare elements

Example:
```
curl localhost:8080/api/status
{"database":true,"index":true,"databus":true,"document_queue_status":true,"document_queue_size":0}
```

```
curl localhost:8080/api/status?format=openmetrics
# HELP gauge The datashare resources
# TYPE gauge datashare_null
datashare_null{status="OK" resource="database"} 1 1594368854367
datashare_null{status="OK" resource="index"} 1 1594368854367
datashare_null{status="OK" resource="databus"} 1 1594368854367
datashare_null{status="OK" resource="document_queue_status"} 1 1594368854367
datashare_null{resource="document_queue_size"} 0 1594368854367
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
{"error":"net.codestory.http.errors.NotFoundException"}
```
## <a name="post__api_task_batchupdate_index"></a> Post /api/task/batchUpdate/index
index files from the queue

* **Parameter** optionsWrapper wrapper for options json
* **Return** 200 and json task

Example :
```
curl -XPOST localhost:8080/api/task/batchUpdate/index -d '{}'
{"name":"org.icij.datashare.tasks.IndexTask@1176953c","state":"RUNNING","progress":"NaN"}
```
## <a name="post__api_task_batchupdate_index_file"></a> Post /api/task/batchUpdate/index/file
Indexes files in a directory (with docker, it is the mounted directory that is scanned)

* **Parameter** optionsWrapper
* **Return** 200 and the list of tasks created

Example :
```
curl -XPOST localhost:8080/api/task/batchUpdate/index/file -d '{}'
[{"name":"org.icij.datashare.tasks.ScanTask@4b314d8","state":"RUNNING","progress":-2.0},{"name":"org.icij.datashare.tasks.IndexTask@670f5e1d","state":"RUNNING","progress":0.0}]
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
mkdir -p /tmp/apigen

```
```
curl -XPOST localhost:8080/api/task/batchUpdate/index/tmp/apigen -d '{}'
[{"name":"org.icij.datashare.tasks.ScanTask@1129de9d","state":"RUNNING","progress":-2.0},{"name":"org.icij.datashare.tasks.IndexTask@2f051de4","state":"RUNNING","progress":0.0}]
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
{"name":"org.icij.datashare.tasks.BatchSearchRunner@610eef65","state":"RUNNING","progress":0.0}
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

* **Parameter** pipelineName
* **Parameter** optionsWrapper
* **Return** 200 and the list of created tasks

Example :
```
curl -XPOST http://dsenv:8080/api/task/findNames/CORENLP -d {}
[{"name":"org.icij.datashare.tasks.ResumeNlpTask@337a2e0c","state":"RUNNING","progress":-2.0},{"name":"org.icij.datashare.nlp.NlpApp[CORENLP]@2707511b","state":"RUNNING","progress":-1.0}]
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
ETag: 76f6c907ad650e8ee2cf3712d5b98a21
Content-Length: 58
Connection: keep-alive
Set-Cookie: _ds_session_id={"login":null,"roles":null,"sessionId":null,"redirectAfterLogin":"/"}; version=1; path=/; expires=Wed, 28-Jul-2088 11:28:23 GMT; max-age=2147483647

{"uid":"apigen","datashare_projects":["apigen-datashare"]}
```
