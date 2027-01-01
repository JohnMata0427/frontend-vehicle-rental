# 🚗 Sistema de Gestión de Reserva de Vehículos (Frontend)

Aplicación web administrativa desarrollada con React 19, TypeScript, Vite y Tailwind CSS para gestionar clientes, vehículos y reservas de una flota de alquiler.

![Frontend](https://img.shields.io/badge/Frontend-3b82f6?style=flat-square)
![React](https://img.shields.io/badge/React-19.0-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

---

## 🖼️ Vista previa

![Panel administrativo de gestión de reservas de vehículos](screenshots/admin-reservas.png)

## ✨ Características principales

- **Panel administrativo modular**: Vistas independientes para la gestión CRUD de **Clientes** (`/admin/clientes`), **Vehículos** (`/admin/vehiculos`) y **Reservas** (`/admin/reservas`).
- **Autenticación con JWT y rutas protegidas**: Inicio de sesión mediante `AuthContext`, decodificación de tokens con `jwt-decode` y redirección automática con `PrivateRoute` y `PublicRoute`.
- **Estado organizado por contextos**: Proveedores dedicados (`AuthProvider`, `ClientesProvider`, `VehiculosProvider`, `ReservasProvider`) para cada dominio de la aplicación.
- **Componentes reutilizables**: Tablas dinámicas, formularios, barra de navegación, indicadores de carga y notificaciones en tiempo real con `react-hot-toast`.
- **Listo para despliegue SPA en Vercel**: Incluye `vercel.json` con reglas de reescritura para el enrutamiento del lado del cliente.

## 🛠️ Stack tecnológico

| Tecnología | Uso / Versión |
| --- | --- |
| **React** | Librería de interfaz de usuario (`^19.0.0`) |
| **TypeScript** | Tipado estático (`~5.7.2`) |
| **Vite** | Empaquetador y servidor de desarrollo (`^6.2.0`, `@vitejs/plugin-react-swc`) |
| **Tailwind CSS** | Framework de estilos (`^4.0.9`, `@tailwindcss/vite`) |
| **React Router DOM** | Enrutamiento SPA y rutas protegidas (`^7.2.0`) |
| **jwt-decode** | Lectura y validación de tokens JWT en cliente (`^4.0.0`) |
| **React Hot Toast** | Notificaciones de estado y acciones (`^2.5.2`) |
| **ESLint & Prettier** | Linting y formateo de código (`^9.21.0`) |

## 🏗️ Arquitectura y estructura

```text
frontend-vehicle-rental/
├── public/                        # Archivos estáticos públicos
├── screenshots/
│   └── admin-reservas.png         # Captura de pantalla del panel de reservas
├── src/
│   ├── components/                # Form, Table, NavBar, Loading, ShimmerButton
│   ├── constants/                 # Configuraciones y constantes de módulos
│   ├── contexts/                  # AuthContext, ClientesContext, VehiculosContext, ReservasContext
│   ├── helpers/                   # Funciones auxiliares y utilidades HTTP
│   ├── interfaces/                # Tipos e interfaces TypeScript
│   ├── layouts/                   # AuthLayout y AdminLayout
│   ├── pages/
│   │   ├── auth/LoginPage.tsx     # Página de inicio de sesión
│   │   └── admin/                 # ClientesPage, VehiculosPage, ReservasPage
│   ├── routes/Redirect.tsx        # Guards PrivateRoute y PublicRoute
│   ├── App.tsx                    # Definición de rutas y providers raíz
│   ├── index.css                  # Estilos globales (Tailwind CSS)
│   └── main.tsx                   # Punto de entrada React
├── .env                           # Variable de entorno del backend
├── vercel.json                    # Configuración de rewrites para SPA en Vercel
├── vite.config.ts                 # Configuración de Vite y alias de TypeScript
└── package.json                   # Scripts y dependencias
```

## 🔐 Variables de entorno

Configura el archivo `.env` en la raíz del proyecto:

| Variable | Descripción | Ejemplo |
| --- | --- | --- |
| `VITE_BACKEND_URL` | URL base de la API RESTful de renta de vehículos | `http://localhost:3000/api/v1` |

## 🚀 Instalación y ejecución local

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/JohnMata0427/frontend-vehicle-rental.git
   cd frontend-vehicle-rental
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Configurar variables de entorno:**
   - Ajusta `VITE_BACKEND_URL` en `.env` si deseas apuntar a una instancia local del backend (`http://localhost:3000/api/v1`).

4. **Ejecutar el servidor de desarrollo:**
   ```bash
   npm run dev
   ```

5. **Compilar para producción y verificar linting:**
   ```bash
   npm run lint
   npm run build
   npm run preview
   ```

## 🔗 Proyectos relacionados

- [backend-vehicle-rental](https://github.com/JohnMata0427/backend-vehicle-rental) — API RESTful en Node.js, Express, MongoDB y JWT que provee la lógica de negocio y persistencia de este sistema.

---

## 👤 Autor

- **John Mata** — [@JohnMata0427](https://github.com/JohnMata0427)
