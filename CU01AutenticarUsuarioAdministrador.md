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