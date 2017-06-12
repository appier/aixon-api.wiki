## Get Available Category Resources
You can use the API to get all available **`category`** resources you can upload category mapping info to. The result is the list of URLs with site IDs, for example **`"URL": "/api_upload/v1/category/demo.com.tw"`**, that you can upload the category mapping table to manage site ID, **`demo.com.tw`**.

### API Information

Name | Value
--- | ---
**HTTP Method** | GET 
**URL** | https://${AIXON-API-HOST}/api_upload/v1/category

Example:
> Request
> ```bash
> curl -k -v "https://${AIXON-API-HOST}/api_upload/v1/category" \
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

***

Before you start to update category mapping data, you should have the **`resourceId`** (the siteid provided to you from Appier Technical Support team when you start to implement tracking tag in your website). If you don’t know the **`resourceId`**, please contact your account manager. 

Aixon platform supports up to 3 levels of category hierarchy. The category mapping information contains unique category ID, category name and its parent category. Once the information imported to Aixon, You can start to use the categories to segment your website data. 

## Update Category Hierarchy
Update resourceId's category hierarchy.

### API Information

Name | Value
--- | ---
**HTTP Method** | PUT 
**URL** | https://${AIXON-API-HOST}/api_upload/v1/category/{resourceId}

### Description

You can use **`PUT /category/{resourceId}`** to update the category mapping. AIXON API supports CSV file upload or using JSON data to update category mapping, The following columns and orders are mandatory: `category_id`, `category_name`, `parent_id`.
Here below is a category mapping CSV file example:

```csv
category_id,category_name,parent_id
c001,category_name_root_category_1,
c002,category_name_root_category_2,
c003,category_name_root_category_3,
c004,category_name_root_category_4,
c011,category_name_level_2_category_one,c001
c012,category_name_level_2_category_one,c001
c031,the_category_has_two_parents,"c001,c002"
```

* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `category_id` must be unique. 
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `parent_id` is the `category_id` of the prior hierarchy level. You can leave it blank for top level of the category hierarchy.  
