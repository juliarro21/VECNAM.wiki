## Información general

| Campo| Información|
| -----| ---- |
| Autor | Juliana Arandia- 22/09/2022 |
| Nombre | Inscribir apuestas|
| Descripción | El jugador podrá seleccionar mediante un botón de registro el evento deportivo por el que desea iniciar apuesta, allí se le pedirá  nombre completo y seleccionar la opción de inscribir y este le botara un mensaje donde confirme el registro de la apuesta. |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base   | RQ04|
| Precondiciones  | Haber creado anteriormente un perfil en la aplicación, autenticarse, ver tablero de apuestas,seleccionar la que desee y tener cargado monedero digital|
| Postcondiciones | Después de seleccionar la apuesta que desea inscribir, saldrá un mensaje que le pedirá confirmar la selección " esta seguro de registrarla" y luego indicara que ok y esta se registrar automáticamente |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)



## Flujo

| Actor | Usuario|
| -----| ---- |
| 1. Visualizar tablero apuestas|  |2. Mostrar eventos deportivos disponibles para inscribir apuestas
| 3. Seleccionar evento futbolístico| 4. Validar que la apuesta se inscriba antes de que inicie el evento futbolístico y que tenga saldo en monedero digital" |
| 5. Dar click en botón de registrar apuesta| 6. Mostrar mensaje donde se pida confirmación de inscripción por medio de un "ok"  |
| 7. Verificar mensaje de confirmación de registro de la apuesta y seleccionarlo | 8. Registrar apuesta en perfil  |



## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. No tiene dinero en monedero digital | 1.1.Mensaje en pantalla " no es posible registrar su apuesta por estado de su monedero digital"  |
|  | 1.2. Volver a pantalla principal y seleccionar opción de monedero digital para cargar dinero"|
