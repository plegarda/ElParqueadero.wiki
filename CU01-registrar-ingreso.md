| Campo| Información|
| -----| ---- |
| Autor | Legarda - 28/03/22 |
| Nombre | Generar registro ingreso  |
| Descripción | Crear un registro de ingreso para moto lo cual requiere de placa, identificación del conductor, fecha y hora esto para guardar en el sistema los datos específicos de entrada de la moto lo cual también generara menor cupo en los espacios restantes del parqueadero. |
| Datos entrada| identificación, hora entrada, fecha y placa |
| Datos salida|  "Ingreso exitoso" |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![Anotación 2022-04-19 115632](https://user-images.githubusercontent.com/99418889/164056209-d7fe64f4-edc5-460b-8e0a-74aa7fa34e64.png)


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos ingreso |  |
| 2. Hacer clic sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la placa sea de tres números y tres letras |
| | 5. Generar el mensaje de ingreso de la moto . |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos ingreso moto incompletos "|
|  | 3.3. Volver al inicio a generar registro de ingreso de la moto |
