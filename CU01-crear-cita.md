## Información general

| Campo| Información|
| -----| ---- |
| Autor | Juliana Arandia- 22/09/2022 |
| Nombre | Ingresar a la aplicación|
| Descripción | Permitir el ingreso al sistema validando nombre de usuario y contraseña |
| Datos entrada| nombre de usuario y contraseña |
| Datos salida| mensaje " autenticación exitosa" |
| Actor | Usuario |
| Requerimiento  base  |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)



## Flujo

| Actor | Usuario|
| -----| ---- |
| 1. Mostrar menú de inicio de sesión |  |2. Registrar los datos de entrada
| 2. Validar que los datos no estén vacíos | 3. Hacer click sobre botón "Iniciar sesión"  |
| | 4. Generar mensaje de autenticación exitosa|  5. Visualizar mensaje de autenticacion exitosa |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos estan erroneos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos incorrectos"|
|  | 3.3. Volver a la pantalla de inicio de sesión|