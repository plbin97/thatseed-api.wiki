# Polling the Payment Status
API for polling the payment status. You can send the request in each second. 

### URL
https://api.thatseed.org/charge/checkTemp

### Method
GET

### Parameters
* orderID String(60) Order ID you got from Payment. 

### Response
HTTP status code in 400 means failure, in 200 means success.

While HTTP status code in 200, the response text is "0" means the payment has not not been paid, and "1" means has already been paid. 