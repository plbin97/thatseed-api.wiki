# Register (Sign up)
API for create a new user
### URL
https://api.thatseed.org/user/register
### Method
Post
### Parameters
* username String(6-30) Unique username
* password String(6-30) Password for username
* captcha String(20) Zcapt captcha's verified authID
### Response
HTTP status code in 400 means failure, in 200 means success.
* status Success or Fail
* massage more detail explanation

