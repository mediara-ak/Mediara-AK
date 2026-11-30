# Mediara AK

Programa de escritorio para el análisis contingencial.

## Sitio web

Página pública del programa de escritorio Mediara AK (análisis contingencial). Está hecha con [Astro](https://astro.build) para publicarse en GitHub Pages en este repositorio.

URL prevista: `https://mediara-ak.github.io/Mediara-AK/`

## Cómo verla en tu computadora

```bash
npm install
npm run dev
```

Para generar la versión de publicación:

```bash
npm run build
npm run preview
```

## Cómo publicarla (cuando se apruebe)

1. Sube este proyecto al repositorio (no se ha hecho push desde aquí).
2. En GitHub: **Settings → Pages → Build and source** elige **GitHub Actions**.
3. El flujo `.github/workflows/deploy.yml` se corre al subir a `main`, o de forma manual (Actions → Deploy to GitHub Pages → Run workflow).

Si más adelante el código del programa vive en el mismo repo, este sitio puede quedar en una carpeta `site/` y ajustar el flujo. Hoy el sitio es el proyecto completo.

## Pendiente (TODO)

- El botón de descarga apunta al instalador en Google Drive (`Mediara-AK-Setup-v1.29.exe`). Si se publica un instalador nuevo, actualizar ese enlace.
- Insertar los dos videos de YouTube cuando estén publicados (secciones «Recorrido del programa» y «El Visualizador gráfico»).
