### Crear Hotel
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Crear Hotel |
| Descripción | Un usuario administrador autenticado, podrá crear un hotel, con el nombre del hotel, 
dirección, teléfono y número de habitaciones  |
| Datos entrada| nombre hotel, dirección, teléfono, número de habitaciones |
| Datos salida| Mensaje en pantalla que muestre "Creación Exitosa."  |
| Actor | Usuario Administrador|
| Requerimiento  base  | RQ01|
| Precondiciones  | Usuario Administrador Autenticado |
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón registrar Hotel. ![Demo (1)](https://user-images.githubusercontent.com/54365595/115477272-32770b80-a209-11eb-8186-ea46ac5a2655.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que las fechas sean mayores a hoy|
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|