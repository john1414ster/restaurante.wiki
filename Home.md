## **Instalacion Aplicación Restaurante**

**Requerimientos para despliegue de la aplicacion:**

1 Servidor de aplicaciones Wildfly 8.2   
2 Java 8.   
3 Maven.    
4 Desplegar los componentes compartidos en el drive (https://drive.google.com/drive/u/1/folders/0BzSsqIeRZmtvfk51TTlFV3BSeVBGWUk3VHhHRnduOVBJWU9YX1hyUUhTNVJ2bzNpUHVHa1U) en el repositorio de maven.   

Crear la siguiente estructura en el root del repositorio de maven:

* com/soft
* com/conexia

En el primero descomprimir webutils y genericsdto y en el segundo directorio cdifactory

**Descarga de la aplicación:**

1. Crear un usuario en github.    
2. Asignar permisos en el github para la descarga y modificación del proyecto (https://github.com/john1414ster/restaurante.git)    
3. Instalar git en el equipo que se este realizando el desarrollo.   
4. Por medio del git bash (Ejecutable generado en la instalacion del git) ingresar a un directorio local del equipo donde se desee dejar el codigo de la aplicación.   
5. Ejecutar el comando: git clone https://github.com/john1414ster/restaurante.git Automaticamente solicitara el usuario y clave para descargar el codigo.   
6. Compilar y validar el correcto despliegue de la aplicación.   
7. Validar las siguientes URLs 
 * http://localhost:8080/wap/restaurante-mobile/
 * http://localhost:8080/wap/restaurante/

**Agregar modulo postgresql al Wildfly**

ejecuta ./jboss-cli.sh    
connect    
module add --name=org.postgres --resources=/tmp/postgresql-9.0-801.jdbc4.jar --dependencies=javax.api,javax.transaction.api    

/subsystem=datasources/jdbc-driver=postgres:add(driver-name="postgres",driver-module-name="org.postgres",driver-class-name=org.postgresql.Driver)