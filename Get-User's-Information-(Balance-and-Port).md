# Get User's Information
API for getting user's balance and port, and also the time plan remaining time

### URL 
https://api.thatseed.org/userInfo

### Method
POST

### Parameters
* token String(100) User's Token

### Response
HTTP status code in 400 means failure, in 200 means success.
* balance - the amount of money
* port - the port
* endOfTimePlan - the millisecond of time plan remains