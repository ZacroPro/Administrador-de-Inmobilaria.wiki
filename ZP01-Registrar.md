### Almacenar un destino de viaje
## Identificación


| Campo| Información|
| -----| ---- |
| Autor | Grimaldo - 28/03/2022 |
| Nombre | Administrar venta de apartamentos |
| Descripción | Registrar la venta de un apartamento con los datos de nombre y numero de identificación del comprador, saldo y valor pagado ($150, $180, $200 ) |
| Datos entrada| Nombre Completo, No Identificación , saldo , Valor Pagado |
| Datos salida| "Usuario Registrado" |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/101824564/161652870-5844dd58-d4a8-4b14-836a-a67abc03e8b2.png)|
| Autor | Grimaldo - 28/03/2022 |


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que el valor a pagar este concorde con algún tipo de Apto. |
| | 5. Validar que la compra este registrada |
| | 6. Validar que hay un Apto en uso y no se debe de poder vender |
| | 7. Generar el mensaje de compra exitosa. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de compra|
