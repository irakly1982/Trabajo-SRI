# Trabajo-SRI
### 1. Instalación del servidor web Apache


Se instala el paquete `apache2` y se comprueba que el servicio quede activo y habilitado al arranque:

```bash
sudo apt update
sudo apt install -y apache2
sudo systemctl status apache2 --no-pager
sudo systemctl enable apache2
```
<img width="603" height="455" alt="imagen" src="https://github.com/user-attachments/assets/35a33a9a-3c09-42a6-9923-5f819ff392f1" />

### 2. Dominios locales en `/etc/hosts`

Se asocian `centro.intranet` y `departamentos.centro.intranet` a la dirección IP de la máquina virtual:

```text
10.4.0.23  centro.intranet departamentos.centro.intranet
```
<img width="602" height="455" alt="imagen" src="https://github.com/user-attachments/assets/1e576e18-2149-4b1c-941c-f15854a281e9" />


### 3. VirtualHosts de Apache para `centro.intranet` y `departamentos.centro.intranet`

Se crean los directorios `/var/www/wordpress` y `/var/www/departamentos` y se configuran los dos VirtualHosts:

```apache
<VirtualHost *:80>
    ServerName centro.intranet
    DocumentRoot /var/www/wordpress

    <Directory /var/www/wordpress>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/centro.intranet_error.log
    CustomLog ${APACHE_LOG_DIR}/centro.intranet_access.log combined
</VirtualHost>

```
<img width="629" height="474" alt="imagen" src="https://github.com/user-attachments/assets/655c3d0c-d80c-46b3-a1ab-1b50dda9e396" />
<img width="636" height="476" alt="imagen" src="https://github.com/user-attachments/assets/f36544df-2553-4cb9-9f63-66a57e1b47a4" />

### 4. Módulos para ejecutar PHP y acceso a MySQL/MariaDB

Se instalan PHP, el módulo de Apache para ejecutar scripts PHP, la extensión `php-mysql` y el servidor de base de datos MariaDB:

```bash
sudo apt update
sudo apt install -y php libapache2-mod-php php-mysql mariadb-server

php -v
sudo a2enmod rewrite
apache2ctl -M | grep -E "php|rewrite"
sudo systemctl status mariadb --no-pager

sudo mariadb -e "
CREATE DATABASE wordpress_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'PasswordSegura123!';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
"
```

<img width="628" height="284" alt="imagen" src="https://github.com/user-attachments/assets/19e6791e-1b8b-4c78-8fc1-3b736e57cec2" />
<img width="614" height="98" alt="imagen" src="https://github.com/user-attachments/assets/4f9c22f9-320d-47c6-a9c9-f9ecdef81db1" />


### 5. Instalación y configuración de WordPress (`centro.intranet`)

Se instalan las extensiones de PHP recomendadas para WordPress, se descarga el paquete oficial y se copia en `/var/www/wordpress`:

```bash
sudo apt update
sudo apt install -y curl unzip php-curl php-gd php-mbstring php-xml php-zip
sudo systemctl reload apache2

sudo rm -f /var/www/wordpress/index.html
cd /tmp
curl -O [https://wordpress.org/latest.tar.gz](https://wordpress.org/latest.tar.gz)
tar -xzf latest.tar.gz
sudo cp -r wordpress/* /var/www/wordpress/
rm -rf /tmp/wordpress /tmp/latest.tar.gz

Se configuran los permisos de propiedad para www-data y se genera wp-config.php con los datos de la base de datos:
sudo chown -R www-data:www-data /var/www/wordpress
sudo find /var/www/wordpress -type d -exec chmod 755 {} \;
sudo find /var/www/wordpress -type f -exec chmod 644 {} \;

cd /var/www/wordpress
sudo -u www-data cp wp-config-sample.php wp-config.php
sudo sed -i "s/database_name_here/wordpress_db/" wp-config.php
sudo sed -i "s/username_here/wp_user/" wp-config.php
sudo sed -i "s/password_here/PasswordSegura123!/" wp-config.php

sudo apache2ctl configtest
sudo systemctl reload apache2
```
<img width="920" height="731" alt="imagen" src="https://github.com/user-attachments/assets/62445638-d0cb-475c-b581-921151b3c1a1" />


### 6. Activación del módulo `wsgi` para aplicaciones Python

Se instala el módulo WSGI para Python 3 y se habilita en Apache para permitir ejecutar aplicaciones Python mediante el protocolo WSGI:

```bash
sudo apt update
sudo apt install -y libapache2-mod-wsgi-py3
sudo a2enmod wsgi
apache2ctl -M | grep wsgi
sudo apache2ctl configtest
sudo systemctl reload apache2
```

<img width="627" height="198" alt="imagen" src="https://github.com/user-attachments/assets/51d19a9c-cd83-4b78-af7a-887992308ac0" />


### 7. Creación y despliegue de aplicación Python (`departamentos.centro.intranet`)

Se crea la aplicación WSGI en `/var/www/departamentos/app.py`:

```python
def application(environ, start_response):
    status = '200 OK'
    html = """<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Departamentos - centro.intranet</title>
</head>
<body>
    <h1>Aplicación de Departamentos (Python + WSGI)</h1>
    <p>El servidor Apache está ejecutando correctamente esta aplicación en <strong>departamentos.centro.intranet</strong>.</p>
    <ul>
        <li>Departamento de Informática</li>
        <li>Departamento de Administración</li>
        <li>Departamento de Idiomas</li>
    </ul>
</body>
</html>
""".encode('utf-8')

    headers = [
        ('Content-Type', 'text/html; charset=utf-8'),
        ('Content-Length', str(len(html))),
    ]
    start_response(status, headers)
    return [html]

Se asignan permisos y se configura el VirtualHost /etc/apache2/sites-available/departamentos.centro.intranet.conf con WSGIDaemonProcess y WSGIScriptAlias:


<VirtualHost *:80>
    ServerName departamentos.centro.intranet

    WSGIDaemonProcess departamentos_app user=www-data group=www-data threads=5
    WSGIProcessGroup departamentos_app
    WSGIScriptAlias / /var/www/departamentos/app.py

    <Directory /var/www/departamentos>
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/departamentos.centro.intranet_error.log
    CustomLog ${APACHE_LOG_DIR}/departamentos.centro.intranet_access.log combined
</VirtualHost>

```

<img width="998" height="741" alt="imagen" src="https://github.com/user-attachments/assets/00a9aef2-afd1-48aa-a90f-6d0c86fbd04c" />

### 8. Autenticación en la aplicación Python (`departamentos.centro.intranet`)

Se crea el archivo de usuarios con `htpasswd` y se restringen los permisos de lectura:

```bash
sudo htpasswd -c /etc/apache2/.htpasswd_departamentos profesor_dptos
sudo chown root:www-data /etc/apache2/.htpasswd_departamentos
sudo chmod 640 /etc/apache2/.htpasswd_departamentos

Se añade la directiva <Location /> con AuthType Basic en /etc/apache2/sites-available/departamentos.centro.intranet.conf:

<VirtualHost *:80>
    ServerName departamentos.centro.intranet

    WSGIDaemonProcess departamentos_app user=www-data group=www-data threads=5
    WSGIProcessGroup departamentos_app
    WSGIScriptAlias / /var/www/departamentos/app.py

    <Directory /var/www/departamentos>
        Require all granted
    </Directory>

    <Location/>
        AuthType Basic
        AuthName "Acceso restringido - Departamentos del Instituto"
        AuthUserFile /etc/apache2/.htpasswd_departamentos
        Require valid-user
    </Location>

    ErrorLog ${APACHE_LOG_DIR}/departamentos.centro.intranet_error.log
    CustomLog ${APACHE_LOG_DIR}/departamentos.centro.intranet_access.log combined
</VirtualHost>

```

<img width="989" height="744" alt="imagen" src="https://github.com/user-attachments/assets/a0be2b6d-e2a1-4fdc-80f3-3211390e64ba" />



### 9. Instalación y configuración de AWStats

Se instala AWStats y se habilita el módulo `cgi` en Apache:

```bash
sudo apt update
sudo apt install -y awstats
sudo a2enmod cgi
sudo systemctl reload apache2

Se crea la configuración /etc/awstats/awstats.centro.intranet.conf apuntando al log de acceso de centro.intranet:

sudo cp /etc/awstats/awstats.conf /etc/awstats/awstats.centro.intranet.conf

Parámetros principales configurados en /etc/awstats/awstats.centro.intranet.conf:

LogFile="/var/log/apache2/centro.intranet_access.log"
LogType=W
LogFormat=1
SiteDomain="centro.intranet"
HostAliases="localhost 127.0.0.1 REGEX[^centro\.intranet$]"
DirData="/var/lib/awstats"
AllowToUpdateStatsFromBrowser=1

Se procesan los registros y se consultan las estadísticas desde el navegador:

sudo /usr/lib/cgi-bin/awstats.pl -config=centro.intranet -update
```

### 10. Segundo servidor web (`nginx`) en `servidor2.centro.intranet` (puerto `8080`), PHP y `phpmyadmin`

Se añade el dominio `servidor2.centro.intranet` a `/etc/hosts` y se instalan `nginx`, `php-fpm` y `phpmyadmin`:

```bash
sudo apt update
sudo apt install -y nginx php-fpm phpmyadmin

Se configura el servidor virtual en /etc/nginx/sites-available/servidor2.centro.intranet escuchando en el puerto 8080, procesando PHP con PHP-FPM y sirviendo phpMyAdmin:

server {
    listen 8080;
    server_name servidor2.centro.intranet;

    root /usr/share/phpmyadmin;
    index index.php index.html index.htm;

    access_log /var/log/nginx/servidor2.centro.intranet_access.log;
    error_log /var/log/nginx/servidor2.centro.intranet_error.log;

    location / {
        try_files $uri$uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}

Se habilita la configuración, se comprueba la sintaxis y se recarga Nginx:

sudo ln -sf /etc/nginx/sites-available/servidor2.centro.intranet /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl reload nginx
```

<img width="1001" height="748" alt="imagen" src="https://github.com/user-attachments/assets/cb05e741-2be3-4064-ad20-f99771851808" />
