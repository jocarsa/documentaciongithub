

# 🗂️ Gestión de Clientes con SQLite

Programa sencillo en **Python** para gestionar una base de datos de clientes.  
Permite **insertar nuevos clientes** y **ver la lista de clientes existentes**, almacenando los datos en una base de datos SQLite.

---

## 📋 Descripción

Este script crea (si no existe) una base de datos llamada `clientes.db` con una tabla `clientes` que contiene los siguientes campos:

| Campo | Tipo | Descripción |
|-------|------|--------------|
| `id` | INTEGER (PK, AUTOINCREMENT) | Identificador único del cliente |
| `nombre` | TEXT | Nombre del cliente |
| `edad` | INTEGER | Edad del cliente |
| `email` | TEXT (UNIQUE) | Correo electrónico del cliente |

El usuario puede elegir entre añadir un nuevo cliente o visualizar los ya registrados.

---

## 🧠 Funcionalidades

✅ Crear la tabla `clientes` automáticamente si no existe.  
✅ Insertar nuevos registros mediante consola.  
✅ Mostrar todos los clientes almacenados en la base de datos.  
✅ Guardar los cambios de forma persistente con `commit()`.

---

## 💻 Uso

### 1. Clonar el repositorio

```bash
git clone https://github.com/jocarsa/documentaciongithub.git
cd documentaciongithub
````

### 2. Ejecutar el programa

Asegúrate de tener **Python 3** instalado.

```bash
python3 clientes.py
```

### 3. Interactuar con el menú

El programa mostrará un menú en consola:

```
Seleccione una opción:
1. Añadir cliente
2. Ver clientes
```

Ejemplo de uso:

```
Seleccione una opción:
1. Añadir cliente
2. Ver clientes
Opción (1/2): 1
Nombre: Ana Pérez
Edad: 30
Email: ana@example.com
Cliente añadido exitosamente.
¿Desea realizar otra operación? (s/n): s
```

---

## 🧩 Estructura del proyecto

```
documentaciongithub/
│
├── clientes.py        # Código principal del programa
├── clientes.db        # Base de datos SQLite (se genera al ejecutar el script)
└── README.md          # Este archivo
```

---

## ⚙️ Dependencias

No se requieren librerías externas.
El programa utiliza únicamente el módulo estándar `sqlite3` de Python.

---

## 🧑‍💻 Autor

**José Vicente Carratalá Sanchis**
[🌐 Web](https://www.josevicentecarratala.com) · [🐙 GitHub](https://github.com/jocarsa)

---

## 🪪 Licencia

Este proyecto se distribuye bajo la licencia **MIT**.
Puedes usarlo, modificarlo y redistribuirlo libremente, siempre citando al autor original.

---

⭐ Si este proyecto te resulta útil, considera darle una estrella en GitHub.

```

---


