# DAW-Despliegue-App-Web-Docker-Docker-WordPress-Bitnami

## Autor
### Samuel Renna
### 2º DAW – IES Celia Viñas
## Profesor: José Sánchez
### Módulo: Despliegue de Aplicaciones Web

## 1. Creación de la máquina virtual en AWS

Para el despliegue de la infraestructura, se ha aprovisionado una instancia 
en Amazon EC2 configurada para soportar los contenedores necesarios:

* **Nombre de la instancia:** `practica-wordpress`
* **Tipo de instancia:** `t2.medium`
* **Par de claves:** `vokey`
* **Almacenamiento (EBS):** 40 GB
* **Reglas del Grupo de Seguridad:**
  * SSH (Puerto 22): Permitido para la administración remota.
  * HTTP (Puerto 80): Permitido para el tráfico web estándar.
  * HTTPS (Puerto 443): Permitido para el tráfico web seguro desde Internet.

> ⚠️ El puerto 8080 de phpMyAdmin no se expone públicamente por motivos 
> de seguridad. Solo es accesible desde la red interna o mediante túnel SSH.

![Configuración de la instancia EC2 en AWS](img/aws-instancia.png)

Se ha asignado una **IP elástica** a la instancia para garantizar que la 
dirección IP pública no cambie al reiniciar la instancia.

![IP elástica asociada a la instancia](img/aws-ip-elastica.png)

Se ha actualizado el dominio `papelonconlimon.ddns.net` en No-IP para que 
apunte a la IP elástica de la nueva instancia.

![Dominio actualizado en No-IP](img/dominiNoIp.png)

## 2. Instalación de Docker

Nos conectamos a la instancia mediante SSH desde Visual Studio Code.

![Conexión SSH desde Visual Studio Code](img/coneccionSShVisual.png)

Utilizamos el **script oficial de Docker** para instalar la última versión 
estable desde los repositorios oficiales.

El script `scripts/install_docker.sh` realiza automáticamente los siguientes pasos:
- Instala los paquetes necesarios
- Añade la clave GPG oficial de Docker
- Añade el repositorio oficial de Docker
- Instala Docker CE y Docker Compose plugin
- Añade el usuario al grupo docker
- Habilita e inicia el servicio Docker

Le damos permisos de ejecución y lo ejecutamos:
```bash
chmod +x scripts/install_docker.sh
sudo ./scripts/install_docker.sh
```

![Ejecución del script de instalación de Docker](img/install_dockerUbuntu.png)

Verificamos las versiones instaladas:
```bash
docker --version        # Docker version 29.2.1
docker compose version  # Docker Compose version v5.0.2
```

![Versiones de Docker y Docker Compose instaladas](img/docker-version.png)

## 3. Configuración de variables de entorno

Creamos el archivo `.env` en la raíz del proyecto y añadimos `.env` 
al `.gitignore` para proteger las credenciales:
```bash
mv scripts/.env .env
echo ".env" >> .gitignore
```

![Creación del .gitignore](img/gitignore.png)

El archivo `.env` contiene:
```dotenv
# Base de datos MySQL
MYSQL_ROOT_PASSWORD=root_super_seguro
MYSQL_DATABASE=bitnami_wordpress
MYSQL_USER=bn_wordpress
MYSQL_PASSWORD=bitnami_password

# Configuración de WordPress
WORDPRESS_DATABASE_HOST=mysql
WORDPRESS_BLOG_NAME=Mi Blog de WordPress
WORDPRESS_USERNAME=admin
WORDPRESS_PASSWORD=admin_password
WORDPRESS_EMAIL=admin@mail.es

# Dominio
WORDPRESS_DOMAIN=papelonconlimon.ddns.net
```

> ⚠️ El archivo `.env` nunca debe subirse a GitHub ya que contiene
> información sensible como contraseñas.

## 4. Creación del archivo docker-compose.yml

Creamos el archivo `docker-compose.yml` con las siguientes configuraciones:

* **Imágenes utilizadas:** `bitnami/wordpress:latest`, `mysql:9.1`, 
`phpmyadmin:5.2.1` y `steveltn/https-portal:1`.

* **Redes (Networks):** Se han creado dos redes aisladas:
  * `frontend-network`: Para WordPress, phpMyAdmin y el proxy HTTPS.
  * `backend-network`: Exclusiva para MySQL, sin exponer puertos al host.

* **Healthchecks y Dependencias:** Se ha configurado un `healthcheck` 
en MySQL y `condition: service_healthy` en WordPress para garantizar 
que solo arranque cuando la base de datos esté lista.

* **Políticas de reinicio:** `restart: always` en todos los servicios 
para garantizar alta disponibilidad.

* **Seguridad MySQL:** `security_opt: - seccomp:unconfined` para evitar 
el error `mbind: Operation not permitted` en MySQL 9.1.

* **HTTPS con Let's Encrypt:** `https-portal` genera automáticamente 
un certificado SSL mediante Let's Encrypt para `papelonconlimon.ddns.net`.

## 5. Despliegue de los contenedores

Levantamos todos los servicios:
```bash
docker compose up -d
```

Docker Compose realizó automáticamente los siguientes pasos:
1. Descargó las imágenes de Docker Hub.
2. Creó las redes `frontend-network` y `backend-network`.
3. Creó los volúmenes persistentes.
4. Arrancó MySQL y esperó a que pasara el healthcheck.
5. Una vez MySQL estaba listo, arrancó WordPress, phpMyAdmin y https-portal.

![Contenedores levantados correctamente](img/docker-compose-up.png)

Verificamos que todos los contenedores están corriendo:
```bash
docker ps
```

El resultado confirma que:
- `mysql` está en estado `healthy` y no expone puertos al host.
- `wordpress` corre internamente accesible solo a través de `https-portal`.
- `phpmyadmin` es accesible en el puerto `8080`.
- `https-portal` escucha en los puertos `80` y `443`.

![Estado de los contenedores](img/docker-ps.png)

## 6. Acceso y verificación del sitio web

Accedemos al dominio desde el navegador:
```
https://papelonconlimon.ddns.net
```

El servicio `https-portal` generó automáticamente un certificado SSL 
válido mediante **Let's Encrypt**, emitido el 20 de febrero de 2026 
con vencimiento el 21 de mayo de 2026.

![WordPress funcionando con HTTPS](img/wordpress-web.png)

![Certificado SSL emitido por Let's Encrypt](img/ssl-certificado.png)

---

**URL del repositorio:** https://github.com/samuelrenna/DAW-Despliegue-App-Web-Docker-Docker-WordPress-Bitnami

**URL del sitio web con HTTPS:** https://papelonconlimon.ddns.net