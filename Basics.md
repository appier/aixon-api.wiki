The AIXON Open API is a HTTP-based API that you can use to query available endpoints, create and update your data.

### API Authentication
Before you start to use all API requests listed in this document, you must have an `x-api-key` on hand. You must include the `x-api-key` in HTTP header in any API request. 

The `x-api-key` is in your user account profile page. 
You can also generate new key in your user account profile page. Once you choose to generate new key, the old key will expire automatically and you need to start using the new key in all your API calls to Aixon. 
[[https://github.com/appier/aixon-api/blob/master/doc_images/get_api_key.png|alt=octocat]]

For example, the HTTP request headers are as below:
```
GET /api_upload/v1/csv-upload
Host: ${AIXON-API-HOST}
x-api-key: ThisIsAnExampleApiKeyPleaseReplace
Content-Type: application/json
```

### API Endpoint
In the following document, please replace the `${AIXON-API-HOST}` as your AIXON endpoint domain.