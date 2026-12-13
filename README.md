# AduanaSim

![AduanaSim](public/images/agnes.jpg)

Guía para instalar AduanaSim localmente y resolver los problemas de base de datos, permisos y servidor web más comunes.

## Requisitos

- PHP 8.3, con las extensiones `pdo_mysql`, `mbstring`, `xml`, `curl` y `zip`.
- Composer.
- Node.js y npm.
- MariaDB (o MySQL) si se utiliza la configuración predeterminada.

En Debian o Ubuntu puedes instalar el cliente y servidor MariaDB con:

```bash
sudo apt update
sudo apt install mariadb-server mariadb-client
```

Comprueba que los comandos estén disponibles:

```bash
php -v
composer --version
node --version
npm --version
mariadb --version
```

## Instalación local

```bash
git clone https://github.com/xX0Zero0Xx/AduanaSim.git
cd AduanaSim

# Crear la configuración local (no se debe subir .env al repositorio).
cp .env.example .env

composer install
npm install

# Crear la clave de cifrado de Laravel.
php artisan key:generate

# Compilar los recursos para producción o una comprobación inicial.
npm run build
```

### Configurar MariaDB

En Debian/Ubuntu, el usuario `root` de MariaDB suele autenticarse mediante el socket del sistema. Por eso `mariadb -u root -p` o una conexión de Laravel como `root` pueden fallar aunque no hayas configurado una contraseña. Para administrar MariaDB localmente, utiliza:

```bash
sudo systemctl enable --now mariadb
sudo mariadb
```

En el prompt de MariaDB, crea una base de datos y un usuario exclusivo para la aplicación. Sustituye `CAMBIA_ESTA_CLAVE` por una contraseña local segura:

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

Edita `.env` y configura los datos de esa base de datos:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=AduanaSim-Beta
DB_USERNAME=aduanasim
DB_PASSWORD="CAMBIA_ESTA_CLAVE"
```

No uses el usuario `root` de MariaDB para la aplicación ni cambies su método de autenticación solo para evitar este error. Si cambiaste valores de `.env` después de haber almacenado la configuración, limpia la caché y ejecuta las migraciones:

```bash
php artisan config:clear
php artisan migrate --seed
```

`migrate --seed` crea las tablas que falten y ejecuta los seeders. **No uses `migrate:fresh --seed` en una base de datos con información que quieras conservar:** ese comando elimina todas las tablas antes de volver a crearlas.

### Iniciar la aplicación

```bash
npm run serve
```

Este script inicia el servidor de desarrollo de Laravel y Vite. Deja esa terminal abierta y abre la dirección que muestre Artisan (normalmente `http://127.0.0.1:8000`). No necesitas Apache ni Nginx para este flujo local.

También puedes iniciar solo Laravel con `php artisan serve`; para que Vite sirva los recursos durante el desarrollo, ejecuta `npm run dev` en otra terminal.

## Guía de errores

### `mariadb: command not found`

El cliente de MariaDB no está instalado o no está disponible en el `PATH`. En Debian/Ubuntu:

```bash
sudo apt update
sudo apt install mariadb-client
mariadb --version
```

Si tampoco está instalado el servidor local, instala `mariadb-server` y arráncalo:

```bash
sudo apt install mariadb-server
sudo systemctl enable --now mariadb
sudo systemctl status mariadb --no-pager
```

### `ERROR 1698 (28000): Access denied for user 'root'@'localhost'`

Es habitual que MariaDB reserve `root` para la autenticación por socket del sistema. Entra a la consola administrativa con `sudo mariadb`, y crea un usuario de aplicación siguiendo la sección [Configurar MariaDB](#configurar-mariadb). En `.env`, usa ese usuario y su contraseña; no pongas `root` ni dejes vacía la contraseña para intentar conectarte desde Laravel.

Comprueba las credenciales por TCP con el mismo host configurado en `.env`:

```bash
mariadb -h 127.0.0.1 -u aduanasim -p AduanaSim-Beta
```

Cuando te lo pida, introduce la contraseña definida al crear el usuario. Si esta prueba falla, verifica el nombre de usuario, la contraseña, el host y los permisos otorgados en MariaDB antes de volver a ejecutar Artisan.

### `SQLSTATE[HY000] [1698] Access denied` al ejecutar Artisan

Laravel está intentando conectarse con un usuario que MariaDB no acepta, normalmente `root`. Revisa `DB_HOST`, `DB_DATABASE`, `DB_USERNAME` y `DB_PASSWORD` en `.env` y usa el usuario dedicado creado para AduanaSim. Después ejecuta:

```bash
php artisan config:clear
php artisan migrate --seed
```

Si editaste `.env` pero el error sigue mostrando valores anteriores, vuelve a ejecutar `config:clear` y asegúrate de estar en la carpeta del proyecto.

### `Database: ,` o `SQLSTATE[HY000] [14] unable to open database file`

El nombre de la base de datos está vacío, o se eligió SQLite sin crear/configurar el archivo. Para la configuración predeterminada de este proyecto, usa MariaDB y establece en `.env` un `DB_DATABASE` con el nombre de la base de datos que creaste; completa también `DB_USERNAME` y `DB_PASSWORD`.

Si prefieres SQLite para desarrollo, crea el archivo y especifica su ruta absoluta en `.env`:

```bash
touch database/database.sqlite
```

```dotenv
DB_CONNECTION=sqlite
DB_DATABASE=/ruta/absoluta/al/proyecto/database/database.sqlite
```

Reemplaza la ruta de ejemplo por la ruta real del proyecto. Luego limpia la configuración y ejecuta las migraciones:

```bash
php artisan config:clear
php artisan migrate --seed
```

No dejes `DB_DATABASE` vacío ni mezcles valores de SQLite con una conexión configurada como MySQL.

### Errores de permisos en `storage` o `bootstrap/cache`

Laravel necesita escribir sesiones, vistas compiladas, caché y logs. Desde la raíz del proyecto, crea los directorios si faltan y concede permisos de escritura al usuario actual:

```bash
mkdir -p storage/framework/cache/data \
    storage/framework/sessions \
    storage/framework/views \
    storage/logs \
    storage/app/public \
    bootstrap/cache
chmod -R u+rwX storage bootstrap/cache
```

Si los archivos pertenecen a otro usuario (por ejemplo, porque se ejecutó Artisan con `sudo`), revisa la propiedad:

```bash
ls -ld storage bootstrap/cache
```

En un entorno local, puedes devolver esos directorios al usuario actual:

```bash
sudo chown -R "$USER":"$(id -gn)" storage bootstrap/cache
```

Evita ejecutar `php artisan` con `sudo` y no uses `chmod -R 777`: ambas prácticas pueden causar problemas de seguridad y de propiedad de archivos. Después de corregir permisos, puedes limpiar las vistas compiladas:

```bash
php artisan view:clear
```

### ¿Apache o Nginx deben estar siempre activos?

No para el flujo de desarrollo descrito aquí: `npm run serve` usa el servidor de Artisan y Vite. Apache/Nginx son necesarios solo si configuraste el proyecto para funcionar detrás de uno de esos servidores.

En Linux puedes comprobar el estado de cada servicio:

```bash
systemctl is-active apache2
systemctl is-enabled apache2
systemctl is-active nginx
systemctl is-enabled nginx
```

`active` significa que está corriendo ahora; `enabled` significa que se iniciará automáticamente al arrancar el sistema. Si no necesitas un servidor web del sistema, no hace falta habilitarlo. Para detener Apache y evitar su inicio automático:

```bash
sudo systemctl disable --now apache2
```

Para volver a iniciarlo y habilitarlo:

```bash
sudo systemctl enable --now apache2
```

Sustituye `apache2` por `nginx` si ese es el servicio que configuraste. No ejecutes ambos servicios a la vez si intentan escuchar en los mismos puertos (normalmente 80/443); para el servidor local de Artisan no necesitas ninguno de los dos.

## Ayuda para diagnosticar

Desde la raíz del proyecto, confirma qué entorno y conexión está usando Laravel:

```bash
php artisan about
php artisan config:show database.default
```

Antes de compartir logs o capturas, oculta contraseñas, claves, tokens y cualquier dato sensible de `.env`.
