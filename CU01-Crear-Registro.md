| Campo| Información|
| -----| ---- |
| Nombre | Crear registro  |
| Descripción | Crear un registro de ingreso para moto en caso de entrada y salida lo cual requiere de placa, identificación del conductor, fecha y hora |
| Datos entrada| identificación, hora entrada, fecha y placa |
| Datos salida|  hora de salida  |
| Actor | usuario |
| Autor | Legarda - 28/03/22 |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![PARQUEADERO (2)](https://user-images.githubusercontent.com/99418889/160665296-0b880c1e-82d3-435c-8db9-9e8404f91f41.png)


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la placa sea de tres numeros y tres letras |
| | 5. Validar que la identificación del conductor coincida con la placa a la hora de salida |
| | 6. Validar el tipo de fecha |
| | 7. Generar el mensaje de ingreso de la moto . |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos ingreso moto incompletos "|
|  | 3.3. Volver al inicio a generar registro de ingreso de la moto |
