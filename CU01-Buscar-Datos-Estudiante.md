## Identificacion

| Campo| Información|
| -----| ---- |
| Autor | Nicol Gómez - 29/03/2022 |
| Nombre |Buscar datos de estudiante|
| Descripción | Crea una nota final con 4 notas (primera: 25%, la segunda: 35%,la tercera: 15% y la cuarta: 25%),la materia y los datos del estudiante (código y nombre). |
| Datos entrada| Código del estudiante (Obligatorio), nombre del estudiante (Obligatorio),Materia (Obligatorio) y las 4 notas (Obligatorio). |
| Datos salida| Nota final |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/101824177/170748987-389f138a-56bb-4391-9af4-212bf7c4a196.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer clic sobre botón "Consultar"| 3. Validar que los datos no estén vacíos  |
| | 4. Si el código corresponde algún estudiante|
| | 5. Mostrar tabla con el siguiente contenido: Nombre del estudiante, código, materia, nota final |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. Mensaje en pantalla "Datos vacíos". |
|  | 3.2 Volver a la pantalla de inicio.|
| 4. El código registrado no coincide | 4.1. Ingreso erroneo  |
|  | 5.3. Volver a la pantalla de consultar codigo|


