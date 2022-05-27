## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Nicol Gómez - 29/03/2022 |
| Nombre | Estudiante Registrado |
| Descripción | Al ingresar el código de un estudiante ya registrado, aparecerán los datos del estudiante, Código del estudiante, nombre del estudiante, la materia, las 4 notas y la nota final. |
| Datos entrada| Código del estudiante |
| Datos salida| Datos del estudiante (Nombre del estudiante, Código del estudiante, materia, las cuatro notas y la nota final. |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/101824177/170755371-a53c41ce-255a-468c-8b6f-afa10cc1ac47.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer clic sobre botón "genera nota"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar calificación 1 este en el rango|
| | 5. Validar calificación 2 este en el rango|
| | 6. Validar calificación 3 este en el rango|
| | 7. Validar calificación 1 este en el rango|
| | 8. genera nota final|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de generar nota final|
| 4. Calificación 1 no esta en el rango | 4.1. Ingreso erroneo de la nota  |
|  | 4.2. Mensaje en pantalla "Calificacion 1 no valida"|
|  | 4.3. Volver a la pantalla de generar nota final|
| 5. Calificación 2 no esta en el rango | 5.1. Ingreso erroneo de la nota  |
|  | 5.2. Mensaje en pantalla "Calificacion 2 no valida"|
|  | 5.3. Volver a la pantalla de generar nota final|
| 6. Calificación 3 no esta en el rango | 6.1. Ingreso erroneo de la nota  |
|  | 6.2. Mensaje en pantalla "Calificacion 3 no valida"|
|  | 6.3. Volver a la pantalla de generar nota final|
| 7. Calificación 4 no esta en el rango | 7.1. Ingreso erroneo de la nota  |
|  | 7.2. Mensaje en pantalla "Calificacion 4 no valida"|
|  | 7.3. Volver a la pantalla de generar nota final|


