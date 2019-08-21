# Web Full Stack

## 1. Motivación del proyecto.
La migración desde los servicios clásicos y la escasa flexibilidad de migración desde una versión mayor de código a otra me lleva a intentar hacer que los hostings sean igual de flexibles e independientes del host en el que se ejecutan como si fueran máquinas virtuales. Docker y su tecnología nos permite esta ya que podemos actualizar el software sin tener que modificar el sistema operativo del nodo en el que se está ejecutando en container. Solo tenemos que dar de baja el container con la versión descartada y levantar el container de la nueva versión con el código compartido entre los dos.

# 2. Tecnologías.
Todo está basado en containers de modo que ejecutaremos:

1. solo container con Traefik el cual detectará automáticamente si el container de cacheado está caido / levantado y cuantas instanacias de cada uno hay para crear los enrutados dinámicamente, 

2. un cacheador web, Varnish, parametrizado de forma automática mediante scripts para servir el contenido html mediante GET, y todo aquel contenido específico de cada proyecto (Prestashop, Wordpress,WooComerce) en el que se descomponga el proyecto. 

3. un servicio Apache con Php en las diferentes versiones de este proyecto además de las librerias OpenSSL. 

Se deja fuera de este stack de servicios las bases de datos ya que entendemos que este servicio tiene que estar en nodos diferentes para facilitar el mantenimiento de los datos, copia de seguridad y restauración de los mismos. En caso de ser necesario por cuestiones de versionado del backend de datos podriamos introducir este servicio en el stack anterior.

## 3. Planning.
Estableceremos un docker compose basado en un solo nodo, posteriormente usaremos otras tecnologiás de gestión de container como docker swarm o kubernetes, u otras existentes.

### 3.1. Apache +  Php + Modulos base
El primer hito a conseguir es construir el Dockerfile de Apache+Php+OpenSSL en sus diferentes versiones y con los módulos necesarios para que se pueda ejecutar una versión base de Wordpress, de forma que monte por separado los archivos de configuración de:

 a. Apache y .htaccess

 b. Php (Php.ini)

 c. el código de la aplicación Wordpress.

### 3.2. Apache + Php versiones
El segundo hito a conseguir es construir el Dockerfile de Apache+Php+OpenSSL para cada ultima versión actualmente publicada de Php.

### 3.3 Apache + Php + OpenSSL (versiones)
El tercer hito a conseguir es construir el Dockerfile de Apache+Php+OpenSSL para cada versión publicada, desde la presente a las futuras, de OpenSSL actualizando la imagen, siendo solo necesario para el container de la versión anterior y ejecutar la nueva.

### 3.4. Varnish
El cuarto hito es integrar Varnish con el docker anterior, de forma parametrizada para que podamos acelerar la descarga del contenido html pedido por métodos GET y que no impliquen la iteración con el usuario, y en el caso específico de Wordpress hacerlo adaptado al core de la aplicación. 

### 3.5 Traefik
Este container no estará dentro del stack de servicios descrito anteriormente pero contendrá la lógica necesaria para:

  a. redirigir por cada dominio dado de alta desde http a https,

  b. usar los certificados SSL de letsencrypt

  c. detectar los diferentes backend de Varnish y crear las rutas adecuadas
