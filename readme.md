# Seguimiento Vehicular: backend

Sistema web para un taller mecánico: registra vehículos, servicios y mantenimientos, y permite seguir por fases el avance de cada mantenimiento. Además expone una API REST que usa la app móvil [FrontendSeguimientoVehicular](https://github.com/yasminmontoya/FrontendSeguimientoVehicular).

Proyecto académico de 2017.

## Funcionalidades

- **Sitio público:** inicio, servicios y contacto.
- **Administradores:** área propia con inicio de sesión; gestionan vehículos, servicios y fases.
- **Empleados:** área propia con inicio de sesión; actualizan el avance de los mantenimientos.
- **Usuarios (clientes):** registro e inicio de sesión.
- API REST para la app móvil.

## API

| Recurso | Rutas |
|---|---|
| Vehículos | `GET/POST /api/vehiculos`, `GET/PUT/DELETE /api/vehiculos/{id}` |
| Mantenimientos | `GET /api/mantenimientos`, `GET /api/mantenimientos/{id}` |
| Fases | `GET /api/fases`, `GET /api/fases/{id}` |
| Usuarios | `GET/POST /api/usuarios`, `GET/PUT/DELETE /api/usuarios/{id}` |
| Administradores | `POST /api/administradores` |

## Tecnologías

PHP 5.6+ · Laravel 5.4 · MySQL (InnoDB) · Blade · preparado para Heroku (`Procfile`)

## Cómo ejecutarlo

Requisitos: PHP, Composer y MySQL.

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Configura la base de datos en `.env` y luego:

```bash
php artisan migrate
php artisan serve
```

Abre `http://localhost:8000/`.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
