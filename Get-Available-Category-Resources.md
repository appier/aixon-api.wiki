You can use the API to get all available **`category`** resources you can upload category mapping info to. The result is the list of URLs with site IDs, for example **`"URL": "/api_upload/v1/category/demo.com.tw"`**, that you can upload the category mapping table to manage site ID, **`demo.com.tw`**.

### API Information

Name | Value
--- | ---
**HTTP Method** | PUT 
**URL** | http://${AIXON-API-HOST}/api_upload/v1/category

Example:
> Request
> ```bash
> curl -v "http://${AIXON-API-HOST}/api_upload/v1/category" \
>      -H "x-api-key: ${api-key}" \
>      -H "Content-Type: application/json; charset=utf-8"
> ```
> Response
> ```javascript
> {
>   "message": [
>     {
>       "DESCRIPTION": "GET all category resources", 
>       "SUPPORT_METHODS": [
>         "GET"
>       ], 
>       "URL": "/api_upload/v1/category"
>     }, 
>     {
>       "DESCRIPTION": "Upload category mapping for demo.com.tw", 
>       "SUPPORT_METHODS": [
>         "PUT"
>       ], 
>       "URL": "/api_upload/v1/category/demo.com.tw"
>     }
>   ], 
>   "status": "success"
> }
> ```
