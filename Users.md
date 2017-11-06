
### **CREAR USUARIO**
`"/user"   method: 'POST' '{"name":"tomas","lastname":"buchaillot","username":"connor04","password":"password","email":"tombuchaillot@aasd.com"}'`

**_Requeridos : username, password, email_**
**_Min_length de estos campos: 6 chars_**

**Response :**
> status : 201 o 500
> message  = "El usuario fue creado" o "Hubo un problema"

### **CREAR OPERADOR**
`"/operator"   method: 'POST' '{"name":"tomas","lastname":"buchaillot","username":"connor04","password":"password","email":"tombuchaillot@aasd.com"}'`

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
>         "username": "tomas",
> .       "type": "NORMAL"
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

