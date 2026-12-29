# Blog Django

Proyecto web desarrollado con Django como continuación del blog de consola en Python, con interfaz navegable, ORM con SQLite, panel administrativo y renderizado dinámico de publicaciones.

## Descripción

Aplicación web construida sobre la base de `blog_project` y la app `posts` (configurada en español `es-ar` y zona horaria `America/Argentina/Buenos_Aires`). Implementa el flujo MVT con layout base, navegación, modelo `Post` gestionado desde el admin y consulta ORM para mostrar publicaciones en el template.

## Aplicaciones y estructura principal

  - `posts`: aplicación principal del blog.
  - Modelo en `posts/models.py` (`Post` con `titulo`, `contenido`, `autor`, `fecha_creacion`, `estado` y `__str__`).
  - Admin en `posts/admin.py` (`PostAdmin` heredando de `admin.ModelAdmin`).
  - Vistas en `posts/views.py` (`inicio`, `acerca` y `lista_posts`) usando `render()` y el ORM.
  - Rutas en `posts/urls.py`, conectadas desde `blog_project/urls.py` con `include()`.
  - Templates en `posts/templates/posts/`: `base.html`, `inicio.html`, `acerca.html` y `lista_posts.html`.
  - Estilos en `posts/static/posts/css/estilos.css`.

## Rutas disponibles

- `/` — Página de inicio.
- `/acerca/` — Página "Acerca de".
- `/posts/` — Listado dinámico de publicaciones con estado `publicado` (ordenadas por fecha de creación descendente).
- `/admin/` — Panel de administración de Django.

## Instalación y ejecución

1. Clonar el repositorio:
   `git clone https://github.com/Sebarugiero1995/blog_django.git`
2. Entrar a la carpeta del proyecto:
   `cd blog_django`
3. Crear y activar el entorno virtual (Windows PowerShell):
   `python -m venv venv` y `.\venv\Scripts\Activate.ps1`
4. Instalar dependencias:
   `pip install -r requirements.txt`
5. Aplicar migraciones (crea `db.sqlite3` en local, ignorado por `.gitignore`):
   `python manage.py makemigrations`
   `python manage.py migrate`
6. Crear un superusuario para entrar al panel admin:
   `python manage.py createsuperuser`
7. Ejecutar el servidor de desarrollo:
   `python manage.py runserver`
8. Cargar publicaciones en `http://127.0.0.1:8000/admin/` (al menos 3 con distintos estados) y revisar `http://127.0.0.1:8000/posts/`, `/` y `/acerca/`.