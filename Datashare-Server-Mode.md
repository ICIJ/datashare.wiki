# What

Datashare server mode is used by ICIJ to share document corpuses (or projects) between several users (journalists).

Users are authenticated with [OAuth2](https://oauth.net/2/) or [HTTP Basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication), and should have in their backend session a list of granted projects.

# How

Datashare is launched with `--mode SERVER` and you have to provide :

- the external elasticsearch index address
- a Redis store address
- a Redis data bus address
- a database [JDBC URL](https://docs.oracle.com/cd/E57185_01/ESTUG/apbs02s04s01.html)
- an authentication mechanism and its parameters
- the host of datashare (for batch search results URL generation)

### Example

```
docker run -ti ICIJ/datashare:version --mode SERVER \
    --redisAddress=redis://my.redis-server.org:6379 \
    --elasticsearchAddress=https://my.elastic-server.org:9200 \
    --messageBusAddress=my.redis-server.org \
    --dataSourceUrl=jdbc:postgresql://db-server/ds-database?user=ds-user&password=ds-password \
    --rootHost=https://my.datashare-server.org
    # ... +auth parameters (see below)
```
   
## HTTP Basic Authentication

Basic authentication is a simple protocol that uses the HTTP headers and the browser to authenticate users. User credentials are sent to the server in the header `Authorization` with a base64 encoding of `user:password` :

```
Authorization: Basic dXNlcjpwYXNzd29yZA==
```
It is secure as long as the communication to the server is encrypted with SSL.

On the server side, for Datashare you have to provide a user store. For now we are using a Redis data store.

### Example

```

```
## OAuth2 

### Example

```
--oauthClientId=30045255030c6740ce4c95c \
--oauthClientSecret=10af3d46399a8143179271e6b726aaf63f20604092106 \
--oauthAuthorizeUrl=https://my.oauth-server.org/oauth/authorize \
--oauthTokenUrl=https://my.oauth-server.org/oauth/token \
--oauthApiUrl=https://my.oauth-server.org/api/v1/me.json \
--oauthCallbackPath=/auth/callback
```

# Extensions for other Data Base / Session Store / Data Bus

