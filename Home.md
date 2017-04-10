# Welcome to the muleDBPolling wiki!

## Environment Set Up

You need to have preinstalled SQL server. Create a database with the name of "MuleDemoDb".

![](https://github.com/kianting/muleDBPolling/blob/master/img/MuleDBPollingDemoDB.JPG)

Open up the [table creation query](https://github.com/kianting/muleDBPolling/blob/master/src/test/resources/DBPollingScenario.sql) as per the depiction and execute it. Then it will create all the necessary tables and records for you to run the mule applicaiton.

## Resetting the Enployee ID watermark with Postman
Use postman to reset the Polling Scope Watermark. The the following is the post man water mark.
![Resetting the Watermark](https://github.com/kianting/muleDBPolling/blob/master/img/PostManWaterMarkReset.JPG)

This is the URL that you are suppose to set in Postman.
http://localhost:8081/pollReset?lastEmployeeID=1000

