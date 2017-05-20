You can download the prediction insight results from the API.
* [API Information](#API-Information)

### API Information

Name | Value
--- | ---
**HTTP Method** | GET 
**URL** | http://${AIXON-API-HOST}/api_download/v1/output/{resourceId}

### How
After creating a brain using CSV data with specific brain templates, you can build a robot to export the insight result.
[[https://github.com/appier/aixon-api/blob/master/doc_images/select_export.png]]

After the robot execution done, you can download the results via Web UI or API-Download endpoint. You can get the related information via the robot detail page.
[[https://github.com/appier/aixon-api/blob/master/doc_images/export_insight.png]]