Before you start to update product and category mapping, you should have the **`resourceId`** (the siteid provided to you from Appier Technical Support team when you start to implement tracking tag in your website). If you don’t know the **`resourceId`**, please contact your account manager. 

## Update Product Category Mapping
Update resourceId's product and category relationship.

### API Information

Name | Value
--- | ---
**HTTP Method** | PUT 
**URL** | https://${AIXON-API-HOST}/api_upload/v1//product-category/{resourceId}

### Description

You can use PUT **`/product-category/{resouceId}`** to update the product and category mapping. AIXON API supports CSV file upload or using JSON data to update product and category mapping. The following columns and orders are mandatory: `category_id`, `product_id`

Here below is a product category mapping CSV file example:

```csv
category_id,product_id
c001,p001
c031,p001
"c002,c004",p003
```

* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `category_id` must be the lowest level of category_id in the resourceId’s category hierarchy. 
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `product_id` must be unique.
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `product_id` can map to multiple category id, use `,` to separate those ids and use `"` to quote them.
