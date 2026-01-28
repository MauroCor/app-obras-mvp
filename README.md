## APP Gestión de Obras
Aplicación web **productiva** para la gestión integral de instalaciones, presupuestos, recibos y documentación PDF asociada a clientes del rubro gas/agua/instalaciones.  
Este repositorio expone **solo el MVP de frontend y lógica en el navegador**, diseñado para mostrar la arquitectura, el dominio y la experiencia de usuario **sin exponer datos sensibles ni infraestructura privada** de la solución en producción.

---

### 🎯 Objetivo funcional

- **Digitalizar el flujo completo de trabajo** de un contratista:
  - Relevamiento de instalaciones.
  - Armado de presupuestos.
  - Gestión de cobros y recibos.
  - Historial documental por cliente (PDFs).
- **Proveer una UI usable para personas no técnicas**, optimizada para móvil y escritorio.
- **Mantener trazabilidad**: cada instalación/presupuesto/recibo queda asociado al cliente y al momento de generación.

---

### ✨ Funcionalidades principales

- **Autenticación**:
  - Pantalla de login con protección por contraseña.
  - Manejo de sesión en el frontend.

    <img src="screnshots/login.jpeg" alt="Login" width="180" />
- **Gestión de clientes**:
  - Alta, edición y eliminación de clientes.
  - Búsqueda por nombre/dirección.
  - Historial de PDFs asociados (instalaciones, presupuestos, recibos).

    <img src="screnshots/cli.jpeg" alt="Clientes" width="180" />
    <img src="screnshots/edit.jpeg" alt="Edición de cliente" width="180" />
- **Instalaciones**:
  - Selección de tipo de instalación (gas, agua, cloaca, etc.).
  - Planilla de materiales basada en un catálogo estructurado (`materials.js`).
  - Control de cantidades y resumen por instalación.
  - Generación de PDF profesional de la instalación.

    <img src="screnshots/ins.jpeg" alt="Instalaciones" width="180" />
- **Presupuestos**:
  - Catálogo de trabajos por categoría (`budgetWorks.js`).
  - Carga de ítems y montos por cliente.
  - Seguimiento de estado de cada presupuesto (total, pagado, pendiente).
  - Asociación de presupuestos a clientes y generación de PDF.

    <img src="screnshots/pre.jpeg" alt="Presupuestos" width="180" />
- **Recibos y pagos**:
  - Registro de pagos asociados a presupuestos.
  - Cálculo automático de saldo pendiente.
  - Emisión de recibos en PDF vinculados al cliente y al presupuesto.

    <img src="screnshots/rec.jpeg" alt="Recibos" width="180" />
- **Gestión de PDFs**:
  - Plantillas diferenciadas para instalaciones, presupuestos y recibos.
  - Logo, encabezado, cuerpo tabular y pie con datos relevantes.
  - Almacenamiento de metadatos de PDFs por cliente (tipo, fecha, nombre de archivo).

    <img src="screnshots/share.jpeg" alt="Compartir PDF en mobile" width="180" />
- **UX / UI**:
  - Diseño **mobile-first** con Tailwind CSS.
  - Componentes reutilizables (header, footer, modales, formularios, tarjetas).
  - Flujo guiado paso a paso para minimizar errores de carga.

---

### 🧱 Arquitectura de la solución completa

El sistema en producción se basa en una SPA con backend serverless y base de datos administrada:

- **Frontend**
  - Aplicación de una sola página en React 18 con React Router.
  - Manejo de estado con React Hooks y `localStorage` (para el MVP).
  - Generación de PDFs en el cliente con `jspdf` + `html2canvas` y plantillas a medida (`src/utils/pdf`).

- **Backend / API**
  - Funciones serverless desplegadas en Vercel bajo `/api/**`.
  - Endpoints REST para:
    - Autenticación (`/api/auth/login`).
    - CRUD de clientes (`/api/clients/**`).
    - Presupuestos y pagos (`/api/clients/:id/budgets`, `/api/budgets/:id/payments`).
    - Gestión, registro y descarga de PDFs (`/api/pdfs/**`).

- **Base de datos y storage**
  - Supabase como base de datos relacional y almacenamiento de archivos.
  - Persistencia de clientes, presupuestos, pagos y metadatos de PDFs.

- **Autenticación y seguridad**
  - Flujo de login con contraseña que emite un JWT en el backend.
  - Validación de tokens JWT en las rutas protegidas de la API (`requireAuth` en `api/_lib/auth.js`).
  - Uso de variables de entorno para credenciales y secretos (JWT, Supabase).

- **Infraestructura y operaciones**
  - Despliegue del frontend y de las funciones API en Vercel.
  - Rewrites y headers estáticos definidos en `vercel.json` para servir la SPA y aislar las rutas `/api`.
  - Tarea programada externa (cron) en [`https://console.cron-job.org`](https://console.cron-job.org) que realiza un `GET` semanal a la REST API de Supabase para mantener la base de datos activa en el plan Free.

---

### 📁 Alcance de este repositorio (MVP frontend)

En este repo se incluyen:

- **Pantallas principales** (`src/pages/`):
  - `HomePage`, `LoginPage`, `InstallationsPage`, `BudgetsPage`, `ReceiptsPage`, `ClientsPage`.
- **Componentes reutilizables** (`src/components/`):
  - `AppHeader`, `Footer`, `Modal`, `ConfirmModal`, `ShareButton`, etc.
  - Subcarpetas por dominio: `installations/`, `budgets/`, `clients/`.
- **Lógica de dominio en el cliente**:
  - `src/data/materials.js`: catálogo de materiales estructurado por categoría/sección.
  - `src/data/budgetWorks.js`: trabajos por categoría (GAS, AGUA, etc.).
  - `src/utils/clientsStorage.js`: capa de acceso a `localStorage` para clientes, presupuestos, pagos y PDFs.
- **Generación de PDFs** (`src/utils/pdf/`):
  - `config.js`, `header.js`, `footer.js`, `helpers.js`.
  - Plantillas específicas en `templates/` para instalación, presupuesto y recibo.
- **Estilos y branding**:
  - Tailwind configurado (`tailwind.config.js`, `postcss.config.js`).
  - Estilos globales en `src/index.css`.
  - Assets en `public/` (favicon, manifest, etc.).

---

### 🧾 Licencia

El código de este repositorio se publica únicamente con fines de **portfolio y evaluación técnica**.  
Su uso está restringido según lo indicado en el archivo `LICENSE`.