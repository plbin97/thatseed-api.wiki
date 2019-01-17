# Change Password
API for changing user password
### URL
https://api.thatseed.org/user/changePassword
### Method
POST
### Parameters
* SecToken String(100) Token for a user; you can get it in Login API. 
* originalPassword String(30) User's original password
* newPassword String(6-30) New password for user
### Response
HTTP status code in 400 means failure, in 200 means success.
* status Success or Fail
* massage Detail