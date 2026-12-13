# Instalación en Linux Mint y Ubuntu

Los ejemplos usan Linux Mint 22 y Ubuntu 24.04 o versiones posteriores que ofrezcan PHP 8.3+. En distribuciones anteriores, comprueba los requisitos antes de instalar: una versión de PHP menor que 8.3 no satisface `composer.json`.

## 1. Instalar herramientas

Desde una terminal:

```bash
sudo apt update
sudo apt install git unzip composer mariadb-server mariadb-client \
    php-cli php-mysql php-xml php-mbstring php-curl php-zip \
    php-bcmath php-gd php-intl nodejs npm
```

Confirma las versiones:

```bash
php -v
composer --version
node --version
npm --version
```

Se requiere PHP 8.3 o superior. Vite 8 requiere Node.js `^20.19.0` o `>=22.12.0`; algunas versiones de Ubuntu/Mint distribuyen un Node.js anterior. Si `node --version` no cumple el requisito, instala una versión LTS compatible desde [nodejs.org](https://nodejs.org/en/download/) y vuelve a comprobarla.

## 2. Crear la base de datos MariaDB

Inicia MariaDB y abre la consola administrativa:

```bash
sudo systemctl enable --now mariadb
sudo mariadb
```

No es necesario cambiar la autenticación de `root`. Crea una base de datos y un usuario limitado a esa base:

```sql
CREATE DATABASE IF NOT EXISTS `AduanaSim-Beta`
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

CREATE USER 'aduanasim'@'127.0.0.1'
    IDENTIFIED BY 'CAMBIA_ESTA_CLAVE';

GRANT ALL PRIVILEGES ON `AduanaSim-Beta`.*
    TO 'aduanasim'@'127.0.0.1';

EXIT;
```

Reemplaza `CAMBIA_ESTA_CLAVE` por una contraseña local segura.

## 3. Descargar y configurar el proyecto

Clona el repositorio en una carpeta del usuario actual; no ejecutes Composer ni Artisan con `sudo`:

```bash
git clone https://github.com/xX0Zero0Xx/AduanaSim.git
cd AduanaSim
cp .env.example .env
```

Edita `.env` y verifica la conexión:

```dotenv
APP_URL=http://localhost
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=AduanaSim-Beta
DB_USERNAME=aduanasim
DB_PASSWORD="CAMBIA_ESTA_CLAVE"
```

Instala dependencias e inicializa la base local:

```bash
composer install
npm install
php artisan key:generate
php artisan migrate --seed
npm run build
```

`--seed` agrega usuarios y datos de prueba. No uses datos ni contraseñas de demostración en producción. `migrate:fresh` elimina tablas y datos existentes; resérvalo para una base local desechable.

## 4. Iniciar para desarrollo

```bash
npm run serve
```

Abre `http://127.0.0.1:8000` y deja la terminal abierta. Este comando arranca el servidor de desarrollo de Laravel y Vite; no requiere Apache ni Nginx. MariaDB debe permanecer activo.

Si aparece un error de permisos al escribir sesiones, vistas o logs:

```bash
mkdir -p storage/framework/cache/data storage/framework/sessions \
    storage/framework/views storage/logs storage/app/public bootstrap/cache
chmod -R u+rwX storage bootstrap/cache
```

No uses `chmod -R 777` ni ejecutes `php artisan` como `root`.

## 5. Apache2 como servidor local (opcional)

Para usar Apache en lugar del servidor local de Artisan:

```bash
sudo apt install apache2 libapache2-mod-php
sudo a2enmod rewrite
sudo systemctl enable --now apache2
```

Si eliges Apache, es más sencillo ubicar el proyecto en `/var/www/aduanasim` y dar acceso de lectura al usuario del servidor. Clónalo ahí en lugar de la carpeta de usuario indicada arriba:

```bash
sudo git clone https://github.com/xX0Zero0Xx/AduanaSim.git /var/www/aduanasim
sudo chown -R "$USER":www-data /var/www/aduanasim
cd /var/www/aduanasim
cp .env.example .env
```

Edita `.env` como en el paso 3 para usar la base de datos configurada. Ejecuta `composer install`, `npm install`, `php artisan key:generate`, `php artisan migrate --seed` y `npm run build` como tu usuario habitual, no con `sudo`. Con Apache, permite además que el servidor escriba solo en las carpetas necesarias:

```bash
sudo chown -R "$USER":www-data storage bootstrap/cache
sudo chmod -R ug+rwX storage bootstrap/cache
```

Después crea `/etc/apache2/sites-available/aduanasim.conf`:

```apache
<VirtualHost *:80>
    ServerName aduanasim.local
    DocumentRoot /var/www/aduanasim/public

    <Directory /var/www/aduanasim/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Habilita el sitio y valida la configuración:

```bash
sudo a2ensite aduanasim.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Agrega `127.0.0.1 aduanasim.local` a `/etc/hosts`, configura `APP_URL=http://aduanasim.local` en `.env`, limpia la configuración con `php artisan config:clear` y abre `http://aduanasim.local`. El servidor debe apuntar a `public/`, no a la raíz del repositorio.

## 6. Nginx como alternativa

No instales Apache y Nginx para que ambos escuchen en el mismo puerto 80. Para usar Nginx:

```bash
sudo git clone https://github.com/xX0Zero0Xx/AduanaSim.git /var/www/aduanasim
sudo chown -R "$USER":www-data /var/www/aduanasim
cd /var/www/aduanasim
cp .env.example .env
sudo chown -R "$USER":www-data storage bootstrap/cache
sudo chmod -R ug+rwX storage bootstrap/cache
sudo apt install nginx php-fpm
ls /run/php/php*-fpm.sock
```

Edita `.env` como en el paso 3. Ejecuta `composer install`, `npm install`, `php artisan key:generate`, `php artisan migrate --seed` y `npm run build` como tu usuario habitual, no con `sudo`. Anota el nombre del socket PHP-FPM que devuelve `ls`. Crea `/etc/nginx/sites-available/aduanasim` y sustituye `php8.3-fpm.sock` del ejemplo por el socket que encontraste:

```nginx
server {
    listen 80;
    server_name aduanasim.local;
    root /var/www/aduanasim/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

Activa el sitio, comprueba la configuración e inicia Nginx y PHP-FPM (ajusta el nombre del servicio al socket instalado):

```bash
sudo ln -s /etc/nginx/sites-available/aduanasim /etc/nginx/sites-enabled/aduanasim
sudo nginx -t
sudo systemctl enable --now nginx php8.3-fpm
```

Agrega también `127.0.0.1 aduanasim.local` a `/etc/hosts`, configura `APP_URL=http://aduanasim.local` en `.env` y ejecuta `php artisan config:clear`. Usa como referencia la [configuración de servidor de Laravel](https://laravel.com/docs/13.x/deployment#server-configuration). No publiques la raíz del repositorio como `root` del servidor.
