* [Customer Data Format](#customer-data-format)
* [Example](#example)
* [Create a New API Upload Data](#create-a-new-api-upload-data)
* [Update an Existing Data](#update-an-existing-data)
    * [Overwrite an Existing Data](#overwrite-an-existing-data)
    * [Incremental Update](#incremental-update)

***

# Customer Data Format

The Customer Data Upload API allows you to upload CSV file or JSON data containing your customer information to your Aixon account. Please read the following instructions to help you use this API.

## About customuid
* `customuid` is mandatory and must be placed in the first column of the CSV file. This is your member or customer’s unique identifier. Please do not use personally identifiable information, such as social security number or phone number.
* `customuid` must be unique.

## About other id types
* Please provide one or more of the following information: `idfa`, `email`, `emailsha256` and `googleuid`. The information will help Appier AIXON platform to link the CRM data with online data and unlock more features and insights from the prediction templates.

## Other custom fields
* You can also include more columns containing other CRM fields. Please include prefix to indicate the column type.
* Field name should only contain lower-cased English characters, numbers, and underline "_".

### Text fields

Prefix **`txt_`** indicates this field is a text entry, for example, gender, city, or age group. When you add an API uploaded data into AIXON's brain prediction template, you can use those column type with prefix **`txt_`** to further segment the data. For example, you can use `txt_gender` and value = `Female` to select only female customers in this CRM data set to run prediction. 

### Numeric fields
Prefix **`num_`** indicates this field is a numeric entry, for example, order amounts (`num_order_amount`) or order items (`num_order_items`).

### Goals fields
To help prediction template work, please make sure the column name include prefix **`goal_`** in it. We allow those prefixes currently:
* goal_conversion
* goal_no_visit
* goal_churn
* goal_loyal
* goal_purchase
* goal_action
* goal_click
* goal_pageview

You can upload the customized data file with those prefixes, for example: `goal_loyal_food`, `goal_loyal_toy`

#### Goal values
* 1 indicates that the `customuid` entry that meets the goal definition.
* 0 indicates that the customuid entry does not meet the goal definition.
* Please leave the entry blank if no record of that `customuid` meets the goal definition or not. 

#### The purposes of goals
Different prediction templates support different types of goals, for example "Predict Conversions" template supports `goal_action`, `goal_conversion`, `goal_loyal` and `goal_purchase`. If your data don't contain one of those goals, it cannot use the prediction template.

## Example
```csv
customuid,idfa,emailsha256,txt_area,num_click_num,num_pageview,goal_loyal_food,goal_loyal_toy
c001,XXXXXXXX-XXXX-XXXX-XXXX-777777777777,xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx,taipei,1,10,0,1
c002,,yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy,tainan,3,25,,1
c003,YYYYYYYY-YYYY-YYYY-YYYY-888888888888,,tainan,0,25,0,0
```
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] `idfa`, `email`, `emailsha256` and `googleuid` are allowed multiple values, please use `,` to separate them and use `"` to quote them, ex: `"email1,email2"`

# Create a New API Upload Data
### API Information

Name | Value
--- | ---
**HTTP Method** | PUT
**HTTP Headers** | X-Node-Description
**URL** | https://${api-url}/api_upload/v1/csv-upload

### Description
Create a new data node and upload its data at the same time. Please put the node description in HTTP Header: `X-Node-Description`

# Update an Existing Data
## Overwrite an Existing Data
### API Information

Name | Value
--- | ---
**HTTP Method** | PUT 
**URL** | https://${api-url}/api_upload/v1/csv-upload/{resourceId}

### Description
You can use PUT /csv-upload/{resourceId} to overwrite an existing data. {resourceId} here is the resourceId you got before when creating a new API Upload data.
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] The column counts, names and orders must be exactly the same with what you uploaded before. If they are different, please use Create a New API Upload Data instead.
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] The operation will overwrite the existing data.

## Incremental Update
### API Information

Name | Value
--- | ---
**HTTP Method** | PATCH
**URL** | https://${api-url}/api_upload/v1/csv-upload/{resourceId} 

### Description
You can use PATCH /csv-upload/{resourceId} to manage incremental data update. resourceId here is the resource_ID you got before when creating a new API Upload data.
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] The column counts, names and orders must be exactly the same with what you uploaded before. If they are different, please use Create a New API Upload Data instead.
* [[https://github.com/appier/aixon-api/blob/master/doc_images/warning.png|alt=octocat]] The data will be merged to existing data node based on `customuid`