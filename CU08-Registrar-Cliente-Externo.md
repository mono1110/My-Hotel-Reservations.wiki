### Registrar Cliente Externo
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Registrar Cliente Externo |
| Descripción |Un cliente externo, puede registrarse, con un nombre de usuario, correo, y contraseña de mínimo 8 caracteres, asdasd.|
| Datos entrada| nombre de usuario, contraseña |
| Datos salida| N/A |
| Actor | Usuario Administrador|
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en la pestaña de administrador. ![image](https://user-images.githubusercontent.com/69616196/135929159-9656d88d-0906-4a78-addb-4c039b0c517b.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "Ingresar"| 3. Validar que los datos no estén vacíos.  |
| | 4. Enviar la pantalla con las opciones del usuario administrador. |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de autenticar|
| 4. Los datos para acceder son incorrectos | 4.1.  Mensaje en pantalla "Verifique los datos de autenticación." |