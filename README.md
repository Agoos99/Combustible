# Combustible 🩰

App web de nutrición para bailarines. Se cargan las clases y ensayos de cada día y la app arma la rutina de comidas, snacks, recuperación e hidratación alrededor de esos horarios, de 0 a 24 h. No cuenta calorías ni propone bajar de peso.

**Combustible es una guía general y no reemplaza la opinión de un médico ni de un nutricionista.** El aviso se muestra siempre dentro de la app.

## Qué hace

- Niveles principiante, intermedio y profesional.
- Semana de lunes a domingo, con tipos de día (descanso, liviano, normal, largo) y varias clases por día.
- Los horarios de comida se pueden mover; el resto del día se reajusta y las clases no se mueven.
- Ideas de comidas con filtros de alimentación: vegetariana, vegana, celíaca (sin TACC) y sin lactosa, combinables.
- Español, inglés y portugués (toma el idioma del teléfono).
- Contador de agua y sección Aprender.

## Gratis y Premium

| Gratis | Premium |
|---|---|
| Rutina completa de hoy (24 h) | Semana completa, copiar días y día largo |
| Nivel principiante | Niveles intermedio y profesional |
| Hasta 2 clases por día | Clases ilimitadas |
| Ideas "como de todo" y 2 ideas por momento con cada alimentación | Todas las ideas de cada alimentación, "Otras ideas" y comidas nuevas cada semana |
| 3 consejos de Aprender (las señales de alerta siempre son libres) | Todos los consejos |

Premium se activa con un código `CB-XXXX-XXXX` de un solo uso por dispositivo, válido 30 días desde la activación. La app solo guarda la huella cifrada (SHA-256) de cada código. **La lista de códigos y el registro de ventas no se suben a GitHub.**

Precio, link de compra y ebook se configuran en el objeto `CONFIG`, al inicio del script de `index.html`.

Aviso: la activación se valida en el dispositivo, sin servidor. Frena el uso casual, pero una persona con conocimientos técnicos podría saltearla, y no puede impedir que un código se use en dos celulares. Para una protección real hace falta un servidor de licencias.

## Publicar en GitHub Pages

1. Creá un repositorio y subí todo el contenido de esta carpeta.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. En un minuto queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Instalar como app y generar la APK

La carpeta ya incluye `manifest.webmanifest`, `sw.js` (funciona sin internet) e íconos, así que el navegador ofrece "Instalar app". Los pasos para generar la APK de Android están en **GUIA-APK.md**. En iPhone no existe APK: se abre en Safari y se usa Compartir → "Agregar a pantalla de inicio".

## Notas técnicas

- HTML, CSS y JavaScript en un solo archivo; sin dependencias.
- Los datos se guardan en el dispositivo (`localStorage`); no se envía nada a ningún servidor.
- Tipografías de Google Fonts, con alternativas del sistema si no cargan.
- Modo claro y oscuro automático.
