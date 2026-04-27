# Portfolio de Fotografía y Video

Repositorio base para publicar tu portafolio web en Vercel usando GitHub.

## Estructura

- `index.html`: página principal del portafolio.
- `styles.css`: estilos del sitio.
- `script.js`: JS básico (año dinámico en footer).
- `img/`: carpeta para tus fotografías.
- `vid/`: carpeta para tus videos.

## Personalización rápida

1. Cambia `Tu Nombre`, correo y redes en `index.html`.
2. Reemplaza los archivos dentro de `img/` por tus fotos.
3. Agrega tus videos MP4 en `vid/` (por ejemplo `video-01.mp4`, `video-02.mp4`).
4. Si cambias nombres de archivos, actualiza las rutas en `index.html`.

## Subir a GitHub

```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
git push -u origin main
```

## Deploy en Vercel

1. Entra a https://vercel.com/new
2. Importa tu repositorio de GitHub.
3. Vercel detectará el proyecto como sitio estático.
4. Haz clic en **Deploy**.

Cada push a `main` disparará un nuevo deploy automático.
