# Instalar el comando

Lo primero que tenemos que hacer el instalar.
```
 sudo apt-get install mysql-server
```
> Te aparece la opción, para poner contraseña mysql.

Ahora configuramos la B.D.
```
sudo mysql_install_db
```

Confugurar la seguridad mysql

```
sudo mysql_secure_installation
```
# Configurar el acceso remoto:

## Activar el puerto 3306

Para lo cual simplemente tenemos que poner en el fichero de configuración **/etc/mysql/mysql.conf.d/mysqld.cnf**
la siguiente parametrización
```
bind-address = 0.0.0.0;
```
## Darle permisos a los usuarios

Para poder acceder desde fuera tenemos que darle permisos, para que pueda acceder desde fuera con el siguiente comando.
``` sql
GRANT ALL ON *.* TO 'oposiciones'@'%' IDENTIFIED BY '***' WITH GRANT OPTION;
FLUSH PRIVILEGES; 
```
> Con este comando le damos los permisos para poder trabajar.

> Si no ha dada ningun problema ya podremos remotamente a nuestra B.D. si la queremos tener en otro sitio la B.D.

# Instalar en windows (Cliente)

http://dev.mysql.com/downloads/file/?id=463707

## Crear la B.D.

### Crear la B.D.

``` sql
CREATE DATABASE oposiciones;
```

### Le indicamos que esta sera la B.D.
``` sql
use oposiciones;
```

# Entrar en el cliente

Vamos a ver como entrar en el cliente
```
mysql -u root -p
```
> Nos pedira la contraseña y podremos actualizar la contraseña.

# Comando del servidor

## Status

```
sudo service mysql status
```
## Parar
```
sudo service mysql stop
```
## Arrancar
```
sudo service muysql start
```

# Crear un usuario en ubuntu

```
CREATE USER 'oposiciones'@'localhost'
  IDENTIFIED BY 'new_password'
```

# Configurar Mysql en (Spring-boot)

## Configuración

poner las dependencias ()
build.gradle
``` grooby
    compile 'org.springframework.boot:spring-boot-starter-data-jpa'
    compile 'mysql:mysql-connector-java:5.1.39'
```

## Configuración (yml)
```yml
spring:
  datasource:
    url: jdbc:mysql://192.168.1.37:3306/oposiciones?useSSL=false
    username: oposiciones
    password: ***
    driver-class-name: com.mysql.jdbc.Driver
  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL5Dialect
        show_sql: true
        hbm2ddl:
          auto: create
```