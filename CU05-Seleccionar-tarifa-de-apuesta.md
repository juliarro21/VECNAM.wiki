## Información general

| Campo| Información|
| -----| ---- |
| Autor | Juliana Arandia- 22/09/2022 |
| Nombre | Seleccionar tarifa de apuesta|
| Descripción |El jugador podrá seleccionar la tarifa que esté disponible en el momento que desea apostar, saldrá un listado de tarifas de apuesta y el usuario deberá dar click en registrar tarifa. |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base   | RQ05|
| Precondiciones  | Tener perfil creado, seleccionar evento,tener cargado monedero digital, y cargar listado de tarifas disponibles|
| Postcondiciones | Seleccionar y volver a pantalla que lo invoco|
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)



## Flujo

| Actor | Usuario|
| -----| ---- |
| 1. Seleccionar una de las tarifas disponibles| 2. Mostrar confirmación de selección de tarifa
| 3. Visualizar mensaje " tarifa seleccionada exitosamente"| 4. Registrar tarifa en apuesta y perfil correspondiente" |



## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. No tiene dinero en monedero digital | 1.1.Mensaje en pantalla " no es posible registrar su apuesta por estado de su monedero digital"  |
|  | 1.2. Volver a pantalla principal y seleccionar opción de monedero digital para cargar dinero"|