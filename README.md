# Blog Django

Proyecto web desarrollado con Django como continuación del blog de consola en Python, con su primera interfaz navegable mediante rutas, vistas, herencia de templates y archivos estáticos.

## Descripción

Aplicación web construida sobre la base de `blog_project` y la app `posts` (configurada en español `es-ar` y zona horaria `America/Argentina/Buenos_Aires`). Implementa el flujo MVT inicial con layout base, páginas de navegación y estilos CSS propios.

## Aplicaciones y estructura principal

- `posts`: aplicación principal del blog.
  - Vistas en `posts/views.py` (`inicio` y `acerca`) usando `render()`.
  - Rutas en `posts/urls.py`, conectadas desde `blog_project/urls.py` con `include()`.
  - Templates en `posts/templates/posts/`: `base.html`, `inicio.html` y `acerca.html`.
  - Estilos en `posts/static/posts/css/estilos.css`.

## Rutas disponibles

- `/` — Página de inicio.
- `/acerca/` — Página "Acerca de".

## Instalación y ejecución

1. Clonar el repositorio:
   `git clone https://github.com/Sebarugiero1995/blog_django.git`
2. Entrar a la carpeta del proyecto:
   `cd blog_django`
3. Crear y activar el entorno virtual (Windows PowerShell):
   `python -m venv venv` y `.\venv\Scripts\Activate.ps1`
4. Instalar dependencias:
   `pip install -r requirements.txt`
5. Ejecutar el servidor de desarrollo:
   `python manage.py runserver`
6. Abrir en el navegador `http://127.0.0.1:8000/` (y `/acerca/` para probar la navegación).