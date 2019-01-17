# Login (Sign in)
For User login function
### URL: 
https://api.thatseed.org/user/login
### Method: 
POST
### Parameters: 
* username - User's Name - Length lower than 30
* password - User's Password - Length lower than 30
* captcha - Zcapt captcha's verified authID
### Response: 
 HTTP status code in 400 means failure, in 200 means success. 
* status - String(16) - Login Success or Login Failed
* details - String(64) - Detail massage
* key - String(32) - the user's token, this is the key for communication between user and server. 