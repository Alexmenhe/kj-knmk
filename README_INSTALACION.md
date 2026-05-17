# Leoncio FutControl Ligero

Sistema Laravel para administrar una liga de fútbol. Esta versión está pensada para MySQL/XAMPP y no incluye `vendor` ni `node_modules` para que el archivo sea ligero.

## Requisitos

- PHP 8.2 o superior
- Composer
- Node.js
- XAMPP con MySQL activo

## Base de datos

Crear una base de datos en phpMyAdmin:

```sql
CREATE DATABASE laravel CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

También puedes usar otro nombre, pero entonces debes cambiar `DB_DATABASE` en `.env`.

## Comandos de instalación

Desde la carpeta del proyecto:

```bash
composer install
copy .env.example .env
php artisan key:generate
php artisan migrate:fresh --seed
npm install
npm run build
php artisan serve
```

Si usas Git Bash, cambia el comando de copiar por:

```bash
cp .env.example .env
```

## Para trabajar en desarrollo

Terminal 1:

```bash
npm run dev
```

Terminal 2:

```bash
php artisan serve
```

## Usuario demo

Correo:

```text
admin@futcontrol.test
```

Contraseña:

```text
12345678
```

## Correcciones incluidas

- Todos los modelos tienen nombre de tabla explícito cuando es necesario.
- Se eliminó el problema de `jugadors`.
- Se quitaron rutas duplicadas de autenticación.
- Se unificaron las migraciones del sistema en una migración limpia.
- La base está preparada para MySQL.
- No se eliminan equipos con historial: se desactivan.
- No se eliminan jugadores con historial: se desactivan.
- El dorsal se selecciona desde lista desplegable con dorsales disponibles.
- El marcador se recalcula con los goles registrados.
- La interfaz visible está en español.
- El ZIP no incluye `vendor` ni `node_modules` para que sea más ligero.
