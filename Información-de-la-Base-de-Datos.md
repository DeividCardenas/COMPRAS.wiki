# 📦 Esquema de Base de Datos – Prisma ORM

Este documento describe la estructura de la base de datos modelada en Prisma para el proyecto. A continuación se detallan los modelos, sus relaciones y campos principales.

---

## 🧑‍💼 Modelo `Usuario`

Representa a un usuario del sistema.

| Campo        | Tipo     | Descripción                                   |
|--------------|----------|-----------------------------------------------|
| id_usuario   | Int      | Identificador único del usuario.              |
| username     | String   | Nombre de usuario (único).                    |
| email        | String   | Correo electrónico del usuario (único).       |
| password     | String   | Contraseña en formato cifrado.                |
| id_rol       | Int      | Identificador del rol asignado.               |
| createdAt    | DateTime | Fecha de creación del registro.               |
| updatedAt    | DateTime | Fecha de última actualización del registro.   |

🔗 Relaciones:
- `rol`: Referencia al modelo `Rol`.

---

## 🛡️ Modelo `Rol`

Define un rol o perfil de usuario en el sistema.

| Campo        | Tipo     | Descripción                                    |
|--------------|----------|------------------------------------------------|
| id_rol       | Int      | Identificador único del rol.                   |
| nombre       | String   | Nombre único del rol.                          |
| createdAt    | DateTime | Fecha de creación del registro.                |
| updatedAt    | DateTime | Fecha de última actualización del registro.    |

🔗 Relaciones:
- `usuarios`: Lista de usuarios con este rol.
- `permisos`: Permisos asignados a este rol.

---

## 🔐 Modelo `Permiso`

Representa un permiso individual del sistema.

| Campo        | Tipo     | Descripción                                   |
|--------------|----------|-----------------------------------------------|
| id_permiso   | Int      | Identificador único del permiso.              |
| nombre       | String   | Nombre único del permiso.                     |
| createdAt    | DateTime | Fecha de creación.                            |
| updatedAt    | DateTime | Fecha de última actualización.                |

🔗 Relaciones:
- `roles`: Roles con este permiso.
- `tarifarios`: Tarifarios con este permiso.

---

## 🧩 Modelo `PermisoOnRol`

Tabla intermedia entre `Permiso` y `Rol`.

| Campo        | Tipo     | Descripción                            |
|--------------|----------|----------------------------------------|
| id_rol       | Int      | Identificador del rol.                 |
| id_permiso   | Int      | Identificador del permiso.             |
| createdAt    | DateTime | Fecha de creación.                     |
| updatedAt    | DateTime | Fecha de última actualización.         |

🔗 Relaciones:
- `rol` → `Rol`
- `permiso` → `Permiso`

---

## 🧩 Modelo `PermisoOnTarifario`

Tabla intermedia entre `Permiso` y `Tarifario`, con descripción del permiso.

| Campo        | Tipo     | Descripción                            |
|--------------|----------|----------------------------------------|
| id_permiso   | Int      | Identificador del permiso.             |
| id_tarifario | Int      | Identificador del tarifario.           |
| descripcion  | String   | Descripción contextual del permiso.    |
| createdAt    | DateTime | Fecha de creación.                     |
| updatedAt    | DateTime | Fecha de última actualización.         |

---

## 🏢 Modelo `Empresa`

Empresa que puede tener laboratorios y tarifarios.

| Campo        | Tipo     | Descripción                              |
|--------------|----------|------------------------------------------|
| id_empresa   | Int      | Identificador único de la empresa.       |
| nombre       | String   | Nombre único de la empresa.              |
| createdAt    | DateTime | Fecha de creación.                       |
| updatedAt    | DateTime | Fecha de última actualización.           |

🔗 Relaciones:
- `laboratorios` → `EmpresaOnLaboratorio[]`
- `tarifarios` → `Tarifario[]`

---

## 🔗 Modelo `EmpresaOnLaboratorio`

Asociación entre una empresa y un laboratorio.

| Campo           | Tipo     | Descripción                             |
|------------------|----------|-----------------------------------------|
| id_empresa       | Int      | Empresa relacionada.                    |
| id_laboratorio   | Int      | Laboratorio relacionado.                |
| createdAt        | DateTime | Fecha de creación.                      |
| updatedAt        | DateTime | Fecha de última actualización.          |

---

## 🧪 Modelo `Laboratorio`

Laboratorio que produce productos.

| Campo           | Tipo     | Descripción                              |
|------------------|----------|------------------------------------------|
| id_laboratorio   | Int      | Identificador único.                     |
| nombre           | String   | Nombre del laboratorio.                  |
| createdAt        | DateTime | Fecha de creación.                       |
| updatedAt        | DateTime | Fecha de última actualización.          |

🔗 Relaciones:
- `productos` → `Producto[]`
- `empresas` → `EmpresaOnLaboratorio[]`

---

## 🏥 Modelo `EPS`

Entidad Promotora de Salud.

| Campo        | Tipo     | Descripción                              |
|--------------|----------|------------------------------------------|
| id_eps       | Int      | Identificador único.                     |
| nombre       | String   | Nombre de la EPS.                        |
| createdAt    | DateTime | Fecha de creación.                       |
| updatedAt    | DateTime | Fecha de última actualización.           |

🔗 Relaciones:
- `tarifarios`: Tarifarios asignados a esta EPS.

---

## 📄 Modelo `Tarifario`

Define tarifas asociadas a una EPS o empresa.

| Campo         | Tipo     | Descripción                                |
|---------------|----------|--------------------------------------------|
| id_tarifario  | Int      | Identificador único del tarifario.         |
| nombre        | String   | Nombre del tarifario.                      |
| id_eps        | Int?     | EPS relacionada (opcional).                |
| id_empresa    | Int?     | Empresa relacionada (opcional).            |
| createdAt     | DateTime | Fecha de creación.                         |
| updatedAt     | DateTime | Fecha de última actualización.            |

🔗 Relaciones:
- `productos`: Productos tarifados.
- `permisos`: Permisos asociados.

---

## 💸 Modelo `TarifarioOnProducto`

Relación entre producto y tarifario, con precios.

| Campo           | Tipo     | Descripción                              |
|------------------|----------|------------------------------------------|
| id_tarifario     | Int      | Identificador del tarifario.             |
| id_producto      | Int      | Identificador del producto.              |
| precio           | Int      | Precio total.                            |
| precio_unidad    | Int      | Precio por unidad.                       |
| precio_empaque   | Int      | Precio por empaque.                      |
| createdAt        | DateTime | Fecha de creación.                       |
| updatedAt        | DateTime | Fecha de última actualización.           |

---

## 💊 Modelo `Producto`

Producto farmacéutico gestionado en el sistema.

| Campo               | Tipo     | Descripción                                  |
|----------------------|----------|----------------------------------------------|
| id_producto          | Int      | Identificador único del producto.            |
| cum                  | String   | Código Único de Medicamento (único).         |
| descripcion          | String   | Descripción del producto.                    |
| concentracion        | String   | Concentración del medicamento.               |
| presentacion         | String   | Forma de presentación (tableta, jarabe, etc).|
| registro_sanitario   | String   | Registro sanitario del INVIMA (único).       |
| id_laboratorio       | Int      | Laboratorio fabricante.                      |
| precio_unidad        | Decimal  | Precio por unidad.                           |
| precio_presentacion  | Decimal  | Precio por presentación.                     |
| iva                  | Decimal  | Impuesto aplicado.                           |
| regulacion           | String?  | Tipo de regulación si aplica.                |
| codigo_barras        | String   | Código de barras (único).                    |
| createdAt            | DateTime | Fecha de creación.                           |
| updatedAt            | DateTime | Fecha de última actualización.               |

---

> 📝 **Nota:** Todos los modelos incluyen `createdAt` y `updatedAt` para llevar control de cambios en los registros.

---

