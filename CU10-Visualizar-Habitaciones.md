### Visualizar Habitaciones
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Visualizar Habitaciones|
| Descripción |Un usuario externo, deberá seleccionar un hotel, una fecha de llegada y una fecha de salida, para poder visualizar las habitaciones disponibles, posteriormente podrá seleccionar la habitación que desee y darle click en el botón de reservar, que lo llevará a otra ventana|
| Datos entrada| Nombre Hotel, Fecha Llegada, Fecha Salida |
| Datos salida| N/A |
| Actor | Usuario Externo|
| Requerimiento  base  | RQ04|
| Precondiciones  | Lista de hoteles, Lista de habitaciones con la lista de fechas disponibles |
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón de "buscar habitaciones". ![image](https://user-images.githubusercontent.com/69616196/137814695-12191a22-2165-4c1f-8c88-bb5b4c7714d3.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos de hotel, fecha llegada y fecha salida. |  |
| 2. Hacer click sobre botón "Buscar"| 3. Validar que los datos no estén vacíos.  |
| | 4. Buscar las habitaciones disponibles en las fechas. |
| | 5. Mostrar las habitaciones disponibles. |
| 6. Seleccionar una habitación | |
| 7. Hacer click en el botón de "reservar" | |
| |8. Enviar al usuario a otra ventana donde llene los datos necesarios para crear una reserva. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de visualizar habitaciones|
