# Keybinder Help
## Setup  
To setup your keybinder visit the Account page on [Nichio.de](Nichio.de/account.php)    
## Hotkeys  
F2: /carkey  
F3: /carlock  
F4: /motor  
F12: Disable / Enable Keybinder  
X: /handystatus <an/aus>  
Y: Multifunktionstaste  
.: /nimmspice  
,: /nimmdrogen  
STRG + R: /frespawn  
^: /pickwaffe  

## Commands
/autohp: Disable/Enable HP Updater in Chat  
/autolotto: Automatically buy a /lotto ticket  
/nc: Write into the Nichio Chat  
/hotkeys  
/befehle  
/config  
/online  
/wl  
/fsb  
/sb  
/m4  
/shotgun  
/sniper  
/ja  
/nein  
/auf  
/rlotto  
/fin  
/inv  
/skinid  
/h  
/t  
/find  
/show  
/location  
/savepos  
/vkwt  
/vkks  
/autowc  
/laufen  
/version  

## Features
Kill Counter  
Auto-/Zoll  
Auto-r/lotto  
Waffenteile, Spice & Drogen Nutzug  
HP Updater in Chat  
Positionlistener  
Nichio Chat  


# API Usage
(the URL used in the examples will be "nichio.de", however, if you host it yourself you need to replace it with your own and change it in the script)  
To use the API you must use a valid account, then follow in this format  
`https://nichio.de/api/my@email.com/my_password123/`  
note: you need to submit your password hashed in MD5
This will return a JSON containing the key "login" and whether the login was successfuly or not (true or false).  
![https://i.gyazo.com/5fc8a0f68feeee5dccd4726d5833b1ae.png](https://i.gyazo.com/5fc8a0f68feeee5dccd4726d5833b1ae.png)  
To make more use out of the API you for example request who is online by visiting this URL  
`https://nichio.de/api/my@email.com/my_password123/request=getOnline`  
This will return a JSON containing the key getOnline containing the Value of all the users who are online seperated by a `&`.  
![example_getOnline](https://i.gyazo.com/390f84461ef79fcc5811cb16e131dc09.png)  