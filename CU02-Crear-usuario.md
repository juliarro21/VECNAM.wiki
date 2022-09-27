## Información general

| Campo| Información|
| -----| ---- |
| Autor | Juliana Arandia- 22/09/2022 |
| Nombre | Crear usuario|
| Descripción | Registrar el usuario con su información básica: nombre completo, cedula, fecha de nacimiento, dirección, sexo, usuario, contraseña, debe ser mayor de edad y adicionalmente saldrá un mensaje que diga " creación de usuario exitosa". |
| Datos entrada| nombre completo, cedula, fecha de nacimiento, dirección, sexo, nombre de usuario, contraseña. |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base   | RQ02|
| Precondiciones  | Ser mayor de edad para crear el perfil|
| Postcondiciones | Iniciar sesión luego de crear el perfil |




## Flujo

| Actor | Usuario|
| -----| ---- |
| 1. Registrar los datos necesarios para creación de perfil en la aplicación| 2. Validar que sea mayor de edad |
| 3. Hacer click sobre botón "Registrarme | 4. Validar que los datos no estén vacíos  |
| 5. Visualizar mensaje de creación de perfil exitosa | 6. Persistir la información y devolver mensaje de creación exitosa   |



## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. La contraseña no coincide | 1.1.Mensaje en pantalla " datos de contraseña no coinciden, volver a intentar"  |
|  | 1.2. Volver a pantalla para ingresar datos nuevamente"|
