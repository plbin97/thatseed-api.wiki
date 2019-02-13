# Get user's payment history
Get user's payment history

### URL
https://api.thatseed.org/bills

### Method
POST

### Parameters
* token String(100) user's Token

### Response
HTTP status code in 400 means failure, in 200 means success.

While HTTP status code is 200, the API would send an array in JSON format. 
Suppose the element of array is arr[i]

arr[i].money - the amount of money for the payment (Unit is cent (0.01 balance))

arr[i].id - the payment ID

arr[i].qrcode - the qr code URL of the paument

arr[i].status - the payment status, 0 means has not been paid, and 1 means has already been paid. 