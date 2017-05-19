You can use a **`HTTP GET`** to query all available resources.
Available resources include:

* site ID that you can upload category mapping, category product mapping to support data segmentation and product category analysis in your Aixon account, and 
* customer data you uploaded through Aixon Open API. Each upload data is a resource. 

In the next section, you can use 

[Get available category resources (site IDs) to upload category mapping info ](https://github.com/appier/aixon-api/wiki/Query-Available-Resources#get-available-category-resources)

## Get Available Category Resources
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


## Gt Available Product Category Resources
You can use the API to get all related **`product-category`** APIs you are allowed to use.

You can use the API to get all available **`product-category`** resources you can upload product and category mapping info to. The result is the list of URLs with site IDs, for example **`"URL": "/api_upload/v1/product-category/demo.com.tw"`**, that you can upload the product and category mapping info to that site ID, **`demo.com.tw`**.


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

## Uploaded Customized Files
You can use the API to get all related **`csv-upload`** APIs you are allowed to use.

### API Information

Name | Value
--- | ---
**HTTP Method** | PUT 
**URL** | http://${AIXON-API-HOST}/api_upload/v1/cvs-upload

Example:
> Request
> ```bash
> curl -v "http://${AIXON-API-HOST}/api_upload/v1/csv-upload" \
>      -H "x-api-key: ${api-key}" \
>      -H "Content-Type: application/json; charset=utf-8"
> ```
> Response
> ```javascript
> {
>   "message": [
>     {
>       "DESCRIPTION": "GET all csv-upload resources", 
>       "SUPPORT_METHODS": [
>         "GET"
>       ], 
>       "URL": "/api_upload/v1/csv-upload"
>     }, 
>     {
>       "DESCRIPTION": "Create a new CSV Upload node", 
>       "SUPPORT_METHODS": [
>         "PUT"
>       ], 
>       "URL": "/api_upload/v1/csv-upload"
>     }, 
>     {
>       "DESCRIPTION": "Upload csv data data_id_1: test_data_one", 
>       "SUPPORT_METHODS": [
>         "PUT", 
>         "PATCH"
>       ], 
>       "URL": "/api_upload/v1/csv-upload/data_id_1"
>     }, 
>     {
>       "DESCRIPTION": "Upload csv data data_id_2: test_data_two", 
>       "SUPPORT_METHODS": [
>         "PUT", 
>         "PATCH"
>       ], 
>       "URL": "/api_upload/v1/csv-upload/data_id_2"
>     }
>   ], 
>   "status": "success"
> }
```