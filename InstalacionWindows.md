# Instalación en Windows

Esta guía describe una instalación local con XAMPP, Composer y Node.js. Los nombres de menús pueden variar ligeramente entre versiones.

## Compatibilidad con Windows 7

Windows 7 dejó de recibir soporte de Microsoft el 14 de enero de 2020. Aunque la página de XAMPP contempla Windows 7 entre sus sistemas compatibles, eso no garantiza soporte para toda la cadena de AduanaSim: el proyecto necesita PHP 8.3 o superior y Vite 8 requiere una versión moderna de Node.js.

Por seguridad y compatibilidad, la ruta recomendada es Windows 10/11 actualizado. Si debes conservar Windows 7, no expongas el equipo a Internet ni lo uses para datos reales; considera un equipo actualizado o un Linux compatible en un entorno aislado. La instalación que sigue se recomienda en Windows soportado. En Windows 7 solo sería un intento de laboratorio y algunas dependencias actuales podrían no instalarse.

### Prueba de laboratorio en Windows 7

La página de XAMPP puede ofrecer una versión con PHP 8.3 compatible con Windows 7, pero Windows 7 sigue fuera de soporte. Si XAMPP y Composer funcionan en ese equipo, puedes probar la parte PHP y la base de datos siguiendo los pasos de abajo. La compilación de frontend es el principal límite: si no puedes instalar una versión compatible de Node, ejecuta `npm install` y `npm run build` en Windows actualizado o Linux y copia la carpeta generada `public/build/` al proyecto de Windows 7. En el equipo antiguo inicia solo:

```powershell
php artisan serve
```

No uses `npm run serve` si Node no cumple los requisitos. Este camino es de mejor esfuerzo, no una plataforma soportada; no lo uses para producción ni para información real.

## 1. Instalar XAMPP

1. Descarga XAMPP únicamente desde [Apache Friends](https://www.apachefriends.org/download.html). Elige una versión que incluya PHP 8.3 o superior.
2. Instálalo en una ruta sencilla, como `C:\xampp`.
3. Abre XAMPP Control Panel y arranca **MySQL** (XAMPP incluye MariaDB). Apache es opcional cuando se usa el servidor local de Laravel.
4. Comprueba qué PHP se ejecuta en PowerShell:

   ```powershell
   where.exe php
   php -v
   php -m
   ```

   La versión activa debe ser 8.3 o superior. Si no aparece PHP de XAMPP, agrega `C:\xampp\php` al `PATH` o invoca su ejecutable directamente:

   ```powershell
   & 'C:\xampp\php\php.exe' -v
   ```

   Deben estar habilitadas las extensiones que necesita el proyecto, en particular `pdo_mysql`, `mbstring`, `curl`, `dom`, `fileinfo`, `openssl` y `xml`.

## 2. Instalar Composer, Node.js y Git

- Instala Composer desde [getcomposer.org](https://getcomposer.org/download/). Durante la configuración, selecciona el PHP 8.3 o superior que verificaste.
- Instala una versión LTS de Node.js que cumpla el requisito de Vite 8: `^20.19.0` o `>=22.12.0`. El instalador oficial está en [nodejs.org](https://nodejs.org/en/download/).
- Instala Git para Windows si aún no está disponible.

Verifica las versiones en una nueva terminal:

```powershell
php -v
composer --version
node --version
npm --version
git --version
```

Windows 7 puede no ser compatible con versiones actuales de Node.js. Si Node no puede instalarse, `npm install`, `npm run build` y `npm run serve` no forman una ruta de desarrollo soportada en ese sistema.

## 3. Crear la base de datos

Con **MySQL** iniciado en XAMPP, abre PowerShell y entra a su cliente:

```powershell
& 'C:\xampp\mysql\bin\mysql.exe' -u root -p
```

En una instalación local nueva de XAMPP, si `root` no tiene contraseña, presiona Enter cuando la solicite. Dentro del cliente SQL crea una base y un usuario para AduanaSim:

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

Elige una contraseña local segura. No uses `root` como usuario de la aplicación.

## 4. Descargar y preparar AduanaSim

En PowerShell:

```powershell
git clone https://github.com/xX0Zero0Xx/AduanaSim.git
Set-Location AduanaSim
Copy-Item .env.example .env
notepad .env
```

En `.env`, verifica y ajusta estas líneas:

```dotenv
APP_URL=http://localhost
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=AduanaSim-Beta
DB_USERNAME=aduanasim
DB_PASSWORD="CAMBIA_ESTA_CLAVE"
```

Instala dependencias e inicializa el entorno local:

```powershell
composer install
npm install
php artisan key:generate
php artisan migrate --seed
npm run build
```

El seeder instala datos y usuarios de prueba; no los uses como credenciales de producción. Si ya hay datos que quieras conservar, no ejecutes `php artisan migrate:fresh`.

## 5. Iniciar el sistema

```powershell
npm run serve
```

Mantén la terminal abierta y visita `http://127.0.0.1:8000`. Este comando ejecuta Laravel y Vite. Para trabajar así no tienes que iniciar Apache en XAMPP; deja **MySQL** activo para la base de datos.

## Usar Apache de XAMPP (opcional)

Para servir el sitio mediante Apache, el `DocumentRoot` debe apuntar a la carpeta `AduanaSim\public`, nunca a la raíz del repositorio. Debes configurar Apache para usar PHP 8.3 o superior y habilitar `mod_rewrite`. No inicies a la vez varios servidores que intenten ocupar el mismo puerto.

XAMPP es una herramienta de desarrollo, no una configuración segura de producción. Consulta la [FAQ oficial de XAMPP para Windows](https://www.apachefriends.org/faq_windows.html) antes de instalar servicios o exponer el equipo a una red.

## Referencias

- [Ciclo de vida de Windows 7 — Microsoft](https://learn.microsoft.com/en-us/lifecycle/products/windows-7)
- [Versiones soportadas de PHP](https://www.php.net/supported-versions.php)
- [Requisitos de despliegue de Laravel 13](https://laravel.com/docs/13.x/deployment#server-requirements)
- [Descargas de XAMPP](https://www.apachefriends.org/download.html)
