# Trace.ai Custom CRUD APIs

## CREATE API

DEV - URL: https://sgebrtk3l4.execute-api.us-east-1.amazonaws.com/v1/neo-app-trace-master-create-psql

Payload: 

`{
    "TableName": ["neotrace_product_master"],
    "Data": {
        "SensorID": ["sensor_test"],
        "AssetID": ["asset_test"],
        "ProductID": ["STest1"],
        "ProductName": ["STest1"]
    }
}`

Notes: 
* The same API can be used for bulk upload as well. Please pass multiple values in the value list.
  -Example of bulk upload: 
   `"Data": {"SensorID": ["sensor_test","sensor_test2"],"AssetID": ["asset_test","asset_test2"],"ProductID": `
    `["STest1","STest2"],"ProductName": ["STest1","STest2"]}`

* In case you don't want to send values for all columns, you can do that by:
  - Avoid sending that column in case of single upload. (Blank columns will be filled with 'nulls')
  - Or sending an empty string `[""]` in case of bulk upload. Empty string because, sequencing logic works on indexing of 
    each value in the list.



## READ API

DEV - URL: https://or8c8xx230.execute-api.us-east-1.amazonaws.com/v1/neo-app-trace-master-read-table

Payload:

`{
    "TableName": ["tagbox_alert_master"],
    "columnFilter": {
        "Parameter": {
            "Operator": "IN",
            "Values": ["DailyAssetCount"]
        }
    },
    "orderByColumnName": ["AlertID"],
    "orderBy": "ASC"
}`

Notes:
* For READing with column filters and OrderBy clause:
`{
    "TableName": [
        "tagbox_alert_master"
    ],
    "columnFilter": {
        "Parameter": {
            "Operator": "IN",
            "Values": [  "Pressure", "Shock" ]
        }
    },
    "orderByColumnName": [ "AlertID" ],
    "orderBy": "ASC"
}`

* For READing without column filter but with ORDERBY clause:
`{
    "TableName": [
        "tagbox_alert_master"
    ],
    "columnFilter": {},
    "orderByColumnName": ["AlertID"],
    "orderBy": "ASC"
}`

* For READing without column filter and without ORDERBY clause:
`{
    "TableName": [
        "tagbox_alert_master"
    ],
    "columnFilter": {},
    "orderByColumnName": [],
    "orderBy": ""
}`



## UPDATE API

DEV - URL: https://or8c8xx230.execute-api.us-east-1.amazonaws.com/v1/neo-app-trace-master-update-table

Payload:

`{
    "TableName": [
        "neotrace_site_master"
    ],
    "columnUpdate": [
        {
            "GatewayID": "Site666GW",
            "Lat": "889",
            "Long": "99",
            "SiteDescription": "iowehfiu",
            "SiteID": "Site999",
            "SiteName": "Site777",
            "ZoneName": "Site666Zon",
            "contactName": "wieh",
            "EmailID": "iweuhf@iuwgef.com",
            "Phone": "23489723",
            "Module": "Outdoor"
        }
    ],
    "columnPkey": {
        "SiteID": "Site787"
    }}`

Notes:
* UPDATE APIs logic is dependent on the Primary Key of the table which the input form is targeted at.
  Since the update will be done only one row at a time, we are using Primary Key to target one particular row.
  ("Updating multiple row" functionality can be added, if needed.)

* The payload expects values to be send for all columns irrespective of it being edited or not. If any column is missing, 
  the API would convert that column's value to null. This allows us to update multiple fields in a single API call. 



## DELETE API

DEV - URL: https://or8c8xx230.execute-api.us-east-1.amazonaws.com/v1/neo-app-trace-master-delete-table

Payload:

`{
    "TableName": [ "neotrace_product_master" ],
    "columnFilter": {
        "SensorID": {
            "Operator": "EQ",
            "Values": "Send889"
        }
    },
    "columnPkey": {
        "ProductID": "Prod889"
    }
}`

Notes:
* Same as update api, DELETE also works based on Primary Key logic.
* We can update this api to remove column filter from the payload, as knowing the PKey could be sufficient. This can 
  enable the api to delete multiple rows.
***
