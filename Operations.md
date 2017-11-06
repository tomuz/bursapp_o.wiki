### ***OBTENER FONDOS***
`"/operations/getFunds" mthod: POST `
`'{"token":"32E81EF2-2464-4568-A460-7E6AE04F3F07"}'`

**Response :  200 - 400 - 500**
> {
>     "funds": [
>         {
>             "id": 1,
>             "name": "Fondo 1"
>         },
>         {
>             "id": 2,
>             "name": "Fondo 2"
>         }
>     ],
>     "message": "Se obtuvieron los fondos correctamente.",
>     "status": 200
> }

### ***CREAR OPERACION***
`"/operations" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","fund_id":1,"bank_account_id":1112,"amount":1500.10,"type":"RESCATE"}'`

bank_account_id = numero de la cuenta bancaria con la que se quiere hacer la transaccion (las cuentas que estan dentro de las cuentas Higyrus).

Operation Types: [Link](https://github.com/tomuz/bursapp/blob/develop/grails-app/utils/bursapp/operations/OperationsType.groovy#L7)
**Response :  200 - 400 - 500**
> {
>     "message": "Se creo la operacion correctamente.",
>     "operation_id": 2,
>     "status": 200
> }

### ***CREAR OPERACION DE RESCATE TOTAL***
`"/operations" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","fund_id":1,"bank_account_id":1112,"amount":1500.10,"type":"RESCATE", **"rescue_all":true**}'`

bank_account_id = numero de la cuenta bancaria con la que se quiere hacer la transaccion (las cuentas que estan dentro de las cuentas Higyrus).

Operation Types: [Link](https://github.com/tomuz/bursapp/blob/develop/grails-app/utils/bursapp/operations/OperationsType.groovy#L7)
**Response :  200 - 400 - 500**
> {
>     "message": "Se creo la operacion correctamente.",
>     "operation_id": 2,
>     "status": 200
> }

### ***OBTENER TODAS LAS OPERACIONES COMPLETADAS***
`"/operations/all" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","bank_account_id":1112}'`

bank_account_id = numero de la cuenta bancaria con la que se quiere hacer la transaccion (las cuentas que estan dentro de las cuentas Higyrus).

Operation Status: [Link](https://github.com/tomuz/bursapp/blob/develop/grails-app/utils/bursapp/operations/OperationsStatus.groovy#L7)
**Response :  200 - 400 - 500**
> {
>     "message": "Se obtuvieron las operaciones correctamente.",
>     "operations": [
>         {
>             "accountId": 1112,
>             "amount": 1500.1,
>             "class": "bursapp.Operation",
>             "fundId": 1,
>             "id": 2,
>             "insertDate": "2017-11-05T22:52:56Z",
>             "lastUpdate": "2017-11-05T22:52:56Z",
>             "operatorId": 0,
>             "status": "SUCCESS",
>             "type": "RESCATE",
>             "userId": 12
>         }
>     ],
>     "status": 200
> }

### ***OBTENER TODAS LAS OPERACIONES PENDIENTES***
`"/operations/pending" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","bank_account_id":1112}'`

bank_account_id = numero de la cuenta bancaria con la que se quiere hacer la transaccion (las cuentas que estan dentro de las cuentas Higyrus).

Operation Status: [Link](https://github.com/tomuz/bursapp/blob/develop/grails-app/utils/bursapp/operations/OperationsStatus.groovy#L7)

**SOLO SON OPERACIONES PENDING y APPROVED_PENDING_EJECUTION**
**Response :  200 - 400 - 500**
> {
>     "message": "Se obtuvieron las operaciones correctamente.",
>     "operations": [
>         {
>             "accountId": 1112,
>             "amount": 1123.0,
>             "class": "bursapp.Operation",
>             "fundId": 1,
>             "id": 5,
>             "insertDate": "2017-11-05T23:28:25Z",
>             "lastUpdate": "2017-11-05T23:28:25Z",
>             "operatorId": 0,
>             "status": "APPROVED_PENDING_EJECUTION",
>             "type": "SUSCRIPCION",
>             "userId": 12
>         },
>         {
>             "accountId": 1112,
>             "amount": 1500.1,
>             "class": "bursapp.Operation",
>             "fundId": 1,
>             "id": 4,
>             "insertDate": "2017-11-01T23:28:16Z",
>             "lastUpdate": "2017-11-05T23:28:16Z",
>             "operatorId": 0,
>             "status": "PENDING",
>             "type": "SUSCRIPCION",
>             "userId": 12
>         }
>     ],
>     "status": 200
> }


### ***OBTENER TODAS LAS OPERACIONES POR FECHA***
`"/operations/pending" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","bank_account_id":1112, "date_start": "2017-11-01 00:00:00","date_finish":"2017-11-03 00:00:00"}'`

bank_account_id = numero de la cuenta bancaria con la que se quiere hacer la transaccion (las cuentas que estan dentro de las cuentas Higyrus).

**EL FORMATO DE LAS FECHAS ES yyyy-MM-dd HH:mm:ss**
**Response :  200 - 400 - 500**
> {
>     "message": "Se obtuvieron las operaciones correctamente.",
>     "operations": [
>         {
>             "accountId": 1112,
>             "amount": 1123.0,
>             "class": "bursapp.Operation",
>             "fundId": 1,
>             "id": 5,
>             "insertDate": "2017-11-05T23:28:25Z",
>             "lastUpdate": "2017-11-05T23:28:25Z",
>             "operatorId": 0,
>             "status": "APPROVED_PENDING_EJECUTION",
>             "type": "SUSCRIPCION",
>             "userId": 12
>         },
>         {
>             "accountId": 1112,
>             "amount": 1500.1,
>             "class": "bursapp.Operation",
>             "fundId": 1,
>             "id": 4,
>             "insertDate": "2017-11-01T23:28:16Z",
>             "lastUpdate": "2017-11-05T23:28:16Z",
>             "operatorId": 0,
>             "status": "PENDING",
>             "type": "SUSCRIPCION",
>             "userId": 12
>         }
>     ],
>     "status": 200
> }


