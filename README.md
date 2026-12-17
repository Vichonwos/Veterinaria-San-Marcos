# 🐾 Veterinaria San Marcos — Plataforma Web Full-Stack

Plataforma web integral desarrollada para la **Evaluación Final Transversal (EFT)** de la asignatura **DSY1104 – Desarrollo Fullstack II (Duoc UC)**. Permite la comercialización de medicamentos y artículos veterinarios, gestión de carrito de compras con emisión de boletas, agendamiento de citas médicas, consulta de fichas clínicas y administración centralizada de inventario y usuarios.

---

## 🌐 Despliegue en AWS EC2

El sistema se encuentra desplegado en una instancia **AWS EC2 (Ubuntu 24.04)** utilizando **Nginx** como proxy inverso, **systemd** (`veterinaria.service`) para la persistencia del backend y **MySQL** como base de datos relacional.

* **URL Pública (Frontend):** [http://32.192.70.67](http://32.192.70.67)
* **Documentación API (Swagger UI):** [http://32.192.70.67/swagger-ui/index.html](http://32.192.70.67/swagger-ui/index.html)

---

## 🏗️ Arquitectura y Tecnologías

* **Frontend (`frontend/`):** React + Vite + Bootstrap. Compilado en `frontend/dist` y servido por Nginx en el puerto `80`.
* **Proxy Inverso:** Nginx en puerto `80` (redirige `/api/` y `/swagger-ui/` hacia `http://127.0.0.1:8080`).
* **Backend (`backend/`):** Java + Spring Boot + Spring Security (JWT) + Spring Data JPA / Hibernate + OpenAPI (Swagger UI). Ejecutándose en el puerto `8080`.
* **Base de Datos:** MySQL (`tienda_db`) en el puerto `3306`.
* **Testing:** Vitest para pruebas unitarias en el frontend (`frontend/src/services/dataService.test.js`).

---

## 👥 Perfiles de Acceso y Credenciales de Prueba

La base de datos cuenta con usuarios precargados para validar los distintos niveles de autorización:

| Perfil / Rol | Correo Electrónico | Contraseña | Permisos Principales |
| :--- | :--- | :--- | :--- |
| **ADMIN** | `admin@veterinaria.cl` | `admin123` | Acceso total: CRUD de productos, categorías, usuarios/roles y visualización de boletas. |
| **VENDEDOR** | `vendedor@veterinaria.cl` | `vendedor123` | Consulta de inventario de productos, precios/ofertas y listado de boletas emitidas. |
| **CLIENTE** | `cliente@veterinaria.cl` | `cliente123` | Tienda, carrito de compras, emisión de boletas, solicitud de citas y fichas clínicas. |
| **Visitante** | *Sin autenticación* | *N/A* | Navegación por el catálogo de productos, filtros y registro de nueva cuenta `CLIENTE`. |

---

## 🗄️ Modelo de Base de Datos (`tienda_db`)

La base de datos relacional en MySQL está compuesta por 5 tablas principales:

* `usuario`: Cuentas de usuario y roles (`ADMIN`, `VENDEDOR`, `CLIENTE`).
* `categoria`: Clasificación de medicamentos y productos veterinarios.
* `producto`: Catálogo de 22 productos con precio, stock e indicador de oferta.
* `boleta`: Cabecera de las órdenes de compra emitidas por los clientes.
* `detalle_boleta`: Detalle de ítems incluidos en cada boleta (cantidad y precio unitario).

---

## 🔌 Principales Endpoints REST (`/api/v1`)

| Módulo | Método | Endpoint | Acceso | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| **Autenticación** | `POST` | `/api/v1/auth/login` | Público | Valida credenciales y retorna el token JWT. |
| **Autenticación** | `POST` | `/api/v1/auth/register` | Público | Registra una nueva cuenta con rol `CLIENTE`. |
| **Categorías** | `GET` | `/api/v1/categorias` | Público | Lista todas las categorías disponibles. |
| **Categorías** | `POST` / `PUT` / `DELETE` | `/api/v1/categorias` (`/{id}`) | `ADMIN` (JWT) | Gestión CRUD de categorías. |
| **Productos** | `GET` | `/api/v1/productos` (`/{id}`) | Público | Obtiene el catálogo completo o detalle de un producto. |
| **Productos** | `POST` / `PUT` / `DELETE` | `/api/v1/productos` (`/{id}`) | `ADMIN` (JWT) | Gestión CRUD del inventario de productos. |
| **Boletas** | `POST` | `/api/v1/boletas` | Autenticado (JWT) | Emite una boleta y descuenta stock en MySQL. |
| **Boletas** | `GET` | `/api/v1/boletas` | `ADMIN` / `VENDEDOR` | Consulta el historial de boletas emitidas. |

---

## 🧪 Ejecución de Pruebas Unitarias (Frontend)

Para ejecutar las pruebas unitarias configuradas con **Vitest**:

```bash
cd frontend
npx vitest run --environment=node
