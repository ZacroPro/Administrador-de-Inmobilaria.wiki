### Almacenar un destino de viaje
## Identificación


| Campo| Información|
| -----| ---- |
| Autor | ZacroPro - 28/03/2022 |
| Nombre | Administrar venta de apartamentos |
| Descripción | Registrar la venta de un apartamento con los datos de nombre y numero de identificación del comprador, saldo y valor pagado ($150, $180, $200 ) |
| Datos entrada| nombre completo, identificación , saldo , valor pagado |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/101824564/160973827-8d60017f-256d-4c3d-b81e-6b182224e2f3.png)|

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
