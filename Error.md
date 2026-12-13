# Errores comunes de Laravel en AduanaSim

Esta guía cubre problemas locales en Windows (PowerShell y XAMPP) y Linux Mint/Ubuntu. Ejecuta los comandos desde la carpeta raíz del proyecto. Antes de compartir registros, elimina contraseñas, tokens, claves y datos personales.

## 1. PHP o extensiones incompatibles

**Mensajes habituales:** `Composer detected issues in your platform`, versión de PHP inferior a 8.3, `could not find driver` o falta una extensión.

1. Comprueba qué ejecutables se están usando:

   **Windows / PowerShell**

   ```powershell
   where.exe php
   php -v
   php --ini
   php -m
   ```

   Si utilizas XAMPP, confirma que el `PATH` apunte al PHP compatible de XAMPP. Otra instancia de PHP puede estar antes en el `PATH`.

   **Linux**

   ```bash
   which php
   php -v
   php --ini
   php -m
   ```

2. AduanaSim requiere PHP 8.3 o superior (`composer.json` declara `^8.3`). Comprueba que Composer utilice ese mismo ejecutable.
3. Verifica especialmente `pdo_mysql`, `curl`, `dom`, `fileinfo`, `mbstring`, `openssl` y `xml`. En XAMPP, revisa el `php.ini` mostrado por `php --ini`; en Ubuntu/Mint, instala los paquetes de extensiones de la versión de PHP activa.
4. Si habilitas una extensión o cambias de PHP, abre una terminal nueva. Si usas Apache con PHP integrado, reinicia Apache.

## 2. MariaDB no inicia o el cliente no existe

**Mensaje:** `mariadb: command not found`, `mysql: command not found` o la base de datos rechaza conexiones.

- **Linux:** `sudo systemctl status mariadb --no-pager` y, si está detenida, `sudo systemctl start mariadb`. Si falta el cliente/servidor: `sudo apt install mariadb-client mariadb-server`.
- **Windows/XAMPP:** abre XAMPP Control Panel y arranca **MySQL** (XAMPP incluye MariaDB). El cliente suele encontrarse en `C:\xampp\mysql\bin\mysql.exe`.
- Si Laravel muestra `Connection refused` o SQLSTATE `2002`, confirma que MariaDB esté iniciado y que `DB_HOST`/`DB_PORT` coincidan con `.env`.

## 3. `Access denied` al conectar con MariaDB

**Mensajes:** `SQLSTATE[HY000] [1045] Access denied` o, en Linux, `[1698] Access denied for user 'root'@'localhost'`.

No uses `root` como usuario de la aplicación. En Debian/Ubuntu, el administrador local normalmente entra por el socket del sistema:

```bash
sudo mariadb
```

En Windows con XAMPP, inicia **MySQL** en el panel y abre la consola con:

```powershell
& 'C:\xampp\mysql\bin\mysql.exe' -u root -p
```

En una instalación local nueva, si `root` no tiene contraseña, presiona Enter cuando la solicite. También puedes usar phpMyAdmin solo en local. En ambos sistemas crea un usuario de aplicación y dale acceso solo a la base de AduanaSim. Ejemplo en la consola SQL:

```sql
CREATE USER 'aduanasim'@'127.0.0.1'
    IDENTIFIED BY 'CAMBIA_ESTA_CLAVE';
GRANT ALL PRIVILEGES ON `AduanaSim-Beta`.*
    TO 'aduanasim'@'127.0.0.1';
```

Confirma que `.env` tenga los mismos valores:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=AduanaSim-Beta
DB_USERNAME=aduanasim
DB_PASSWORD="CAMBIA_ESTA_CLAVE"
```

Si cambiaste `.env`, elimina la caché de configuración:

```bash
php artisan config:clear
```

## 4. Base de datos inexistente o nombre vacío

**Mensajes:** `Unknown database`, `Database: ,` o `SQLSTATE[HY000] [14] unable to open database file`.

- Para MySQL/MariaDB, crea primero la base y revisa que `DB_DATABASE` coincida exactamente con su nombre.
- No dejes `DB_DATABASE` vacío ni mezcles `DB_CONNECTION=sqlite` con valores de MySQL.
- Para SQLite en Linux, crea el archivo con `touch database/database.sqlite`; en PowerShell usa `New-Item -ItemType File database\database.sqlite`.
- Configura `DB_CONNECTION=sqlite` y una ruta absoluta válida en `DB_DATABASE`; comprueba que el usuario que ejecuta PHP pueda escribir en el archivo y su carpeta.
- Después de corregir `.env`, ejecuta `php artisan config:clear`.

## 5. `No application encryption key has been specified`

Genera la clave del entorno local:

```bash
php artisan key:generate
```

Comprueba que `.env` tenga un `APP_KEY` generado. No copies la clave de otro entorno ni la publiques. En producción, guarda las claves en el gestor de secretos del servidor.

## 6. Error 500, vistas, sesiones o permisos

Consulta primero el registro de Laravel:

**Windows / PowerShell**

```powershell
Get-Content storage\logs\laravel.log -Tail 60
```

**Linux**

```bash
tail -n 60 storage/logs/laravel.log
```

Laravel necesita escribir en `storage/` y `bootstrap/cache/`. Si los directorios faltan:

```bash
mkdir -p storage/framework/cache/data storage/framework/sessions \
    storage/framework/views storage/logs bootstrap/cache
chmod -R u+rwX storage bootstrap/cache
```

En Windows revisa en **Propiedades → Seguridad** que el usuario que ejecuta PHP tenga acceso de escritura. En un entorno local Linux, si los archivos pertenecen a `root`, devuelve solo `storage/` y `bootstrap/cache/` a tu usuario:

```bash
sudo chown -R "$USER":"$(id -gn)" storage bootstrap/cache
```

No ejecutes Artisan con `sudo` y evita `chmod 777`.

Tras corregir el problema, puedes limpiar cachés:

```bash
php artisan optimize:clear
```

No actives `APP_DEBUG=true` en un servidor público. Los errores detallados pueden revelar información privada.

## 7. Vite no encuentra el manifiesto o los recursos no cargan

**Mensaje:** `Unable to locate file in Vite manifest` o los estilos/scripts no aparecen.

En la raíz del proyecto instala las dependencias y compila los recursos:

```bash
npm install
npm run build
```

Para desarrollar con recarga en vivo, usa `npm run serve` y deja abierta la terminal. La versión de Node debe satisfacer el requisito de Vite 8 (`^20.19.0` o `>=22.12.0`). Compruébala con `node --version`.

## 8. Error 419 o sesión que expira

Comprueba que el navegador y `APP_URL` en `.env` usan el mismo host (por ejemplo, no alternes entre `localhost` y `127.0.0.1`). Limpia la configuración y revisa que Laravel pueda escribir sesiones:

```bash
php artisan config:clear
```

Cierra sesión, borra la cookie del sitio y vuelve a iniciar. No desactives la protección CSRF para resolver un error 419.

## 9. Puerto ocupado

Si Artisan informa que no puede iniciar en el puerto 8000, cierra el otro servidor local o elige otro puerto:

```bash
php artisan serve --port=8001
```

`npm run serve` inicia Laravel y Vite. Apache/Nginx pueden ejecutarse en otros puertos, pero no pueden compartir el mismo puerto de escucha. En Linux puedes ver los puertos ocupados con `sudo ss -ltnp`.

## 10. Migraciones y pérdida de datos

Usa `php artisan migrate --seed` para crear las tablas y datos de demostración en una base local nueva. `php artisan migrate:fresh --seed` elimina primero todas las tablas y su información: ejecútalo solo en una base desechable y después de confirmar el nombre de la base en `.env`.

Los seeders del proyecto crean cuentas de prueba; no expongas sus credenciales en una red ni uses esos datos como cuentas de producción.

## Información útil al pedir ayuda

Incluye el mensaje exacto, el sistema operativo, las versiones de PHP/Composer/Node y el comando que produjo el error. Adjunta solo las últimas líneas pertinentes de `storage/logs/laravel.log` y censura siempre secretos y datos personales.
