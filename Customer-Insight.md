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

Currently we support two kinds of output format: CSV (default) and JSON.

Example:

1. CSV (default output)
> Request
> ```bash
> curl -k -v "https://aixon.appier.com/api_download/v1/output/${resourceId}" \
>      -H "x-api-key: ${api-key}" \
>      -o output.csv
> ```

2. JSON
> Request
> ```bash
> curl -k -v "https://aixon.appier.com/api_download/v1/output/${resourceId}" \
>      -H "x-api-key: ${api-key}" \
>      -H "file-format: json"
>      -o output.json
> ```

You will get the API response then process and import into your CRM customer records.

***
### How to Export Customer Insight 
You can export customer insight from the following brain prediction results in AIXON if the brain source data includes customer data with customuid, which means the prediction data sources include the customer data you imported from CRM system:
* Predict Conversions
* Analyze and Segment Users

Choose "Export Prediction Insight" when you deploy one of the brains mentioned above. You can locate the option as the image below shows:
 
[[https://github.com/appier/aixon-api/blob/master/doc_images/select_export.png]]

After the robot execution is completed, you can download the results via the download link in the Robot detail page or API-Download endpoint as the image below shows. 
[[https://github.com/appier/aixon-api/blob/master/doc_images/export_insight.png]]

***
### About Customer Insight
Some notes regarding the prediction insights:

* Predictions will be updated on a weekly basis

* Prediction and insight results will depend on which Brain you use to deploy this Robot

* Predict Conversions output format

  * `custom_uid` =&gt; Derived from the `custom_uid` in the CRM data you used for this Robot

  * `email_sha256`

  * `idfa`

  * `dmp_id`

  * `conversion score` =&gt; On the granular level, AIXON will rank the users based on their probability to convert. AIXON will then give a score of 100 to user\(s\) in the group with highest probability. Please note that a score of 100 does NOT mean that the user has a probability of 100% to convert.

  * `prediction valid start time`

  * `prediction valid end time`

  * `use PC in last 7 days` =&gt; Binary \(`0` or `1`\)

  * `use mobile in last 7 days` =&gt; Binary \(`0` or `1`\)

  * Events in the last 7 days

    * Events \(e.g., login, view products, add products to cart, etc.\), are based on the tracking tags installed on your site. This insights will give you information whether any user triggered any event in the last 7 days.

    * The column name\(s\) will be: `{event} in {site_id} in the last 7 days`

    * Binary \(`0` or `1`\) 

[[https://github.com/appier/aixon-api/blob/master/doc_images/predict_conversions_insights.png]]

#### 

* Analyze and Segment Users output format

  * `custom_uid` =&gt; Derived from the `customuid` in the CRM data you used for this Robot
    * We will only export `custom_uid`s that have `general topics`

  * `email_sha256`

  * `idfa`

  * `dmp_id`

  * `Out of network keywords` =&gt; Keywords derived from websites (other than yours) that users visited (String, separated by comma \(,\))

  * `In network keywords` =&gt; Keywords derived from your websites (String, separated by comma \(,\))

  * `Preset Interest / keywords` => Keywords and group of keywords (interests) pre-set by Appier (Interest / keyword1, keyword2, keyword3, etc.)

  * `My Interest / keywords` => Keywords and group of keywords (interests) customized by you (Interest / keyword1, keyword2, keyword3, etc.)

  * `Custom keywords` =&gt; Keywords customized by you (String, separated by comma)

  * `Keyword timeframe` =&gt; how far into the past we extracted the user's topic interests

[[https://github.com/appier/aixon-api/blob/master/doc_images/analyze_segment_insights.png]]
