You can use a **`HTTP GET`** to query all available resources.

### Get All Category Resources 
Category resource is the category mapping for your website data. For example, if your website is an EC site with three product levels of hierarchy.

Example:
> Request
> ```bash
> curl -v "http://${api-url}/api_upload/v1/category" \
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

### Get All Product Category Resources 
Product category resource is mapping table to associate product and category.

Example:
> Request
> ```bash
> curl -v "http://${api-url}/api_upload/v1/product-category" \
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

### Uploaded Custom Files