# Instalación general de AduanaSim

Esta guía resume la preparación de un entorno **local de desarrollo**. Para instrucciones específicas del sistema operativo, consulta [Windows](InstalacionWindows.md) o [Linux Mint/Ubuntu](InstalacionLinux.md).

## Requisitos

- PHP 8.3 o superior, compatible con `composer.json` (`^8.3`).
- Extensiones PHP del proyecto: como mínimo `pdo_mysql`, `curl`, `dom`, `fileinfo`, `mbstring`, `openssl` y `xml`.
- Composer.
- Node.js compatible con Vite 8: `^20.19.0` o `>=22.12.0`.
- MariaDB o MySQL para la configuración del archivo `.env.example`.
- Git.

## Pasos

1. Instala los requisitos y clona el repositorio:

   ```bash
   git clone https://github.com/xX0Zero0Xx/AduanaSim.git
   cd AduanaSim
   ```

2. Crea el archivo de entorno local:

   ```bash
   cp .env.example .env
   ```

   En PowerShell de Windows utiliza `Copy-Item .env.example .env`. Edita `.env` y configura la base de datos. No publiques ese archivo ni reutilices credenciales de producción.

3. Crea una base de datos local y un usuario exclusivo para la aplicación. Evita usar `root` en Laravel. Los pasos concretos para MariaDB están en las guías de [Windows](InstalacionWindows.md) y [Linux](InstalacionLinux.md).

4. Instala las dependencias, genera la clave de Laravel y prepara la base de datos:

   ```bash
   composer install
   npm install
   php artisan key:generate
   php artisan migrate --seed
   ```

   `migrate --seed` ejecuta los seeders de desarrollo, que crean cuentas de prueba. No lo uses como configuración inicial de producción; revisa y cambia esas cuentas antes de exponer la aplicación.

5. Inicia el servidor local de Laravel y Vite:

   ```bash
   npm run serve
   ```

   Abre la dirección local indicada en la terminal, normalmente `http://127.0.0.1:8000`. Este flujo de desarrollo no necesita Apache ni Nginx.

## Notas importantes

- `APP_KEY` debe generarse para cada entorno con `php artisan key:generate`.
- Tras modificar `.env`, limpia configuraciones almacenadas con `php artisan config:clear`.
- `php artisan migrate:fresh` elimina todas las tablas. Úsalo solo en una base local desechable.
- En producción se debe configurar un servidor web que apunte al directorio `public/`, desactivar el modo debug y gestionar credenciales de forma privada.
