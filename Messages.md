### ***OBTENER CUENTAS ASOCIADAS***
`"/messages" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","bank_account_id":1112'`

**Response :  200 - 400 - 500**
> {
>     "message": "Se obtuvieron los mensajes correctamente.",
>     "messages": [
>         {
>             "bankAccountId": 1112,
>             "class": "bursapp.Message",
>             "id": 5,
>             "insertDate": "2017-11-07T03:57:20Z",
>             "message": "Su pedido de rescate numero 11 ha sido registrado.",
>             "userId": 12
>         },
>         {
>             "bankAccountId": 1112,
>             "class": "bursapp.Message",
>             "id": 4,
>             "insertDate": "2017-11-07T03:42:23Z",
>             "message": "Su pedido de rescate numero 10 ha sido registrado.",
>             "userId": 12
>         },
>         {
>             "bankAccountId": 1112,
>             "class": "bursapp.Message",
>             "id": 3,
>             "insertDate": "2017-11-07T03:38:09Z",
>             "message": "Su pedido de rescate numero 9 ha sido registrado.",
>             "userId": 12
>         },
>         {
>             "bankAccountId": 1112,
>             "class": "bursapp.Message",
>             "id": 1,
>             "insertDate": "2017-11-06T00:52:40Z",
>             "message": "Su deposito numero 8 ha sido registrado.",
>             "userId": 12
>         }
>     ],
>     "status": 200
> }
