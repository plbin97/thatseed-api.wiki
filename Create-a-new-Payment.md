# Create a new Payment
API for make a new Wechat Payment

### URL
https://api.thatseed.org/charge/newCharge

### Method
POST

### Parameters
* token String(100) User's Token, you can get it from 
* captcha String(20) Zcapt captcha's verified authID
* money int(8) Amount of money you are going to pay. The unit is cent (about 0.01 balance)

### Response
HTTP status code in 400 means failure, in 200 means success.
* status - success or fail. 
* qrcode - Wechat QR code for payment
* orderID - Some kind of order ID
