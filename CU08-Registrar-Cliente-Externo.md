### Registrar Cliente Externo
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Registrar Cliente Externo |
| Descripción |Un cliente externo, puede registrarse, con un nombre de usuario, correo, y contraseña de mínimo 8 caracteres. Al guardar se debe mostrar en pantalla el siguiente mensaje: "Registro Exitoso.".|
| Datos entrada| nombre de usuario, correo, contraseña |
| Datos salida| N/A |
| Actor | Usuario Externo|
| Requerimiento  base  | RQ03|
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón de "Registrarse". ![image](https://user-images.githubusercontent.com/69616196/136103492-d7b0be23-0abe-47b3-a842-c52685422b93.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos.  |
| | 4. Validar que sea una contraseña de mínimo 8 caracteres. |
| | 5. Mostrar un mensaje en pantalla que diga "Registro Exitoso". |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear usuario externo|
| 4. La contraseña no es de 8 caracteres | 4.1.  Mostrar un mensaje que diga "la contraseña no es de mínimo 8 caracteres" |
|  | 4.2. Volver a la pantalla de crear usuario externo|