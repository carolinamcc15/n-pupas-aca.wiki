# Instalación de base de datos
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




# Instalación de servicio Web
1. Modificar el contenido de _Server/src/main/resources/application.properties_ asignando las credenciales para la base de datos.
![](https://github.com/carolinamcc15/n-pupas-aca/raw/develop/Images/spring.png)

2. Dentro de la carpeta _Server/_ ejecutar el comando _mvn spring-boot:run_. 
![](https://github.com/carolinamcc15/n-pupas-aca/raw/develop/Images/maven.png)

# Instalación de cliente web
1. Dentro de la carpeta _ Client/n-pupas/_ ejecutar el comando _npm install._
1. Dentro de la misma carpeta ejecutar el comando_ npm run build._
1. Dentro de la misma carpeta ejecutar el comando _npm start._
1. Puede acceder a la aplicación por medio de un navegador consultando la dirección _http://localhost:3000/._
![](https://github.com/carolinamcc15/n-pupas-aca/raw/develop/Images/console.png)
