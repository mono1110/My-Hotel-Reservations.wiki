### Crear Hotel
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Crear Hotel |
| Descripción | Un usuario administrador autenticado, podrá crear un hotel, con el nombre del hotel, dirección, teléfono y número de habitaciones. Al guardar se debe mostrar en pantalla el siguiente mensaje: "Creación Exitosa."|
| Datos entrada| nombre hotel, dirección, teléfono, número de habitaciones |
| Datos salida| N/A  |
| Actor | Usuario Administrador|
| Requerimiento  base  | RQ01|
| Precondiciones  | Usuario Administrador Autenticado |
| Postcondiciones | Regresar a la pantalla que lo invocó |
| Mockup| Se llega haciendo click en el botón registrar Hotel. ![crearHotel](https://user-images.githubusercontent.com/69616196/135907978-6b840e61-e47f-4414-a44a-2b0bf7f1670c.png)|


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