# Task Management App

Aplicación web para gestión de tareas con autenticación de usuarios. Permite crear, actualizar, marcar como completadas y eliminar tareas. Proyecto desarrollado con **React**, **TailwindCSS** en el frontend y **Node.js / Express / Sequelize / PostgreSQL** en el backend.

---

## Demo

losineto por falta de imagene spor que no me dio , ya que me dio problema  a la hora de hacer un vusal simple antes de que explote por el backend teine mucho margen de mejora

- Interfaz limpia y modular.
- Dashboard con tareas: "Sin iniciar" y "Completadas".
- Botón de logout.
- Registro e inicio de sesión.

---

## Tecnologías

- **Frontend:** React, TailwindCSS, React Router.
- **Backend:** Node.js, Express, Sequelize, PostgreSQL.
- **Gestión de autenticación:** JWT.
- **Testing / API:** Postman para pruebas de endpoints.

---

## Instalación

### 1. Clonar repositorio

```bash
git clone https://github.com/usuario/task-management-app.git
cd task-management-app
```

---

### 2. Configurar PostgreSQL

#### Opción 1: Chocolatey (Windows)

1. Instalar Chocolatey (si no lo tienes):

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; `
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; `
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

2. Instalar PostgreSQL:

```powershell
choco install postgresql -y
```

3. Verificar:

```powershell
psql --version
```

4. Crear usuario y base de datos:

```sql
CREATE DATABASE lab3;
CREATE USER labuser WITH PASSWORD 'labpassword';
GRANT ALL PRIVILEGES ON DATABASE lab3 TO labuser;
```

#### Opción 2: Instalador oficial

1. Descargar: [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/)
2. Configurar usuario y contraseña.
3. Crear base de datos `lab3` con usuario `labuser`.

---

### 3. Configurar backend

1. Instalar dependencias:

```bash
cd backend
npm install
```

2. Crear archivo `.env` en la carpeta `backend`:

```env
DB_HOST=localhost
DB_USER=labuser
DB_PASSWORD=labpassword
DB_NAME=lab3
DB_PORT=5432
JWT_SECRET=tu_secreto
```

3. Ejecutar backend:

```bash
npm run dev
```

Servidor corriendo en `http://localhost:4000`.

---

### 4. Configurar frontend

1. Instalar dependencias:

```bash
cd frontend
npm install
```

2. Ejecutar frontend:

```bash
npm run dev
```

Aplicación corriendo en `http://localhost:5173`.

---

## Uso

1. Ir a `/login` para iniciar sesión o `/register` para crear un nuevo usuario.
2. Crear tareas, marcar como completadas o eliminarlas.
3. Ver contadores de tareas "Sin iniciar" y "Completadas".
4. Botón de logout para cerrar sesión.

---

## Estructura del proyecto

```
frontend/
  ├─ src/
  │   ├─ components/
  │   │   ├─ LoginForm.jsx
  │   │   ├─ RegisterForm.jsx
  │   │   ├─ TaskList.jsx
  │   │   └─ TaskBoard.jsx
  │   ├─ services/
  │   │   ├─ authService.js
  │   │   └─ taskService.js
  │   └─ App.jsx
  backend/
  ├─ src/
  │   ├─ controllers/
  │   ├─ models/
  │   ├─ routes/
  │   ├─ config/
  │   │   └─ database.js
  │   └─ index.js
```

---

## Seguridad y validaciones

- Backend con **JWT** para autenticación.
- Validación de campos en frontend: título obligatorio al crear tareas.
- Protegidas las rutas privadas en frontend con `<PrivateRoute>`.
- Todas las peticiones al backend verifican token.
- Pruebas realizadas con **Postman** para login, registro, CRUD de tareas.

---

## Mejoras visuales

- Dashboard centrado con **marco blanco**, sombra y bordes redondeados.
- Inputs y botones con colores diferenciados:
  - Azul: agregar tarea
  - Rojo: eliminar / logout
  - Verde: registrar usuario
- Contadores visuales para "Sin iniciar" y "Completadas".
- Tareas completadas aparecen con **line-through** y color gris.

---

## Notas

- Solo se muestran las listas de tareas "Sin iniciar" y "Completadas".
- Registro y login redirigen automáticamente al dashboard.
- Proyecto modular y fácil de extender para nuevas funcionalidades.

---

## Licencia

Este proyecto es **open source**.

