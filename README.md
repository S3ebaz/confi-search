# 🛡️ ConfiAPP

> Busca cualquier app y descubre sus riesgos de seguridad y privacidad — impulsado por IA.

---

## ¿Qué es ConfiAPP?

ConfiAPP es una aplicación web progresiva (PWA) que te permite analizar la seguridad de cualquier app móvil. Solo escribe el nombre de una app y en segundos obtienes:

- **Clasificación de riesgo** — Alto, Medio, Bajo o Seguro
- **Permisos que solicita** — cuáles son peligrosos y cuáles no
- **Advertencias específicas** — ordenadas de más a menos grave
- **Cómo solucionarlo** — pasos concretos para protegerte
- **Veredicto de IA** — si vale la pena usar la app o no

---

## Capturas

| Pantalla de búsqueda | Análisis de riesgos |
|---|---|
| Escribe cualquier app | Resultado detallado con advertencias |

---

## Instalación en tu celular

ConfiAPP funciona como una app nativa sin necesidad de tiendas de aplicaciones.

### Android (Chrome)
1. Abre `https://s3ebaz.github.io/ConfiAPP` en Chrome
2. Toca los **3 puntos** arriba a la derecha
3. Selecciona **"Instalar app"** o **"Agregar a pantalla de inicio"**
4. Confirma — ya aparece el ícono de ConfiAPP en tu pantalla

### iPhone (Safari)
1. Abre `https://s3ebaz.github.io/ConfiAPP` en Safari
2. Toca el botón de **compartir** (cuadro con flecha hacia arriba)
3. Selecciona **"Agregar a pantalla de inicio"**
4. Toca **Agregar**

> ⚠️ En iPhone debe ser Safari obligatoriamente. Chrome en iOS no permite instalar PWAs.

---

## Tecnologías

- **HTML / CSS / JavaScript** — sin frameworks, corre en cualquier navegador
- **Claude AI (claude-sonnet)** — analiza y clasifica cada app en tiempo real
- **PWA** — instalable en celular, funciona sin conexión (modo básico)
- **Service Worker** — cacheo local para carga rápida
- **GitHub Pages** — hospedaje gratuito

---

## Archivos del proyecto

```
ConfiAPP/
├── index.html       # App principal
├── manifest.json    # Configuración PWA
├── sw.js            # Service Worker (modo offline)
├── icon-192.svg     # Ícono de la app
├── icon-512.svg     # Ícono de la app (grande)
└── README.md        # Este archivo
```

---

## Cómo funciona

1. El usuario escribe el nombre de una app
2. ConfiAPP envía una consulta a la API de Claude
3. Claude analiza permisos típicos, comportamientos conocidos y riesgos de privacidad
4. El resultado se muestra clasificado por nivel de riesgo con soluciones concretas

---

## Ejemplos de apps analizadas

| App | Riesgo típico |
|---|---|
| TikTok | 🔴 Alto |
| Instagram | 🔴 Alto |
| WhatsApp | 🟡 Medio |
| Google Maps | 🟡 Medio |
| Spotify | 🟢 Bajo |
| 1Password | ✅ Seguro |

---

## Desarrollado con

- [Claude AI](https://claude.ai) por Anthropic
- Hospedado en [GitHub Pages](https://pages.github.com)

---

*ConfiAPP no recopila datos personales. El análisis se genera en tiempo real por IA y es orientativo.*
