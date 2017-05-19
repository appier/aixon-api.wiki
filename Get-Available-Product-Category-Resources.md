## Get Available Product Category Resources
You can use the API to get all related **`product-category`** APIs you are allowed to use.

### API Information

Name | Value
--- | ---
**HTTP Method** | PUT 
**URL** | http://${AIXON-API-HOST}/api_upload/v1/product-category

Example:
> Request
> ```bash
> curl -v "http://${AIXON-API-HOST}/api_upload/v1/product-category" \
>      -H "x-api-key: ${api-key}" \
>      -H "Content-Type: application/json; charset=utf-8"
> ```
> Response
> ```javascript
> {
>   "message": [
>     {
>       "DESCRIPTION": "GET all product-category resources", 
>       "SUPPORT_METHODS": [
>         "GET"
>       ], 
>       "URL": "/api_upload/v1/product-category"
>     }, 
>     {
>       "DESCRIPTION": "Upload product category mapping for demo.com.tw", 
>       "SUPPORT_METHODS": [
>         "PUT"
>       ], 
>       "URL": "/api_upload/v1/product-category/demo.com.tw"
>     }
>   ], 
>   "status": "success"
> }
> ```
