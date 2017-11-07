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
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","fund_id":1,"bank_account_id":1112,"type":"RESCATE", "rescue_all":true}'`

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

### ***OBTENER TODAS LAS OPERACIONES PENDIENTES***
`"/operations/pending" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","bank_account_id":1112}'`

bank_account_id = numero de la cuenta bancaria con la que se quiere hacer la transaccion (las cuentas que estan dentro de las cuentas Higyrus).

Operation Status: [Link](https://github.com/tomuz/bursapp/blob/develop/grails-app/utils/bursapp/operations/OperationsStatus.groovy#L7)

**SOLO SON OPERACIONES PENDING y APPROVED_PENDING_EJECUTION**

### ***OBTENER TODAS LAS OPERACIONES POR FECHA***
`"/operations/pending" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","bank_account_id":1112, "date_start": "2017-11-01 00:00:00","date_finish":"2017-11-03 00:00:00"}'`

bank_account_id = numero de la cuenta bancaria con la que se quiere hacer la transaccion (las cuentas que estan dentro de las cuentas Higyrus).

**EL FORMATO DE LAS FECHAS ES yyyy-MM-dd HH:mm:ss**

### ***OBTENER TODAS LAS OPERACIONES DE LOS ULTIMOS 30 DIAS***
`"/operations/last" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","bank_account_id":1112}'`

bank_account_id = numero de la cuenta bancaria con la que se quiere hacer la transaccion (las cuentas que estan dentro de las cuentas Higyrus).

** OPERATIONS RESPONSE **
{
    "message": "Se obtuvieron las operaciones correctamente.",
    "operations": [
        {
            "amount": 1500.1,
            "amountDetail": "D",
            "bankAccountId": 1112,
            "fundId": 1,
            "fundName": "CAFCI 1542",
            "id": 11,
            "insertDate": "2017-11-07T03:57:19Z",
            "lastUpdate": "2017-11-07T03:57:19Z",
            "operationTitle": "Liquidacion de Rescate",
            "operatorId": 0,
            "status": "PENDING",
            "type": "RESCATE",
            "userId": 12
        },
        {
            "amount": 10000.1,
            "amountDetail": "D",
            "bankAccountId": 1112,
            "fundId": 1,
            "fundName": "CAFCI 1542",
            "id": 9,
            "insertDate": "2017-11-07T03:42:23Z",
            "lastUpdate": "2017-11-07T03:42:23Z",
            "operationTitle": "Liquidacion de Rescate",
            "operatorId": 0,
            "status": "PENDING",
            "type": "RESCATE",
            "userId": 12
        }
    ],
    "status": 200
}




### ***CREAR STATUSES CUSTOM***
`"/operations/status" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","bank_account_id":1112, "status": "PENDING_DOCUMENTATION"}'`
**EL TOKEN TIENE QUE SER DE USUARIO TIPO OPERATOR**

**Response :  200 - 400 - 404 - 500**
> {
>     "message": "Se creo el estado correctamente.",
>     "status": 200
> }

### ***OBTENER STATUSES CUSTOM***
`"/operations/getStatuses" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","bank_account_id":1112}'`
**EL TOKEN TIENE QUE SER DE USUARIO TIPO OPERATOR**

**Response :  200 - 400 - 404 - 500**

> {
>     "message": "Se obtuvieron los status correctamente.",
>     "status": 200,
>     "statuses": [
>         "PENDING",
>         "CANCELLED",
>         "APPROVED",
>         "PENDING_DOCUMENTATION",
>         "PENDING_DOCUMENTATION_2"
>     ]
> }



### ***CAMBIAR ESTADO A UNA OPERACION***
`"/operations/changeStatus" mthod: POST `
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","operation_id":8, "status":"APPROVED"}'`
**EL TOKEN TIENE QUE SER DE USUARIO TIPO OPERATOR**

**Response :  200 - 400 - 404 - 500**
> {
>     "message": "Se modifico el estado de la operacion correctamente.",
>     "operation": {
>         "amount": 1123.0,
>         "bankAccountId": 1112,
>         "class": "bursapp.Operation",
>         "fundId": 1,
>         "id": 8,
>         "insertDate": "2017-11-06T00:52:40Z",
>         "lastUpdate": "2017-11-07T04:06:13Z",
>         "operatorId": 13,
>         "status": "APPROVED",
>         "type": "SUSCRIPCION",
>         "userId": 13
>     },
>     "status": 200
> }
