Instalación de base de datos
Con el objetivo de tener persistencia de datos en nuestra aplicación se debe contar con una base de datos. Para el caso, se utilizará PostgreSQL como gestor de base de datos.

1. Ejecutar PgAdmin e ingresar credenciales de usuario.
2. Dar clic en Servers -> PostgreSQL 14 -> Databases.
3. Clic derecho en y luego clic en create -> database.
4. Dentro del campo escribir el nombre de la base de datos como npupas.
5. clic derecho sobre npupas y luego clic en query tool.
6. En el campo de texto de Query Editor pegar todo el contenido de [DDL.sql] sustituyendo cualquier contenido existente.
7. Presionar F5 para ejecutar el contenido de Query Editor.
8. Repetir los pasos 6 y 7 con [DML.sql]

![](https://github.com/carolinamcc15/n-pupas-aca/raw/develop/Images/pgadmin.png)


Ejemplo de PgAdmin 4

Instalación de servicio Web
Modificar el contenido de Server/src/main/resources/application.properties asignando las credenciales para la base de datos. Credenciales a modificar
Dentro de la carpeta Server/ ejecutar el comando mvn spring-boot:run. Ejemplo de ejecución con Maven
Instalación de cliente web
Dentro de la carpeta  Client/n-pupas/ ejecutar el comando npm install.
Dentro de la misma carpeta ejecutar el comando npm run build.
Dentro de la misma carpeta ejecutar el comando npm start.
Puede acceder a la aplicación por medio de un navegador consultando la dirección http://localhost:3000/.
Ejemplo de ejecución en terminal