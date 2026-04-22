# Live Marker

Herramienta para marcar momentos durante programas en vivo. Un clic = timestamp guardado.

## Features
- Botón grande para marcar con un clic (o tecla `Space` / `M`)
- Campo de nombre de sesión/programa
- Notas opcionales por marca
- Las marcas se guardan en localStorage (persisten si recargás la página)
- Exportar como `.txt` o `.csv`, o copiar al portapapeles
- Reloj en tiempo real

## Deploy en Vercel

### Opción A — Vercel CLI (más rápido)
```bash
npm i -g vercel
cd live-marker
vercel
```
Seguí los prompts. En 30 segundos tenés una URL pública.

### Opción B — GitHub + Vercel (recomendado para tener repo)

1. Crear repo en GitHub:
```bash
cd live-marker
git init
git add .
git commit -m "init"
git remote add origin https://github.com/TU_USUARIO/live-marker.git
git push -u origin main
```

2. Ir a [vercel.com](https://vercel.com) → New Project → importar el repo → Deploy.

Vercel detecta que es HTML estático y lo sirve directamente.

## Uso
- Escribí el nombre del programa arriba
- Presioná el botón grande (o `Space`/`M`) cada vez que querés marcar un momento
- Agregá una nota opcional a cada marca
- Al terminar, exportá como `.txt` o `.csv`
