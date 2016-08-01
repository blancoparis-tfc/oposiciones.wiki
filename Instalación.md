Vamos a ver como instalar, el cliente.
# Herramientas

Como instalar las herramietnas en ubuntu.

## nodejs

En este caso vamos a instalar nodejs 6

```sh
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get update
sudo apt-get install nodejs
sudo apt-get install build-essential
```

> En mi instalación en una versión virgen de ubuntu, tenia que instalar el comando curl, que no suele venir en los manuales estandar.

## git

La aplicación para descargar los fuentes
```
sudo apt-get update 
sudo apt-get install git-core
```

# Instalar la aplicación

Instalar una aplicación.

## Descargar la aplicación.

Es descargar una aplicación de nuestro proyecto.

```
git clone https://github.com/blancoparis-tfc/oposiciones.git
```

## Instalar la aplicación.

Una vez descargada la aplicación acedemos al directorio (oposiciones/cliente) y instalamos los paquetes de npm.

```
sudo npm install
sudo npm install -g angular-cli
```

## Arrancar la aplicación

Aqui simplemente vamos a utilizar la herramienta angularCli.
```
ng server
```