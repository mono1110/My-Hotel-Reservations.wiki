### Visualizar Reservas
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Cristian - 02/10/2021 |
| Nombre | Visualizar Reservas|
| Descripción | Un Usuario Externo, puede visualizar las reservas que ha realizado|
| Datos entrada| N/A|
| Datos salida| N/A  |
| Actor | Usuario Externo|
| Requerimiento  base  | RQ06|
| Precondiciones  | Listado de las reservas del usuario  |
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón "Ver Reservas". ![image](https://user-images.githubusercontent.com/69616196/137817857-cb0d609d-cbb5-4dec-9a21-4e6e41c424ed.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Observa las reservas que ha realizado |  |
| 2. Hacer click sobre el ícono de "Editar"| 3. Enviar a la pantalla de editar reserva |
| 4. Hacer click sobre el ícono de "Eliminar" | 5. Enviar a la pantalla de eliminar reserva |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. No hay reservas | 3.1. Muestra la lista vacía  |
