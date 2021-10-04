### Crear Habitación
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Crear Habitación|
| Descripción | Un usuario administrador autenticado, podrá crear una habitación , seleccionando el hotel a la cuál pertenece, el número de habitación, la capacidad máxima, el precio, y una imagen de la habitación. Al guardar se debe mostrar en pantalla el siguiente mensaje: "Creación Exitosa."|
| Datos entrada| nombre hotel, número de habitación, capacidad máxima, precio, imagen en formato jpg|
| Datos salida| N/A  |
| Actor | Usuario Administrador|
| Requerimiento  base  | RQ02|
| Precondiciones  | Usuario Administrador Autenticado - Cargar la lista de hoteles  |
| Postcondiciones | Regresar a la pantalla que lo invocó |
| Mockup| Se llega haciendo click en el botón registrar habitación. ![image](https://user-images.githubusercontent.com/69616196/135931474-b15af350-209f-4b9f-a611-f70311673050.png)|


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