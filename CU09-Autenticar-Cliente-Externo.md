### Autenticar Usuario Externo
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Autenticar Usuario Externo|
| Descripción |Se debe autenticar un usuario externo con un nombre de usuario y una contraseña de mínimo 8 caracteres, si se autentica con éxito, lo dirige a la pantalla con las opciones del usuario externo, sino, se debe mostrar en pantalla un mensaje que diga "Verifique los datos de autenticación."|
| Datos entrada| nombre de usuario, contraseña |
| Datos salida| N/A |
| Actor | Usuario Externo|
| Requerimiento  base  | RQ04|
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón de "ingresar". ![image](https://user-images.githubusercontent.com/69616196/136104589-090d1000-4298-44ba-9dd9-497392234fb6.png)|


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