# Red de Artesanías

Plataforma web para dar a conocer los emprendimientos artesanales de la zona rural de Buenaventura (Corregimiento 8, San Marcos) y ayudar a los artesanos a llevar inventario, costos y tareas del taller.

Proyecto de la asignatura Formulación de Proyectos, Ingeniería de Sistemas, Universidad del Pacífico.

## Qué incluye

- **Vitrina pública:** catálogo, detalle de cada pieza con su historia, emprendimientos y botón de contacto por WhatsApp.
- **Panel del artesano:** perfil, productos con fotos, inventario, costos con precio sugerido y tareas del taller.
- **Ayuda** y textos legales (Ley 1581 de 2012).

## Tecnologías

- **Frontend:** HTML, CSS y JavaScript puro, sin build. Carpeta `frontend/`.
- **Backend:** Python con Flask. Carpeta `backend/`.
- **Datos:** archivos JSON en `backend/datos/` y fotos en `backend/uploads/`. No usa base de datos.

## Requisitos

- Python 3.10 o superior
- VS Code con la extensión **Live Server**

## Cómo ejecutarlo

Necesitas dos cosas encendidas a la vez.

**1. Backend** (primera terminal):

```powershell
cd backend
python -m pip install -r requirements.txt
python app.py
```

Queda en `http://localhost:5000`.

**2. Frontend:** en VS Code, clic derecho sobre `frontend/index.html` y **Open with Live Server**. Queda en `http://127.0.0.1:5500`.

Para probar, crea una cuenta en **Soy artesano > Crear cuenta**.

## Estructura

```
backend/
  app.py            arranque y configuración
  rutas/            endpoints (auth, perfil, productos, inventario, costos, taller, fotos)
  servicios/        reglas de negocio (costo y precio sugerido)
  repositorio/      única capa que lee y escribe archivos
  datos/            "base de datos" en JSON
  uploads/          fotos subidas
frontend/
  *.html            páginas públicas
  panel/            zona privada del artesano
  css/main.css      estilos, con la paleta en variables al inicio
  js/api.js         único archivo que habla con el backend
  js/ui.js          menú, pie de página, avisos y formularios
  js/paginas/       un archivo por página
  data/             datos de ejemplo para el modo mock
  legal/            privacidad y términos
```

## Cambiar a una base de datos

Toda la lectura y escritura pasa por `backend/repositorio/json_repo.py`. Para usar una base de datos, se reemplaza esa clase manteniendo los mismos métodos (`listar`, `filtrar`, `obtener`, `crear`, `actualizar`, `eliminar`). Las rutas y el frontend no cambian.

## Modo mock

En `frontend/js/api.js`, con `USE_MOCK = true`, el catálogo y los emprendimientos se leen de `frontend/data/` sin necesitar el backend. El panel siempre necesita el backend.

## Personalizar

- **Colores y tipografías:** primeras variables de `:root` en `frontend/css/main.css`.
- **Foto del hero:** variable `--hero-bg` en `main.css` (instrucción en el comentario).
- **Fotos reales:** guárdalas en `frontend/assets/img/`.
- **Datos legales:** reemplaza `Zeneida Ramos Portocarrero, Issac Mauricio Caicedo Arroyo y Yeimy Alexandra Berrio Gonzalez` y `redartesanias.buenaventura@gmail.com` en `frontend/js/ui.js` y en `frontend/legal/`.

## Antes de publicar

- Define la variable de entorno `SECRET_KEY` con un valor largo y aleatorio.
- Define `PRODUCCION=1` y sirve todo por HTTPS.
- Define `FRONTEND_ORIGINS` con la dirección real de la página.
- Borra los datos de prueba de `backend/datos/` y las fotos de `backend/uploads/`.
- Usa un servidor de producción (por ejemplo gunicorn o waitress) en lugar de `python app.py`.

## Pendientes conocidos

- Límite de intentos de inicio de sesión y protección CSRF.
- Recuperación de contraseña.
- Paginación del catálogo si crece mucho.
