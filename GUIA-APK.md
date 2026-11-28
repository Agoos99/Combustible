# Cómo generar la APK de Combustible

Nota: la APK no se puede construir desde este paquete directamente; hace falta una herramienta que arme el empaque de Android. La opción gratuita más simple es **PWABuilder** (de Microsoft). Si ya generaste la APK de Baila Pro con otro método, repetí el mismo.

## Antes de empezar

1. Publicá la app en GitHub Pages (ver README). Tiene que abrirse con `https://...`.
2. Abrí la URL en el celular o en Chrome y verificá que ofrezca "Instalar app". Eso confirma que el manifest y el modo sin internet funcionan.

## Pasos

1. Entrá a **pwabuilder.com**, pegá la URL de tu app y tocá **Start**.
2. Revisá el informe: tiene que reconocer el *Manifest* y el *Service Worker*.
3. Tocá **Package for stores → Android → Generate package**.
4. Completá los datos:
   - **Package ID:** algo único, por ejemplo `com.tumarca.combustible`. Una vez publicado no se cambia.
   - **App name:** Combustible. **Version:** 1.0.
   - **Signing key:** elegí **Create new**.
5. Descargá el zip. Adentro vienen la **APK** (para instalar y repartir directo), el **AAB** (para Google Play) y la **llave de firma** (`signing.keystore` y `signing-key-info.txt`).
6. **Guardá la llave en un lugar seguro y no la subas a GitHub.** Sin ella no podés publicar actualizaciones con el mismo Package ID.

## Repartir la APK

- Subí la APK a tu repositorio (o a *Releases* de GitHub) y compartí el link de descarga.
- En Android hay que permitir "instalar apps de fuentes desconocidas" la primera vez; es normal.

## Detalles a tener en cuenta

- **Barra del navegador arriba:** para que la app se vea a pantalla completa, el dominio tiene que servir un archivo `/.well-known/assetlinks.json` (PWABuilder te da el contenido). En GitHub Pages de proyecto (`usuario.github.io/repo/`) ese archivo tiene que estar en la raíz del dominio, es decir, en el repositorio `usuario.github.io`. Si no lo configurás, la app funciona igual pero muestra una barra de Chrome.
- **Premium:** el acceso se guarda dentro de la app. Si la persona la desinstala o borra los datos, pierde el Premium y necesita un código nuevo. Conviene avisarlo al entregar el código.
- **Actualizaciones:** cuando cambies `index.html`, subí los cambios a GitHub y la APK se actualiza sola al abrirla con internet. Cambiá el nombre `combustible-v3` en `sw.js` si querés forzar que se renueve el caché.
- **iPhone:** no hay APK. Se abre la URL en Safari y se usa Compartir → "Agregar a pantalla de inicio".

## Para tu cuenta (Agoos99) — sin barra de Chrome

- **Repositorio de la app:** `Agoos99/Combustible` → se abre en `https://agoos99.github.io/Combustible/` (activar en Settings → Pages → Branch main).
- **Archivo extra para quitar la barra:** va en el repositorio `agoos99.github.io` (ya lo tenés), en `.well-known/assetlinks.json`. Además agregá un archivo vacío llamado `.nojekyll` en la raíz de ese repositorio; sin él GitHub oculta la carpeta `.well-known`.
- El contenido de `assetlinks.json` lo da PWABuilder al generar la APK (trae la huella de tu llave de firma). Se genera una sola vez: pegalo, esperá 1–2 minutos y abrí la APK.
- **Start URL / scope:** ya son relativos (`./`), compatibles con `agoos99.github.io/Combustible/`.
