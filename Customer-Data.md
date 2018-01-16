Customer data is your customer records which may come from your CRM system. Before making API request to create or update customer data, you need to understand customer data format:
* [Customer Data Format](#customer-data-format)
* [Customer Data Example](#customer-data-example)

For Customer Data, you could:
* [Query All Customer Data Resources](#query-all-customer-data-resources)
* [Create Customer Data Resource](#create-customer-data-resource)
* [Update Customer Data Resource](#update-customer-data-resource)
* [Overwrite Customer Data Resource](#overwrite-customer-data-resource)

> [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]]  Both Create and Update API will allow 32mb request body, so please make separate requests if all customer data size is over 32mb.
***

# Customer Data Format

CRM data could include several types of data:

1 . **Customer identification data**:

* `customuid`

  * A mandatory column
  * Refers to the customer ID in your CRM system.

  * Can be sequential numbers or any random IDs, but it must be unique for each customer

  * One `customuid` must refer to only one customer

* `emailsha256`

  * A mandatory column
  * Please change the customers' email addresses into lower-case letters, and then transform them into SHA-256 hashed format

* `idfa`

  * An optional column
  * Represents the users' mobile device IDs

  ###### 

#### 

2 . **Customer feature data**: data to describe a customer, such as age, region, city, interest, income amount, etc.

* Supported data types:
  * string/text \(Please use prefix `txt_`for the feature names\)
  * numerical \(Please use prefix `num_`for the feature names\)
  * array/multi-values \(Please use prefix `attr_`for the feature names\)
* These are some examples of how to name a feature in the CRM data:

  * Attribute features:

    Describe personal data about customer, such as `txt_city = 'Taipei'`, `num_income = 100`, `num_customer_value = 200`, etc.

  * Categorical features:

    Describe which category each customer belongs to, such as `txt_customer_group = 'A'`, `num_customer_income_group = 1`, etc.

  * Preference features:

    Describe customers' preferences, such as `txt_preference_city = 'Taipei'`, `attr_preference_regions = 'north, south, east'`, etc.

  * Monetary features:

    Describe customers' monetary data. Could be in average, sum, or boolean format. E.g., `num_purchase_amount_monthly = 100`, `num_purchase_amount_last_year = 1000`, `num_purchase_over_1000_last_quarter = 1`, etc.

  * Boolean / flag features

    Describe the customers' status using `1`, `0`, or `null`, where `1` represents `true`, `0` represents `false`, and `null` represents unknown value. E.g., `num_flag_vip`, `num_flag_new_customer`, `num_flag_email_subscriber`, etc.

  * Frequency features

    Describe the customer features based on frequency of an event. Could be in boolean, count, or average format. E.g., `num_visit_last_week = 10`, `num_average_monthly_visit = 7`, etc.

  * Recency features

    Describe the customer features based on recency events. Could be in boolean or numerical data type, such as `num_flag_visit_last_week = 1`, `num_visit_last_time_in_days = 10`, etc.

  ###### 

#### 

3 . **Customer goal data**: data to describe customers' status or value for a specific goal

There are 2 types of customer goal data: `binary goal`, e.g., has or has not purchased, purchased more or less than 500 in last month, etc., and `timestamp goal`, e.g., when was the last purchase, when did the user become a VIP member, etc.

* Binary goal

  * Supported data types
    All goal values are either `1`, `0`, or `null`.
    * `goal_conversion_xxx` =&gt; whether the customer has conversion events \(any type of conversion events\)
    * `goal_purchase_xxx` =&gt; whether the customer has purchase events
  * These are some examples of how to name a feature in the CRM data:

    * Direct goals, e.g.:
      * goal\_purchase\_premium\_program = 1 to label that particular customer has purchased the premium program
    * Product specific goals \(mostly used in cross-selling recommendation scenarios\), e.g.:
      * goal\_purchase\_product\_abc = 0 to label that particular customer has NOT purchased product abc yet
    * Frequency goals, e.g.:
      * `goal_conversion_visit_10_times_last_year = 0` to label that particular customer visited the site less than 10 times last year
    * Monetary goals, e.g.:

      * goal\_purchase\_average\_amount\_1000\_last\_quarter = 1 to label that particular customer's purchases worth more than 1000 dollars on average last quarter

      ###### 

* Timestamp goal

  * Supported data types  
    All goal values are either [`Unix time`](https://en.wikipedia.org/wiki/Unix_time) or `null`.

    * `goal_conversion_xxx_timestamp` =&gt; when the customer converted \(any type of conversion events\)
    * `goal_purchase_xxx_timestamp` =&gt; the last time a particular customer made purchase of something

  * These are some examples of how to name a feature in the CRM data:

    * Direct goals, e.g.:
      * `goal_conversion_vip_timestamp = 1512011429` to label when the customer became a VIP member
    * Product specific goals \(mostly used in cross-selling recommendation scenarios\), e.g.:
      * `goal_conversion_health_column_timestamp = 1512011538` to label when \(last time\) a customer read the an article from health column
    * Recency goals, e.g.:
      * `goal_purchase_last_month_timestamp = 1512012954` to label when the customer made last purchase in last month
      
The Customer Data Upload API allows you to upload JSON data of your customer information to your Aixon account. For each customer record, there are three types of data: 
1. identification data
2. feature data 
3. goal data. 

Please read the following instructions to help you use this API.

### Identification data
#### About customuid
* `customuid` is mandatory and must be placed in the first column of the CSV file. This is your member or customer’s unique identifier. Please do not use personally identifiable information, such as social security number or phone number.
* `customuid` must be unique.

#### About other id types
* Please provide one or more of the following information: `idfa`, `email`, `emailsha256` and `googleuid`. The information will help Appier AIXON platform to link the CRM data with online data and unlock more features and insights from the prediction templates.

### Feature data
* You can also include more columns containing other CRM fields. Please include prefix to indicate the column type.
* Field name should only contain lower-cased English characters, numbers, and underline "_".

#### Text fields
Prefix **`txt_`** indicates this field is a text entry, for example, gender, city, or age group. When you add an API uploaded data into AIXON's brain prediction template, you can use those column type with prefix **`txt_`** to further segment the data. For example, you can use `txt_gender` and value = `Female` to select only female customers in this CRM data set to run prediction. 

#### Multi-value fields
Prefix **`attr_`** indicates this field is both a multi-value entry and a text entry. For example, a customer will have multiple preferences (`attr_fruit_preference`), then the value will be `"apple, orange, banana"`.


> Both text fields (**`txt_`**) and multi-value fields (**`attr_`**) can be used to segment data in prediction workflow.**

#### Numeric fields
Prefix **`num_`** indicates this field is a numeric entry. For example, order amounts (`num_order_amount`) or order items (`num_order_items`) are the column names, then the value could be 1 or 100.


### Goals data
To help prediction template work, please make sure the column name include prefix **`goal_`** in it. We allow those prefixes currently:
* goal_conversion
* goal_no_visit
* goal_churn
* goal_loyal
* goal_purchase
* goal_action
* goal_click
* goal_pageview

You can upload the customized data file with those prefixes, for example: `goal_conversion_vip`, `goal_purchase_over_1000_last_quarter`

#### Goal values
* 1 indicates that the `customuid` entry that meets the goal definition, as True.
* Blank entry (Null) indicates that no record of the `customuid` entry meets the goal definition or not. 
* 0 indicates that the customuid entry does not meet the goal definition, as False.
* Please leave the entry blank if no record of that `customuid` meets the goal definition or not. It will be regarded as null. 

#### Prediction with CRM data on Aixon
Aixon will take `customuid` with goal value 1 and 0 for different prediction model to learn how users might react to a goal, and use the learning to predict `customuid` with goal entry blank (null)'s possible reaction. 

#### The purposes of goals
Different prediction templates support different types of goals, for example "Predict Conversions" template supports `goal_action`, `goal_conversion`, `goal_loyal` and `goal_purchase`. If your data don't contain one of those goals, it cannot use the prediction template.


# Customer Data Example
JSON format
```
{
	"header": ["customuid", "emailsha256", "idfa", "num_a", "num_b", "num_c", "num_d", "num_e", "num_f", "txt_g", "attr_preference", "goal_conversion_abc", "goal_purchase_xyz"],
	"data": [
		["customuid1", "2b96e23f4121c0d939da02ac6c842ee508496d0de2bfbc37ad6c3fe1c161d618", "D24C3XX6-6FXF-413F-B7D6-70B458A7EIYY", 0, 1, 0, 0, 1, 0, "test1", "shoes, accessories", 1, null],
		["customuid2", "c4d745d3e1d5ac1f18fa3d53b995d855fdbab061ecf9572dd7304393ba91f69c", "72XX41DB-FEX1-3446-A019-FEB8F2AFE839", 0, 1, 0, 0, 1, 0, "test2", "handbags, accessories", null, 1],
		["customuid3", null, "49X953XE-6FE4-41A1-EA38-A186A06228E9", 0, 1, 0, 0, 1, 0, "test3", "handbags, shoes", 1, 1],
		["customuid4", null, "YYX4CXXX-DXXF-FX3F-AXD6-90BX58A7GEXA", 0, 1, 0, 0, 1, 0, "test4", "shoes, accessories, handbags", null, 1],
		["customuid5", null, "0X5XX1FA-EY2E-4XB6-8262-67Y6F8Y4DD74", 0, 1, 0, 0, 1, 0, "test5", "shoes, accessories", 1, 0]
	]
}
```


CSV format
```
customuid,emailsha256,idfa,num_a,num_b,num_c,num_d,num_e,num_f,txt_g,attr_preference,goal_conversion_abc,goal_purchase_xyz
customuid1,2b96e23f4121c0d939da02ac6c842ee508496d0de2bfbc37ad6c3fe1c161d618,D14C3XX6-6FXF-413F-B7D6-70B458A7EIYY,0,1,0,,,,,"shows, accessories",,
customuid2,c4d745d3e1d5ac1f18fa3d53b995d855fdbab061ecf9572dd7304393ba91f69c,72XX41DB-FEX1-3446-A019-FEB8F2AFE839,0,1,0,0,1,0,test2,"handbags, accessories",0,1
customuid3,,490953XE-6FE4-41A1-EA38-A186A06228E9,0,1,0,0,1,0,test3,"handbags, shoes",1,1
customuid4,,YYX4CXXX-DXXF-FX3F-AXD6-90BX58A7GEXA,0,1,0,0,1,0,test4,"shoes, accessories, handbags",,1
customuid5,,0X5AX1FA-EY2E-4XB6-8262-67Y6F8Y4DD74,0,1,0,0,1,0,test5,"shoes, accessories",1,0
```

* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `idfa`, `email`, `emailsha256` and `googleuid` are allowed multiple values, please use `,` to separate them and use `"` to quote them, ex: `"email1,email2"`
* If you have any missing values, please keep it empty in csv format or use `null` in json format. Please refer to the emailsha256 field in the example

***
# Query All Customer Data Resources
You can use the API to get all available data cells and api to update customer data files into Appier Aixon Platform. The data cells id the **`resourceId`** of the data cell.

### API Information

Name | Value
--- | ---
**HTTP Method** | GET 
**URL** | https://${AIXON-API-HOST}/api_upload/v1/csv-upload

Example:
> Request
> ```bash
> curl -k -v "https://${AIXON-API-HOST}/api_upload/v1/csv-upload" \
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
> ```

***
# Create Customer Data Resource
This API will create a customer data cell in AIXON. 
> [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] Each api request allows 32mb request body, so please make separate requests if all customer data size is over 32mb.

### API Information

Name | Value
--- | ---
**HTTP Method** | PUT
**HTTP Header** | x-node-description
**URL** | https://${api-url}/api_upload/v1/csv-upload

Example:
> Request
> ```bash
> curl -k -v "https://${AIXON-API-HOST}/api_upload/v1/csv-upload" \
>      -H "x-api-key: ${api-key}" \
>      -H "Content-Type: application/json; charset=utf-8" \
>      -H 'x-node-description: This new node name' \
>      -d '{
>	"header": ["customuid", "emailsha256", "idfa", "num_a", "num_b", "num_c", "num_d", "num_e", "num_f", "txt_g", "goal_conversion_abc", "goal_purchase_xyz"],
>	"data": [
>		["customuid1", "2b96e23f4121c0d939da02ac6c842ee508496d0de2bfbc37ad6c3fe1c161d618", "D14C3XX6-6FXF-413F-B7D6-70B458A7EIYY", 0, 1, 0, 0, 1, 0, "test1 test1", 1, 0],
>		["customuid2", "c4d745d3e1d5ac1f18fa3d53b995d855fdbab061ecf9572dd7304393ba91f69c", "72XX41DB-FEX1-3446-A019-FEB8F2AFE839", 0, 1, 0, 0, 1, 0, "test2 test2", 0, 1],
>		["customuid3", "2aaebdb23a633cf5c6f60d010628ad79f7777673d64bbe210fba83149d936919", "490953XE-6FE4-41A1-EA38-A186A06228E9", 0, 1, 0, 0, 1, 0, "test3 test3", 1, 1],
>		["customuid4", "872262ec751ad9da00ae41f4adf959e4a765511f9fd751e72cb37581888be3a4", "YYX4CXXX-DXXF-FX3F-AXD6-90BX58A7GEXA", 0, 1, 0, 0, 1, 0, "test4 test4", 0, 1],
>		["customuid5", "c2677c9ab3e3e907214afe7bdd880c2a5f5e19873613f6ad285a39921905ac26", "0X5AX1FA-EY2E-4XB6-8262-67Y6F8Y4DD74", 0, 1, 0, 0, 1, 0, "test5 test5", 1, 0]
>	      ]
>       }'
> ```
> Response
> ```javascript
> {
>  "message": {
>    "RESOURCE_ID": "example000data000cell000resource000id",
>    "STATUS": "CREATED"
>  },
>  "status": "success"
> }
> ```

### Description
Create a new data node and upload its data at the same time. Please put the node description in HTTP Header: `x-node-description`

***
# Update Customer Data Resource
This API will be used for update existing customer record and append new customer record for the existing customer data cell in AIXON. This API will be used for incremental update purpose. 

Once the API received the update request, AIXON will queue the update in scheduler. It may take some time for AIXON completes the update.

> [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] Each api request allows 32mb request body, so please make separate requests if all customer data size is over 32mb.

> [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] You could make multiple update customer data requests until all the customer data has been updated or appended.

### API Information

Name | Value
--- | ---
**HTTP Method** | PATCH
**URL** | https://${api-url}/api_upload/v1/csv-upload/${resourceId} 

Example:
> Request
> ```bash
> curl -k -v "https://${AIXON-API-HOST}/api_upload/v1/csv-upload/${resourceId}" \
>      -H "x-api-key: ${api-key}" \
>      -H "Content-Type: application/json; charset=utf-8" \
>      -d '{
>	"header": ["customuid", "emailsha256", "idfa", "num_a", "num_b", "num_c", "num_d", "num_e", "num_f", "txt_g", "goal_conversion_abc", "goal_purchase_xyz"],
>	"data": [
>		["customuid1", "2b96e23f4121c0d939da02ac6c842ee508496d0de2bfbc37ad6c3fe1c161d618", "D14C3XX6-6FXF-413F-B7D6-70B458A7EIYY", 0, 1, 0, 0, 1, 0, "test1 test1", 1, 0],
>		["customuid2", "c4d745d3e1d5ac1f18fa3d53b995d855fdbab061ecf9572dd7304393ba91f69c", "72XX41DB-FEX1-3446-A019-FEB8F2AFE839", 0, 1, 0, 0, 1, 0, "test2 test2", 0, 1],
>		["customuid6", "6aaebdb23a633cf5c6f60d010628ad79f7777673d64bbe210fba83149d936919", "690953XE-6FE4-41A1-EA38-A186A06228E9", 0, 1, 0, 0, 1, 0, "test6 test6", 1, 1],
>		["customuid7", "772262ec751ad9da00ae41f4adf959e4a765511f9fd751e72cb37581888be3a4", "7YX4CXXX-DXXF-FX3F-AXD6-90BX58A7GEXA", 0, 1, 0, 0, 1, 0, "test7 test7", 0, 1],
>		["customuid8", "82677c9ab3e3e907214afe7bdd880c2a5f5e19873613f6ad285a39921905ac26", "8X5AX1FA-EY2E-4XB6-8262-67Y6F8Y4DD74", 0, 1, 0, 0, 1, 0, "test8 test8", 1, 0]
>	      ]
>       }'
> ```
> Response
> ```javascript
> {
>  "message": {
>    "RESOURCE_ID": "example000data000cell000resource000id",
>    "STATUS": "RECEIVED"
>  },
>  "status": "success"
> }
> ```

### Description
You can use PATCH /csv-upload/${resourceId} to manage incremental data update. The `${resourceId}` here is the resource_ID you got before when creating a new customer data cell.
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] The `${resourceId}` is data cell id. The `${resourceId}` could be retrieved from create customer data API response or customer data cell URL in AIXON. In this example, the RESOURCE_ID is `example000data000cell000resource000id`.
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] For existing `customuid` data, this API will update the original customer record. For new `customuid` data, this API will append new customer record into the data cell. In this example, the existing `customuid1` and `customuid2` will be updated. The `customuid6`, `customuid7` and `customuid8` will be appended into customer data cell.
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] The column counts, names and orders must be exactly the same with what you uploaded before. If they are different, please use Create a New API Upload Data instead.

***
# Overwrite Customer Data Resource
This API will be used for overwrite existing customer record and could add new columns for the original data cells. **However, you could only add new columns and do NOT allow to rename or remove original columns.** This API will be used for incremental update purpose. 

Once the API received the update request, AIXON will queue the update in scheduler. It may take some time for AIXON completes the update.

> [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] Each api request allows 32mb request body, so please make separate requests if all customer data size is over 32mb.

> [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] You could make multiple overwrite customer data requests until all the customer data has been overwritten.

### API Information

Name | Value
--- | ---
**HTTP Method** | PUT
**URL** | https://${api-url}/api_upload/v1/csv-upload/${resourceId} 

Example:
> Request
> ```bash
> curl -k -v "https://${AIXON-API-HOST}/api_upload/v1/csv-upload/${resourceId}" \
>      -H "x-api-key: ${api-key}" \
>      -H "Content-Type: application/json; charset=utf-8" \
>      -d '{
>	"header": ["customuid", "emailsha256", "idfa", "num_a", "num_b", "num_c", "num_d", "num_e", "num_f", "txt_g", "goal_conversion_abc", "goal_purchase_xyz"],
>	"data": [
>		["customuid1", "2b96e23f4121c0d939da02ac6c842ee508496d0de2bfbc37ad6c3fe1c161d618", "D14C3XX6-6FXF-413F-B7D6-70B458A7EIYY", 0, 1, 0, 0, 1, 0, "test1 test1", 1, 0],
>		["customuid2", "c4d745d3e1d5ac1f18fa3d53b995d855fdbab061ecf9572dd7304393ba91f69c", "72XX41DB-FEX1-3446-A019-FEB8F2AFE839", 0, 1, 0, 0, 1, 0, "test2 test2", 0, 1],
>		["customuid6", "6aaebdb23a633cf5c6f60d010628ad79f7777673d64bbe210fba83149d936919", "690953XE-6FE4-41A1-EA38-A186A06228E9", 0, 1, 0, 0, 1, 0, "test6 test6", 1, 1],
>		["customuid7", "772262ec751ad9da00ae41f4adf959e4a765511f9fd751e72cb37581888be3a4", "7YX4CXXX-DXXF-FX3F-AXD6-90BX58A7GEXA", 0, 1, 0, 0, 1, 0, "test7 test7", 0, 1],
>		["customuid8", "82677c9ab3e3e907214afe7bdd880c2a5f5e19873613f6ad285a39921905ac26", "8X5AX1FA-EY2E-4XB6-8262-67Y6F8Y4DD74", 0, 1, 0, 0, 1, 0, "test8 test8", 1, 0]
>	      ]
>       }'
> ```
> Response
> ```javascript
> {
>  "message": {
>    "RESOURCE_ID": "example000data000cell000resource000id",
>    "STATUS": "RECEIVED"
>  },
>  "status": "success"
> }
> ```

### Description
You can use PUT /csv-upload/${resourceId} to overwrite the original data cell and add columns. The `${resourceId}` here is the resource_ID you got before when creating a new customer data cell.
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] The `${resourceId}` is data cell id. The `${resourceId}` could be retrieved from create customer data API response or customer data cell URL in AIXON. In this example, the RESOURCE_ID is `example000data000cell000resource000id`.
* You could only add new column. All the original columns MUST be kept.
* You cannot remove the original column. If you do NOT have the values for the original column, just leave the value as null.
* You cannot rename the original column. 
