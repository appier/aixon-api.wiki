The Customized Data Upload API allows you to upload CSV file or JSON data containing CRM data to your account. Please read the following instructions to help you use this API.

## About customuid
* `customuid` is mandatory and must be placed in the first column of the CSV file. This is your member or customer’s unique identifier. Please do not use personally identifiable information, such as social security number or phone number.
* `customuid` must be unique.

## About other id types
* Please provide one or more of the following information: `idfa`, `email`, `emailsha256` and `googleuid`. The information will help Appier AIXON platform to link the CRM data with online data and unlock more features and insights from the prediction templates.

## Other custom fields
You can also include more columns containing other CRM fields. Please include prefix to indicate the column type.

### Text fields

Prefix **`txt_`** indicates this field is a text entry, for example, gender, city, or age group. When you add an API uploaded data into AIXON's brain prediction template, you can use those column type with prefix **`txt_`** to further segment the data. For example, you can use `txt_gender` and value = `Female` to select only female customers in this CRM data set to run prediction. 

### Numeric fields
Prefix **`num_`** indicates this field is a numeric entry, for example, order amounts(`num_order_amount`) or order items(`num_order_items`).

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
