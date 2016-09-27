## Signup :
![](https://github.com/pptik/Mobile--Derek-Locator/blob/master/Screen%20Shot%202016-09-22%20at%203.23.52%20PM.png?raw=true)

**PARAM (Role : 1, 2, 3)**

name : nama

email : email

nomor_telepon : nomor hp

user : username

pass : password

role : role id

id_unit : unit id

**Role id :**

1 = Admin

2 = driver

3 = user

**id_unit :**

Id unit adalah id mobil derek. Misal Plat Nomor, diisi jika role saat signup = 2. Jika enggak (bukan role = 2), gausah dimasukin ke parameter saat request

## Sigin :
![](https://github.com/pptik/Mobile--Derek-Locator/blob/master/Screen%20Shot%202016-09-22%20at%201.48.13%20PM.png?raw=true)

**PARAM (Role : 1, 2, 3)**

user : username

pass : password

## Add report (Panic button) 👍 

![](https://github.com/pptik/Mobile--Derek-Locator/blob/master/Screen%20Shot%202016-09-22%20at%203.24.17%20PM.png?raw=true)

**PARAM (Role : 3)**

user : username

location : lokasi user berada

latitude : latitude gps

longitude : longitude gps

nomor_telepon : nomor telepon user

## Update Location (Only for driver) :

![](https://github.com/pptik/Mobile--Derek-Locator/blob/master/Screen%20Shot%202016-09-27%20at%2010.36.18%20AM.png?raw=true)

**PARAM (Role : 2)**

user : username

location : lokasi user berada

latitude : latitude gps

longitude : longitude gps
