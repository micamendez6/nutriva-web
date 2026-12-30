# Nutriva · web

Sitio estático de una sola página (index.html) con rutas por hash (#/app, #/premium, etc.).
No necesita build: en Vercel usa "Framework Preset: Other", sin Build Command y con la raíz del proyecto como Output Directory.

## Publicar con la CLI
    npm i -g vercel
    cd nutriva-web
    vercel --prod

## Publicar desde GitHub
Sube esta carpeta a un repositorio, impórtalo en vercel.com/new y deja todo por defecto.
