| Campo| Información|
| -----| ---- |
| Autor | Legarda - 28/03/22 |
| Nombre | Registrar salida |
| Descripción | Registro de salida utilizando la placa y la identificación para dar salida a la moto, en este se toma en cuenta la salida del vehiculo y nuevamente suma el espacio que ocupaba la misma el la capacidad disponible del parqueadero de motos. |
| Datos entrada| identificación, hora entrada, fecha y placa |
| Datos salida|  N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar salida |  |
| 2. Hacer clic sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la placa sea de tres números y tres letras |
| | 5. Validar que la identificación del conductor coincida con la placa a la hora de salida |
| | 6. Validar el tipo de fecha |
| | 7. Generar el mensaje de ingreso de la moto . |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos ingreso moto incompletos "|
|  | 3.3. Volver al inicio a generar registro de ingreso de la moto |
