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
`'{"token":"309A580B-C5CB-4331-9B72-E177DA5EA8BC","fund_id":1,"account_id":1112,"amount":1500.10,"type":"RESCATE"}'`

account_id = numero de la cuenta bancaria con la que se quiere hacer la transaccion (las cuentas que estan dentro de las cuentas Higyrus).

Operation Types: [Link](https://github.com/tomuz/bursapp/blob/develop/grails-app/utils/bursapp/operations/OperationsType.groovy#L7)
**Response :  200 - 400 - 500**
> {
>     "message": "Se creo la operacion correctamente.",
>     "operation_id": 2,
>     "status": 200
> }


