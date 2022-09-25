## Información general

| Campo| Información|
| -----| ---- |
| Autor | Juliana Arandia- 22/09/2022 |
| Nombre | Ingresar a la aplicación|
| Descripción | Permitir el ingreso al sistema validando nombre de usuario y contraseña, y debe salir un mensaje que diga "autenticación exitosa |
| Datos entrada| nombre de usuario y contraseña |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base   | RQ01|
| Precondiciones  | Haber creado anteriormente un perfil en la aplicación|
| Postcondiciones | Esperar que cargue la autenticación, para posteriormente entrar al perfil |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)



## Flujo

| Actor | Usuario|
| -----| ---- |
| 1. Mostrar menú de inicio de sesión |  |2. Registrar los datos de entrada
| 2. Validar que los datos no estén vacíos | 3. Hacer click sobre botón "Iniciar sesión"  |
| 4. Generar mensaje de autenticación exitosa | 5. Visualizar mensaje de autenticación exitosa  |



## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos estan erroneos | 1.1. No almaceno  |
|  | 1.2. Mensaje en pantalla "Datos incorrectos"|
|  | 1.3. Volver a la pantalla de inicio de sesión|