# Sistema de Control de Rutas y Despachos
## TransporteRápido S.A.S. — Proyecto 5 Logística

Sistema web desarrollado en **Laravel 10 (PHP, arquitectura MVC)** para el control de rutas y despachos de carga. Permite registrar vehículos, conductores, clientes y destinos, gestionar despachos con asignación de conductor y vehículo, y hacer seguimiento del estado de cada envío.

---

## Descripción del problema

TransporteRápido S.A.S. controlaba sus operaciones por teléfono y WhatsApp, lo que generaba pérdida de información, demoras y cobros incorrectos. Este sistema centraliza el registro de despachos, conductores y vehículos en una aplicación web con validaciones automáticas de reglas de negocio.

---

## Módulos del sistema

| Módulo | Descripción |
|--------|-------------|
| **Acceso al sistema** | Login con sesión (auth manual Laravel, middleware de protección) |
| **Gestión de vehículos** | CRUD completo: placa, tipo, capacidad (kg), estado |
| **Gestión de conductores** | CRUD completo: nombre, licencia, fecha vencimiento, estado |
| **Gestión de clientes** | CRUD completo: razón social, teléfono, email, dirección |
| **Gestión de destinos** | CRUD completo: ciudad y zona de entrega |
| **Tipos de carga** | CRUD completo: nombre, descripción, peso unitario (kg) |
| **Despachos** | Registro con cliente, vehículo, conductor, destino, fecha, estado y múltiples tipos de carga (relación M:N) |
| **Consultas y reportes** | Filtros por estado/conductor/fechas; reporte de despachos por conductor |

---

## Modelo de datos

### Tablas

- `users` — autenticación al sistema
- `vehiculos` — flota de vehículos con placa, tipo, capacidad y estado
- `conductores` — conductores con número de licencia y fecha de vencimiento
- `clientes` — clientes corporativos con datos de contacto
- `destinos` — ciudades o zonas de entrega
- `tipos_carga` — tipos de carga con peso unitario en kg
- `despachos` — tabla central con FK a cliente, vehículo, conductor y destino *(relación uno a muchos)*
- `despacho_tipo_carga` — tabla intermedia de la relación **muchos a muchos** entre despachos y tipos de carga

### Relaciones

- `clientes` ——< `despachos` (uno a muchos)
- `vehiculos` ——< `despachos` (uno a muchos)
- `conductores` ——< `despachos` (uno a muchos)
- `destinos` ——< `despachos` (uno a muchos)
- `despachos` >——< `tipos_carga` (muchos a muchos → tabla `despacho_tipo_carga`)

---

## Reglas de negocio implementadas

- Un vehículo **no puede tener dos despachos activos** (`en_ruta`) al mismo tiempo.
- Un conductor **no puede tener dos despachos activos** simultáneamente.
- **No se puede despachar** con un conductor cuya licencia esté vencida.
- El **peso total** de los tipos de carga no puede superar la capacidad del vehículo.
- Un despacho en estado `entregado` es **de solo lectura** — no puede editarse ni eliminarse.

---

## Herramientas y tecnologías

- **Backend:** PHP 8.1+, Laravel 10 (arquitectura MVC)
- **Base de datos:** MySQL / MariaDB
- **Frontend:** Bootstrap 5 (CDN), Blade templates
- **Autenticación:** Auth manual Laravel (sin paquetes externos)
- **Servidor de desarrollo:** `php artisan serve` (XAMPP / Laragon)

---

## Instalación y configuración

### Requisitos previos

- PHP >= 8.1
- Composer
- MySQL o MariaDB
- XAMPP, Laragon o WampServer (recomendado)

### Pasos

```bash
# 1. Crear el proyecto base de Laravel
composer create-project laravel/laravel control-rutas-despachos
cd control-rutas-despachos

# 2. Copiar los archivos de este repositorio sobre el proyecto
#    (app/, database/, resources/views/, routes/web.php)

# 3. Crear la base de datos en MySQL
# CREATE DATABASE transporterapido CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# 4. Configurar el archivo .env
# DB_DATABASE=transporterapido
# DB_USERNAME=root
# DB_PASSWORD=

# 5. Instalar dependencias, generar clave y migrar
composer install
php artisan key:generate
php artisan migrate --seed

# 6. Iniciar el servidor
php artisan serve
```

Abrir en el navegador: `http://127.0.0.1:8000`

**Credenciales de prueba:** `admin@transporterapido.com` / `admin123`

### Datos de prueba incluidos (Seeder)

- 3 vehículos (uno en mantenimiento)
- 3 conductores (uno con licencia vencida — para verificar la validación)
- 2 clientes corporativos
- 3 destinos
- 3 tipos de carga
- 3 despachos en distintos estados (`pendiente`, `en_ruta`, `entregado`)

---

## Estructura del proyecto

```
control-rutas-despachos/
├── app/
│   ├── Http/
│   │   └── Controllers/       # AuthController, VehiculoController, ConductorController,
│   │                          # ClienteController, DestinoController, TipoCargaController,
│   │                          # DespachoController, DashboardController
│   └── Models/                # Vehiculo, Conductor, Cliente, Destino, TipoCarga, Despacho
├── database/
│   ├── migrations/            # Una migración por tabla
│   ├── seeders/               # DatabaseSeeder con datos de prueba
│   └── sql/
│       └── schema.sql         # Script SQL de referencia (documentación)
├── resources/views/
│   ├── auth/login.blade.php
│   ├── layouts/app.blade.php  # Layout principal con menú de navegación
│   ├── vehiculos/             # index, create, edit, show, _form
│   ├── conductores/
│   ├── clientes/
│   ├── destinos/
│   ├── tiposcarga/
│   ├── despachos/             # index, create, edit, show (con filtros)
│   └── reportes/              # por_conductor.blade.php
└── routes/web.php             # Todas las rutas del sistema
```

---

## Arquitectura MVC

- **Modelos** (`app/Models/`): Eloquent ORM, relaciones `hasMany`, `belongsTo` y `belongsToMany`. El modelo `Despacho` centraliza todas las relaciones.
- **Controladores** (`app/Http/Controllers/`): validan entradas, aplican reglas de negocio y devuelven vistas o redirecciones.
- **Vistas** (`resources/views/`): Blade templates con Bootstrap 5. Tablas para listar registros (equivalente a Treeview), `<select>` para gestionar relaciones (equivalente a Combobox), confirmaciones antes de eliminar.

---

## Autor

**[Tu nombre completo aquí]**  
Estudiante — Proyecto 5 Logística  
[Tu institución]  
[Año]
