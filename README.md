# Tesis – Sistema de Gestión Lubricentro "Los Gallegos" 🚗🛢️

Aplicación de escritorio integral diseñada para la gestión de clientes, vehículos, servicios, presupuestos y control de stock auditable. Este proyecto es el **Trabajo Final de Tesis** desarrollado con **Electron.js**.

---

## 🚀 Guía de Inicio Rápido

### Requisitos Previos
* **Node.js** (v14 o superior recomendado)
* **Git** instalado para el control de versiones

### Instalación
1. Clona el repositorio:
   ```bash
   git clone https://github.com/tingraffi/tesis-gestion-lubricentro.git
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

### Ejecución
* Modo Desarrollo (con Hot Reload):
  ```bash
  npm run dev
  ```

* Modo Producción:
  ```bash
  npm start
  ```

---

## 🛠️ Stack Tecnológico
* **Runtime:** Node.js
* **Framework:** Electron.js
* **Base de Datos:** SQLite3 (modo WAL activo)
* **Frontend:** HTML5, CSS3 y JavaScript Vanilla (sin frameworks externos)
* **Seguridad:** Hashing de contraseñas con `bcryptjs`
* **Otros:** Chart.js (gráficos) y Nodemailer (envío de emails SMTP)

---

## 📦 Características Principales
* **Gestión de Clientes y Vehículos:** ABM completo con búsqueda predictiva por DNI o patente.
* **Módulo de Servicios:** Carga de servicios con descuento automático de stock y registro de ventas particulares.
* **Control de Stock Auditable:** Gestión de insumos por mililitros/unidades, facturas de compra y auditoría de movimientos.
* **Presupuestos:** Creación y seguimiento de estados (Pendiente, Aprobado, Rechazado).
* **Dashboard:** KPIs en tiempo real y gráficos estadísticos.
* **Roles de Usuario:** Diferenciación de permisos (Admin, Empleado, Presidente, Encargado).

---

## ⚠️ Protocolo de Seguridad y Base de Datos

El proyecto cuenta con un sistema de sanitización automática para proteger datos sensibles antes de subir cambios a GitHub:

1. **Limpieza SMTP:** Elimina credenciales de correo de la base de datos.
2. **Anonimización:** Procesa la base de datos `bd/losgallegos.db` para anonimizar PII (Información de Identificación Personal).
3. **Hooks de Git:** El proyecto incluye scripts en `.githooks/` que ejecutan estas tareas automáticamente antes de cada `commit` y `push`.

Comando de sanitización manual:
```bash
npm run sanitize:prepush
```

---

## 📂 Estructura del Proyecto
```plaintext
├── bd/                  # Base de datos SQLite principal
├── moduloDashboard/     # KPIs y configuración de email
├── moduloLogin/         # Autenticación y ABM de usuarios
├── moduloServicios/     # Gestión de clientes, servicios y presupuestos
├── moduloStock/         # Inventario, compras y auditoría
├── recursos/            # Assets visuales y logotipos
├── principal.js         # Entry point (Main Process)
└── puente.js            # API Bridge (ContextBridge)
```

---

## ✒️ Autores
* Espinosa, Lautaro Valentín
* Graffi, Mario Martín
* Muñoz, Tomás Daniel

Este proyecto se rige por las reglas técnicas detalladas en `DOCUMENTACION.md` y las guías para IA en `AGENTS.md`.
