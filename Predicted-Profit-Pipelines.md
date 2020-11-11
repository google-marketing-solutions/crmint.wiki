# Introduction
CRMint is a platform on which you can build and leverage already built pipelines for running automation jobs.

## Predicted Profit

This set of pipelines is consisted of the following pipelines:
1. Data Assessment: Performs assessment on client data to verify that information is sufficient
2. Monthly Training: Aggregates customer data and builds up the features required for the AutoML regression model
3. Daily Predictions: Predicts future profit for customers that made a purchase in the last 24 hours
4. Monthly Predictions: At the start of each month, predicts the future profit for all active customers in the past 12 month period

_(For non Google Analytics 360 customers only)_ GA import to BigQuery: Imports daily the data from Google Analytics to BigQuery.

### Prerequisites

#### Upload data to Google Cloud BigQuery Project

Before starting this process please refer to the [data requirements document](https://docs.google.com/presentation/d/1GG55YowzFkE4AEwp8jeftZSeACb5TjsLNVNTTSQY4EM/edit#slide=id.g76e93c3280_0_0) in order to have your 1st party data aka ERP, [Merchant Center](https://cloud.google.com/solutions/connecting-merchant-center-to-bigquery) and [Google Analytics data](https://support.google.com/analytics/answer/3416092?hl=en) in the correct format and exported daily. 

#### Install CRMint 

Things to note:
* You need to be Google Cloud Project Owner to successfully install it 
* If you stumble upon any issues with this process, please check the [issues page](https://github.com/google/crmint/issues) first

### GCLOUD SETUP GUIDE

#### Create Storage Bucket
For the AutoML output, we require [to create a Google Cloud Storage bucket](https://cloud.google.com/storage/docs/creating-buckets) and provide the name of it as a global variable. See below ‘configure pipelines parameters’. 

#### Create BigQuery Dataset
Unless you need to leverage an existing BigQuery dataset for a specific reason, we highly recommend [creating a new BigQuery dataset](https://cloud.google.com/bigquery/docs/datasets). You would need to provide the name of the bigquery dataset as a global variable. See below ‘configure pipelines parameters’. 
This dataset will be used for storing all the tables created by the pipelines.

#### Create BigQuery Tables (for non ga360 customers)
Customers not using Google Analytics 360 cannot benefit from the automatic export of data to BigQuery. There they would need to use an alternative solution. This project provides a pipeline for importing this data from non ga360 to BigQuery called “GA import to BQ”. 
Also as the schema of the GA360 export to BQ and the output of this pipeline don’t match 100%, there are two sets of pipelines built to work with the two use cases. For further details see below the section on 'Importing Pipelines'.

#### For the “GA import to BQ” pipeline to work, you would need

1) Grant CRMint service account read access to Google Analytics. The CRMint Service Account can be found in the Settings tab of your CRMint instance.

2) to manually create three BQ tables in the same BQ project & dataset with the following schema:

crmint_transactions
* ga_transactions: INTEGER
* ga_transactionId: STRING
* ga_sourceMedium: STRING
* ga_campaign: STRING
* ga_city: STRING
* ga_browser: STRING
* ga_deviceCategory: STRING
* ga_hostname: STRING
* ga_mobileDeviceBranding: STRING

crmint_customer_behaviour

* ga_pageviews: INTEGER
* ga_timeOnPage: INTEGER
* ga_itemRevenue: STRING
* ga_productListClicks: INTEGER
* ga_productAddsToCart: INTEGER
* ga_productRemovesFromCart: INTEGER
* ga_productCheckouts: INTEGER
* ga_productRefunds: INTEGER
* ga_productListViews: INTEGER
* ga_productDetailViews: INTEGER
* ga_transactionId: STRING
* ga_date: STRING
* ga_dateHourMinute: STRING

crmint_products
* ga_transactionId: STRING
* ga_productSku: STRING
* ga_productName: STRING
* ga_productBrand: STRING
* ga_productVariant: STRING
* ga_itemRevenue: FLOAT

#### Sharing External Datasets
If part of your data is not in the same dataset as the one you’re planning to use, you need to grant viewer access to the CRMint service account for the dataset/project. 
The CRMint Service Account can be found in the Settings tab of your CRMint instance.

### CRMINT PIPELINES SETUP GUIDE

#### Importing Pipelines
The predicted profit project has [4 pipelines](https://github.com/google/crmint/tree/master/docs/pipelines/predicting-profit/GA360) (for GA360 customers) that should be imported to the deployed CRMint version inside your App Engine instance. If your customer is usign Google Analytics but not 360, you can find the pipelines [here](https://github.com/google/crmint/tree/master/docs/pipelines/predicting-profit/non_GA360). 

#### Configure Pipeline Parameters
In order for the pipeline to work successfully you would need two things:

1. Making sure the data schema is matching the one provided in the [data requirements document](https://docs.google.com/presentation/d/1GG55YowzFkE4AEwp8jeftZSeACb5TjsLNVNTTSQY4EM/edit#slide=id.g76e93c3280_0_0). If not, you will need to specify the columns used and add the existing field names as alias e.g. if you have a field name called my_date, you’d need to modify the code to: `my_date AS ORDER_DATE`

2. The CRMint Global Variables can be found in the Settings tab of your CRMint instance. 
Add the following global variables:

_Name of global variable: Recommended values_

* AUTOML_MODEL_NAME: predictedprofit
* BQ_DATASET_ID: [client_name]_ltv_pilot _Use the same name from the step ‘Create BigQuery dataset’_
* BQ_ERPTABLE_ID: As provided by the customer
* BQ_ERP_DATASET_ID: As provided by the customer
* BQ_GA_DATASET_ID: As provided by the customer
* BQ_GA_PROJECT_ID: As provided by the customer
* BQ_MC_TABLE_ID: As provided by the customer
* BQ_MC_DATASET_ID: As provided by the customer
* BQ_PROJECT_ID: As provided by the customer
* FAP: 12
* GA_CLIENT_ID: zzzz.pppp
* GA_TID: UA-xxxxx-y
* GS_BUCKET_NAME**: Crmint_[client_name] _Use the same name from the step ’Create storage bucket’_
* MAX_CUSTOMERS_PER_COOKIE: 10
* STEP_MONTH: 6
* TAP: 12
* VIEW_IDS: Your GA view ID
* GA_TABLE_ID: ga_sessions_all 

#### Configure Pipeline Schedules
Except the data assessment pipeline, all other pipelines should be scheduled using a Cron Format. You can specify the schedule in the edit section of each pipeline. 
We recommend scheduling the pipeline after the daily export has been completed.

#### Set Email for Notifications
In the same edit location of each pipeline you can configure an email for notification. This is handy for the pipelines that take some time to complete like the monthly training.

#### Debugging from Logs
In each pipeline there’s a tab for the logs. There you can find the reason why a job has failed. 

