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
# Instalar en windows (Cliente)

http://dev.mysql.com/downloads/file/?id=463707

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