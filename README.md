# ConfiAPP

Busca cualquier app y descubre sus riesgos de seguridad y privacidad.

El análisis anterior fallaba porque llamaba a la API de Claude desde el navegador (sin clave y bloqueada por CORS).

Ahora:
- Si la app está en el catálogo local, el resultado sale al instante (también offline).
- Si no está, busca ficha en **App Store** (API pública de Apple) y resumen en **Wikipedia**, y arma el mismo informe de riesgo.

## Qué hace

- Clasificación de riesgo: Alto, Medio, Bajo o Seguro
- Permisos habituales
- Advertencias concretas y cómo corregirlas
- Guía para revocar permisos o desinstalar (Android e iPhone)

## Cómo probarla en el teléfono

Copia la carpeta `ConfiAPP` a GitHub Pages (o ábrela en un servidor local).

```bash
# en la carpeta del proyecto
python3 -m http.server 8080
```

Luego entra a `http://localhost:8080`.

### Android (Chrome)

1. Abre la URL de tu GitHub Pages
2. Menú (3 puntos) → Instalar app / Agregar a pantalla de inicio

### iPhone (Safari)

1. Abre la URL en Safari
2. Compartir → Agregar a pantalla de inicio

## Archivos

```
ConfiAPP/
├── index.html
├── manifest.json
├── sw.js
├── icon-192.svg
├── icon-512.svg
└── README.md
```

## Aviso

El análisis es orientativo. Las fichas locales no salen del teléfono. Las búsquedas de apps desconocidas consultan App Store y Wikipedia. No sustituye la ficha oficial ni el criterio de un adulto.
