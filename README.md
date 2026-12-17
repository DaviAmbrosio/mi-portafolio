# Portafolio personal — David Alejandro Ambrosio Anaya

Proyecto académico para Fundamentos de Programación. Incluye HTML, CSS y JavaScript sin frameworks.

## Estructura

- `index.html`: contenido y estructura.
- `style.css`: diseño responsive y estilos.
- `script.js`: menú móvil, animaciones y navegación.
- `assets/foto-perfil.jpg`: fotografía personal.

## Git

Abre Terminal > New Terminal en VS Code y ejecuta:

```bash
git init
git add .
git commit -m "Portafolio inicial"
git status
```

## GitHub

1. Crea un repositorio llamado `mi-portafolio` en GitHub.
2. No marques la opción de agregar README, licencia ni `.gitignore` (el proyecto ya tiene README).
3. Copia la URL HTTPS del repositorio y ejecuta, reemplazando la URL:

```bash
git remote add origin https://github.com/TU-USUARIO/mi-portafolio.git
git branch -M main
git push -u origin main
```

## Publicar con GitHub Pages (alternativa sencilla)

1. En GitHub abre el repositorio.
2. Entra a **Settings > Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/ (root)`.
5. Pulsa **Save** y espera a que GitHub genere la URL pública.

También puedes usar Vercel o Netlify importando el repositorio y manteniendo la configuración predeterminada para un sitio estático.

## Capturas que debes guardar para tu evaluación

1. Carpeta `mi-portafolio` con los tres archivos y la carpeta `assets`.
2. VS Code mostrando los archivos del proyecto y Live Server ejecutándose.
3. Portafolio abierto en el navegador mediante `localhost`.
4. Terminal mostrando los comandos Git y el resultado de `git status`.
5. Repositorio de GitHub con los archivos publicados.
6. Panel de despliegue de Vercel, Netlify o GitHub Pages.
7. URL pública abierta y funcionando.
8. Prueba responsive: vista móvil desde las herramientas de desarrollador del navegador.
