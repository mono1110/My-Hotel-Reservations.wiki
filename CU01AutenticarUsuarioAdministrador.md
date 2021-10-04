### Autenticar Usuario Administrador
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Autenticar Usuario Administrador |
| Descripción |Se debe autenticar un usuario administrador con un nombre de usuario y una contraseña de mínimo 8 caracteres, si se autentica con éxito, lo dirige a la pantalla con las opciones del usuario administrador, sino, se debe mostrar en pantalla un mensaje que diga "Verifique los datos de autenticación."|
| Datos entrada| nombre de usuario, contraseña |
| Datos salida| N/A |
| Actor | Usuario Administrador|
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en la pestaña de administrador. ![crearHotel](https://user-images.githubusercontent.com/69616196/135907978-6b840e61-e47f-4414-a44a-2b0bf7f1670c.png)|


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