## Información general

| Campo| Información|
| -----| ---- |
| Autor | Juliana Arandia- 22/09/2022 |
| Nombre | Notificar a usuario|
| Descripción |El administrador deberá notificar al usuario sobre apuestas que registro, si gana, pierde o no tiene saldo en su monedero digital, y  directamente en el panel de notificaciones de eventos |
| Datos salida| N/A |
| Actor | Administrador|
| Requerimiento  base   | RQ07|
| Precondiciones  | Tener listado de apuestas registradas|
| Postcondiciones | Visualizar en panel de notificaciones de eventos|



## Flujo

| Actor | Usuario|
| -----| ---- |
| 1. Revisar panel de notificación de eventos| 2. Mostrara notificaciones disponibles
| 3. Visualizar notificaciones | 4. Mostrara dinero pendiente por retirar si tiene apuestas ganadoras |



## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. No tiene apuestas registradas | 1.1. Panel sin notificaciones registradas |
|  | 1.2. Volver a pantalla principal y seleccionar apuestas|