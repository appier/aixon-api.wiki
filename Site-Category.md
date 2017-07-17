## Prepare Site Category data

Site Category API is to map category tree structure and category name. You need to prepare `Category ID`, `Category Structure` and `Category Name` data.

#### Category ID is from `appierRtCategoryIDs` the type_listpage event:
```
var appierRtCategoryIDs = ["ID3C","IDNotebook"]; 
In this example, "ID3C" and "IDNotebook" are category IDs. 
![](* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `category_id` must be unique. ) must be unique. 
```

#### Category Structure needs to be summarized:
```
For example, "ID3C" category is the parent of "IDNotebook" category. 
So "ID3C" as parent and "IDNotebook" as child.
```

#### Category Name needs to be summarized:
```
For example, "ID3C" category name is "3C Electronics" and "IDNotebook" category name is "Notebook category"
You could give each category a user-friendly name.
```

***
## API Methods
For Site Category data, you could:
* [Query All Site Category Resources](#query-all-site-category-resources)
* [Update Site Category Resource](#update-site-category-resource)

***

# Query All Site Category Resources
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


# Update Site Category Resource
This API will update site category hierarchy of a **`resourceId`**. The **`resourceId`** refers to a tracking website.

Before you start to update category mapping data, you should have the **`resourceId`** (the siteid provided to you from Appier Technical Support team when you start to implement tracking tag in your website). If you don’t know the **`resourceId`**, please contact your account manager. 

Aixon platform supports up to 3 levels of category hierarchy. The category mapping information contains unique category ID, category name and its parent category. Once the information imported to Aixon, You can start to use the categories to segment your website data. 

### API Information

Name | Value
--- | ---
**HTTP Method** | PUT 
**URL** | https://${AIXON-API-HOST}/api_upload/v1/category/${resourceId}

Example:
> Request
> ```bash
> curl -k -v "https://${AIXON-API-HOST}/api_upload/v1/category/demo.com.tw" \
>      -H "x-api-key: ${api-key}" \
>      -H "Content-Type: application/json; charset=utf-8" \
>      -d '{
>	"header": ["category_id", "category_name", "parent_id"],
>	"data": [
>		["c0010", "category_name_root_category_10", ""],
>		["c0020", "category_name_root_category_20", ""],
>		["c0030", "category_name_root_category_30", ""],
>		["c0040", "category_name_root_category_40", ""],
>		["c0110", "category_name_level_20_category_one", "c0010"],
>		["c0120", "category_name_level_20_category_one", "c0010"],
>		["c0310", "the_310_category_has_two_parents", "c0010, c0020"]
>	      ]
>       }'
> ```
> Response
> ```javascript
> {
>  "message": {
>    "RESOURCE_ID": "demo.com.tw",
>    "STATUS": "RECEIVED"
>  },
>  "status": "success"
> }
> ```

### Description

You can use **`PUT /category/{resourceId}`** to update the category mapping. AIXON API supports JSON format http request body to update site category mapping, The following columns and orders are mandatory: `category_id`, `category_name`, `parent_id`.

Here below is the example of a site category mapping for http request body in JSON format:

```
{
	"header": ["category_id", "category_name", "parent_id"],
	"data": [
		["c0010", "category_name_root_category_10", ""],
		["c0020", "category_name_root_category_20", ""],
		["c0030", "category_name_root_category_30", ""],
		["c0040", "category_name_root_category_40", ""],
		["c0110", "category_name_level_20_category_one", "c0010"],
		["c0120", "category_name_level_20_category_one", "c0010"],
		["c0310", "the_310_category_has_two_parents", "c0010, c0020"]
	]
}
```

* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `category_id` must be unique. 
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `parent_id` is the `category_id` of the prior hierarchy level. You can leave it blank for top level of the category hierarchy.  
