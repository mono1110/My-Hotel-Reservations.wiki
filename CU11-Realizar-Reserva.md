### Realizar Reserva
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Realizar Reserva|
| Descripción | Un usuario externo, deberá llenar los datos de Nombre, Cédula, Forma de pago, y número de personas para poder realizar la reserva. Al guardar deberá aparecer un mensaje en pantalla que diga "Guardado con éxito". |
| Datos entrada| Nombre, Cédula, Forma de Pago, Número de personas|
| Datos salida| N/A  |
| Actor | Usuario Externo|
| Requerimiento  base  | RQ05|
| Precondiciones  | Fecha Llegada, Fecha Salida, Fecha Actual, Nombre Hotel, Nombre Habitación |
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón "Reservar". ![image](https://user-images.githubusercontent.com/69616196/137817169-0ac2019d-361e-45eb-a2d6-3458e5376ccb.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Persistir la información, y devolver mensaje de éxito |
| | 5. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|