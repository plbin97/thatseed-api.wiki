# Buy Time Plan
Use balance in user's account to pay for the time plan. 
### URL
https://api.thatseed.org/timeplan/getTimeplan
### Method
POST
### Parameters
* token String(100) User's Token; you can get it in Login API
* num int(10) Number of day you are going to pay, but larger than 7
### Response
HTTP status code in 400 means failure, in 200 means success.
* status Success or Fail
* massage Detail
