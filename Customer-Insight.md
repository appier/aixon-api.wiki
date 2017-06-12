# Query Customer Insight Resource
You can download the prediction insight results from the API, in order to enrich your CRM customer data. Prediction insight is per user base - you will get a list of insights broken down by customer `customuid`. 

To understand customer insight and the API:
* [API Information](#api-information)
* [How to Export Prediction Insight](#how-to-export-prediction-insight)
* [About Customer Insight](#about-customer-insight)

### API Information

Name | Value
--- | ---
**HTTP Method** | GET 
**URL** | https://${AIXON-API-HOST}/api_download/v1/output/${resourceId}

Example:
> Request
> ```bash
> curl -k -v "https://${AIXON-API-HOST}/api_upload/v1/output/${resourceId}" \
>      -H "x-api-key: ${api-key}" \
>      -H "Content-Type: application/json; charset=utf-8"
> ```

You will get the API response then process and import into your CRM customer records.

***
### How to Export Customer Insight 
You can export customer insight from the following brain prediction results in AIXON if the brain source data includes customer data with customuid, which means the prediction data sources include the customer data you imported from CRM system:
* Predict Conversions
* Predict Churn
* Analyze and Segment Users
* Expand Reach across Devices

Choose "Export Prediction Insight" when you deploy one of the brains mentioned above. You can locate the option as the image below shows:
 
[[https://github.com/appier/aixon-api/blob/master/doc_images/select_export.png]]

After the robot execution is completed, you can download the results via the download link in the Robot detail page or API-Download endpoint as the image below shows. 
[[https://github.com/appier/aixon-api/blob/master/doc_images/export_insight.png]]

***
### About Customer Insight
Predicted customer insight will be updated on weekly basis. 
Customer Insights include:
* customuid: Mapping to your `customeruid` from customer data imported to AIXON
* general topics: Customer interested topics, strings separated by comma (,)
* use PC in last 7 days: Value as 0 or 1
* use Mobile in last 7 days: Value as (0 or 1
* event in last 7 days: Events are the tracking tags installed in client's network. Knowing the customer trigger which event in last 7 days. Column name format as {Event} in {site ID} in last 7 days. Value as (0 or 1) 