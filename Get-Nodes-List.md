# Get Nodes List
API for getting the nodes (servers) List
### URL 
https://api.thatseed.org/server/getServer
### Method
POST
### Parameters
* token String(100) User's unique Token; you can get it from Login API
### Response
HTTP status code in 400 means internal error or Token incorrect, in 200 means OK.

This API would response an JSON array; each element contain an object (a dictionary in python, or a map in Java). 

Suppose the an element of the array is arr[i]: 

* arr[i].ip - the address of the node. 
* arr[i].price_1g - the price for 1 GB traffic. 
* arr[i].type - 0 means we would charge money whether you paid for time plan or not; 1 means you don't need to pay if you paid for time plan. 
* arr[i].des - Some description about the node. 
* arr[i].recommend - 1 means recommend
* arr[i].name - Location of node
* arr[i].purpose - Function of node