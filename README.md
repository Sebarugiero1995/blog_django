# Blog Django

Proyecto web desarrollado con Django como continuación del blog de consola en Python, con interfaz navegable, ORM con SQLite, panel administrativo, CRUD completo de publicaciones y soporte para carga de imágenes.

## Descripción

Aplicación web construida sobre la base de `blog_project` y la app `posts` (configurada en español `es-ar` y zona horaria `America/Argentina/Buenos_Aires`). Implementa el flujo MVT con layout base, navegación, modelo `Post` con campo opcional de imagen (`ImageField`), formulario `PostForm` (`ModelForm`), vistas CRUD desde la interfaz web y configuración de archivos media en desarrollo.

## Aplicaciones y estructura principal

- `posts`: aplicación principal del blog.
- Modelo en `posts/models.py` (`Post` con `titulo`, `contenido`, `autor`, `fecha_creacion`, `estado`, `imagen` opcional con `upload_to='posts/'` y `__str__`).
- Formularios en `posts/forms.py` (`PostForm` heredando de `forms.ModelForm` con `titulo`, `contenido`, `autor`, `estado` e `imagen`).
- Admin en `posts/admin.py` (`PostAdmin` heredando de `admin.ModelAdmin`).
- Vistas en `posts/views.py` (`inicio`, `acerca`, `lista_posts`, `detalle_post`, `crear_post`, `editar_post` y `eliminar_post`, procesando `request.FILES` en creación y edición).
- Rutas en `posts/urls.py`, conectadas desde `blog_project/urls.py` con `include()`, además de servir archivos media en desarrollo cuando `DEBUG` está activo.
- Templates en `posts/templates/posts/`: `base.html`, `inicio.html`, `acerca.html`, `lista_posts.html`, `detalle_post.html`, `post_form.html` y `post_confirm_delete.html`.
- Estilos en `posts/static/posts/css/estilos.css`.
- Archivos media en `media/posts/` (generados al subir imágenes desde el sitio o el admin).

## Operaciones CRUD disponibles

- **Crear (`Create`)**: alta de publicaciones desde `/posts/crear/` con carga opcional de imagen.
- **Leer (`Read`)**: listado en `/posts/` y vista individual en `/posts/<pk>/` mostrando imagen si existe.
- **Actualizar (`Update`)**: edición de contenido, estado y reemplazo de imagen en `/posts/<pk>/editar/`.
- **Eliminar (`Delete`)**: borrado con pantalla de confirmación previa en `/posts/<pk>/eliminar/`.

## Configuración de imágenes y media

- **Dependencia instalada**: `Pillow` (agregada a `requirements.txt` mediante `pip install Pillow` y `pip freeze > requirements.txt`) para soportar `ImageField`.
- **Ajustes en `blog_project/settings.py`**: `MEDIA_URL = '/media/'` y `MEDIA_ROOT = BASE_DIR / 'media'`.
- **Servicio en desarrollo (`blog_project/urls.py`)**: se expone `MEDIA_URL` apuntando a `MEDIA_ROOT` solo en modo desarrollo para visualizar las imágenes en el navegador.
- **Formulario**: `post_form.html` utiliza `enctype="multipart/form-data"` para enviar archivos al servidor.

## Rutas disponibles

- `/` — Página de inicio.
- `/acerca/` — Página "Acerca de".
- `/posts/` — Listado dinámico de publicaciones con estado `publicado` (ordenadas por fecha de creación descendente).
- `/posts/crear/` — Formulario para crear una nueva publicación (con o sin imagen).
- `/posts/<pk>/` — Detalle de una publicación (título, contenido, autor, estado e imagen si existe).
- `/posts/<pk>/editar/` — Formulario para editar una publicación y actualizar su imagen.
- `/posts/<pk>/eliminar/` — Confirmación y eliminación de una publicación.
- `/admin/` — Panel de administración de Django.

## Instalación y ejecución

- **Requisitos previos**: Python **3.12+** (necesario para `Django==6.1.3`).

1. Clonar el repositorio:
   `git clone https://github.com/Sebarugiero1995/blog_django.git`
2. Entrar a la carpeta del proyecto:
   `cd blog_django`
3. Crear y activar el entorno virtual con Python 3.12+ (Windows PowerShell):
   `python -m venv venv` y `.\venv\Scripts\Activate.ps1`
4. Instalar dependencias (incluye Django y `Pillow`):
   `pip install -r requirements.txt`
5. Aplicar migraciones (crea `db.sqlite3` en local, ignorado por `.gitignore`):
   `python manage.py makemigrations`
   `python manage.py migrate`
6. Crear un superusuario para entrar al panel admin (opcional):
   `python manage.py createsuperuser`
7. Ejecutar el servidor de desarrollo:
   `python manage.py runserver`

## Cómo probar el CRUD y la carga de imágenes

1. Entrar a `http://127.0.0.1:8000/posts/crear/`, completar los campos, seleccionar una imagen, dejar el estado en `publicado` y guardar.
2. Verificar que la imagen se guarde en `media/posts/` y se muestre en `/posts/` y en `/posts/<pk>/`.
3. Crear un segundo post sin imagen y comprobar que el listado y el detalle renderizan sin errores.
4. Entrar a `/posts/<pk>/editar/`, cambiar texto o reemplazar la imagen y confirmar la redirección al detalle.
5. Entrar a `/posts/<pk>/eliminar/`, confirmar en la pantalla de borrado y verificar la redirección a `/posts/`.