You can download the prediction insight results from the API. Prediction insight is per user base -you will get a list of insights broken down by user (customuid). 

* [API Information](#api-information)
* [How to Export Prediction Insight](#how-to-export-prediction-insight)

### API Information

Name | Value
--- | ---
**HTTP Method** | GET 
**URL** | https://${AIXON-API-HOST}/api_download/v1/output/{resourceId}

### How to Export Prediction Insight 
You can export prediction insight from the following brain prediction results in Aixon if the brain source data includes customer data with customuid:
* Predict Conversions
* Predict Churn
* Analyze and Segment Users
* Expand Reach across Devices

Choose "Export Prediction Insight" when you deploy one of the brains mentioned above. You can locate the option as the image below shows:
 
[[https://github.com/appier/aixon-api/blob/master/doc_images/select_export.png]]

After the robot execution is completed, you can download the results via the download link in the Robot detail page or API-Download endpoint as the image below shows. 
[[https://github.com/appier/aixon-api/blob/master/doc_images/export_insight.png]]