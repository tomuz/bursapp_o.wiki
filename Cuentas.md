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

Associated Accounts : [Link](https://github.com/tomuz/bursapp/blob/develop/grails-app/conf/ApiCallsJsonConfig.groovy#L32)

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
