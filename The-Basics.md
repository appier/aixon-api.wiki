The AIXON Open API is a HTTP-based API that you can use to query available endpoints, create and update your data.

Before you start to use all API requests listed in this document, you must have an `x-api-key` on hand. You must include the `x-api-key` in HTTP header in any API request. 

The `x-api-key` is in your user account profile page. 
You can also generate new key in your user account profile page. Once you choose to generate new key, the old key will expire automatically and you need to start using the new key in all your API calls to Aixon. 
[[https://github.com/appier/aixon-api/blob/master/doc_images/get_api_key.png|alt=octocat]]

The sample HTTP request header is as below:
```
curl -X GET \
  https://aixon.appier.com/api_upload/v1/csv-upload \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  -H 'x-api-key: THIS1IS2AN3EXAMPLE4API5KEY6'
```