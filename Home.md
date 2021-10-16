# API Usage
(the URL used in the examples will be "nichio.de", however, if you host it yourself you need to replace it with your own and change it in the script)  
To use the API you must use a valid account, then follow in this format  
`https://nichio.de/api/my@email.com/my_password123/`  
This will return a JSON containing the key "login" and whether the login was successfuly or not (true or false).  
![https://i.gyazo.com/5fc8a0f68feeee5dccd4726d5833b1ae.png](https://i.gyazo.com/5fc8a0f68feeee5dccd4726d5833b1ae.png)  
To make more use out of the API you for example request who is online by visiting this URL  
`https://nichio.de/api/my@email.com/my_password123/request=getOnline`  
This will return a JSON containing the key getOnline containing the Value of all the users who are online seperated by a `&`.  
![example_getOnline](https://i.gyazo.com/390f84461ef79fcc5811cb16e131dc09.png)  