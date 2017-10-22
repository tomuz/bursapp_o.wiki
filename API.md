### **BASE**
`"/ping"  method 'GET'`
**Response :**
> pong :)

### **CREAR USUARIO**
`"/user"   method: 'POST' '{"name":"tomas","lastname":"buchaillot","username":"connor04","password":"password","email":"tombuchaillot@aasd.com"}'`

**_Requeridos : username, password, email_**
**_Min_length de estos campos: 6 chars_**

**Response :**
> status : 201 o 500
> message  = "El usuario fue creado" o "Hubo un problema"


### ***GET USER***
`"/user/$userData"    method:'GET'`
_**userData puede ser = id, email o username.**_

**Response :**
> {
>     "user": {
>         "dateCreated": "2017-10-16T01:48:57Z",
>         "email": "tombuchaillot@aasd.com",
>         "id": 10,
>         "lastUpdated": "2017-10-16T01:48:57Z",
>         "lastname": "buchaillot",
>         "name": "tomas",
>         "password": "password",
>         "username": "tomas"
>     }
> }

### ***LOGIN***
`"/user/login"  method: 'POST'`
`'{"username":"connor05","password":"warcraft123"}'`

**Response: 200 OK - 401 not OK  - 500 error **
> {
>     "message": "Logged in.",
>     "status": 200,
>     “expiration_date”: timestamp,
>     "token": "9B1C6CA0-DA8C-4B1F-A219-9EB96AF11226",
>     "user": {
>         "dateCreated": "2017-10-16T01:48:57Z",
>         "email": "tombuchaillot@aasd.com",
>         "id": 10,
>         "lastUpdated": "2017-10-16T01:48:57Z",
>         "lastname": "buchaillot",
>         "name": "tomas",
>         "password": "password",
>         "username": "connor05"
>     }
> }


### ***LOGOUT***
`"/user/logout"  method: 'POST'`
`'{"token":"32E81EF2-2464-4568-A460-7E6AE04F3F07"}'`

### ***OBTENER CUENTAS ASOCIADAS***
`"/user/getAssociatedAccounts" mthod: POST `
`'{"token":"32E81EF2-2464-4568-A460-7E6AE04F3F07"}'`

**Response :  200 - 400 - 500**
> {
>     "account_higyrus": [
>         {
>             "account_id": 1,
>             "bank_accounts": [
>                 {
>                     "id": "1112",
>                     "number": "C45661"
>                 },
>                 {
>                     "id": "1113",
>                     "number": "B45662"
>                 },
>                 {
>                     "id": "1114",
>                     "number": "A45664"
>                 }
>             ],
>             "password": "123123",
>             "username": "higyrus_1"
>         },
>         {
>             "account_id": 3,
>             "bank_accounts": [
>                 {
>                     "id": "110",
>                     "number": "T0M611"
>                 },
>                 {
>                     "id": "109",
>                     "number": "3SK0123"
>                 },
>                 {
>                     "id": "100",
>                     "number": "A4999"
>                 }
>             ],
>             "password": "123123",
>             "username": "higyrus_3"
>         }
>     ],
>     "message": "Se obtuvieron las cuentas correctamente.",
>     "status": 200
> }


### ***ASOCIAR CUENTA***

`"/user/associateAccount" method: 'POST'`
`-d '{"username":"h_account001","password":"123", “token”:”32E81EF2-2464-4568-A460-7E6AE04F3F07”}' (Higyrus)`

**Response: 200 - 500**
> {
>     "message": "Cuenta asociada.",
>     "status": 200,
>     "account_Higyrus": {
>         JSON MISTICO 
> 	“account_id”: “12312312”
> 	“accounts”:[{{},{},{}]
>     }
> }

### ***DESASOCIAR CUENTA***

`“/user/removeAssociatedAccount” method: POST`
`-d ‘{“token”: ‘32E81EF2-2464-4568-A460-7E6AE04F3F07”, “account_id”:”123123213”}’`

**Response: 200 - 400 - 500**
