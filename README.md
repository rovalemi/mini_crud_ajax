# Mini CRUD AJAX — PHP + Fetch + JSON (Sin Base de Datos)

Este proyecto implementa un pequeño sistema **CRUD (Crear, Leer, Actualizar y Eliminar)** usando:

- **PHP** como API backend (sin base de datos, usando un archivo `.json`)
- **JavaScript (fetch API)** para comunicación AJAX sin recargar la página
- **HTML + CSS** para la interfaz
- **JSON** como almacenamiento local en `/src/data.json`

El objetivo es demostrar cómo conectar un frontend ligero con una mini API en PHP usando `fetch()`.

---

## 🚀 Características principales

✅ Listado dinámico de usuarios  
✅ Crear usuarios sin recargar la página  
✅ Editar usuarios cargando sus datos en el formulario  
✅ Eliminar usuarios con confirmación  
✅ Validaciones en frontend y backend  
✅ Almacenamiento persistente en archivo `.json`  
✅ Interfaz accesible y sin dependencias externas  
✅ Código comentado línea por línea para aprender

---

## 📁 Estructura del proyecto

```text
/
mini_crud_ajax/
│
├─ .vscode/
│ ├─ extensions.json
│ └─ settings.json
│
├─ docker/
│ └─ apache.conf
│
├─ src/
│ ├─ index.php
│ ├─ index_ajax.html
│ ├─ api.php
│ ├─ data.json
│ └─ assets/
│ ├─ css/
│ │ └─ styles.css
│ └─ js/
│ └─ main.js
│
├─ .dockerignore
├─ docker-compose.yml
└─ Dockerfile
└─ README.md
```
---

## ⚙️ ¿Cómo funciona el backend?

El archivo `api.php` funciona como un **endpoint REST simplificado**, recibiendo acciones mediante `GET` o `POST`.

### Endpoints disponibles

| Acción | Método | URL                            | Descripción |
|--------|---------|--------------------------------|-------------|
| list   | GET     | `/api.php?action=list`         | Devuelve todos los usuarios |
| create | POST    | `/api.php?action=create`       | Crea un nuevo usuario |
| update | POST    | `/api.php?action=update`       | Edita un usuario existente |
| delete | POST    | `/api.php?action=delete`       | Elimina un usuario |

### Formato de datos

Los datos se guardan en:

/src/data.json

Con una estructura como:

```json
[
  {
    "nombre": "Ana Pérez",
    "email": "ana@example.com"
  }
]
```

---

## 🧠 Funcionamiento del frontend (main.js)
### El archivo /assets/js/main.js:

- Obtiene los usuarios al cargar la página.
- Envía formularios mediante fetch().
- Actualiza la tabla sin recargar.
- Bloquea botones mientras se espera una respuesta.
- Sanitiza el texto para evitar XSS.
- Cambia entre modo crear y modo editar.

### Flujo del modo edición

1. El usuario pulsa “Editar”.
2. Se cargan los datos en el formulario.
3. Se oculta el botón Agregar usuario.
4. Se muestra Guardar cambios.
5. Al guardar:
    - Se hace un POST a action=update
    - Se refresca la tabla
    - El formulario vuelve al modo creación