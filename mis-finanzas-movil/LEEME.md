# Mis finanzas: instalarla en tu móvil

La app funciona sola en el teléfono, sin Claude. Tus datos se guardan solo en el móvil y nunca se suben a GitHub ni a ningún otro sitio. Lo único que sale del móvil es el resumen de totales que se envía a Gemini cuando pulsas «Analizar mis finanzas».

## 1. Publicarla gratis en GitHub Pages

1. Crea una cuenta en https://github.com si no la tienes.
2. Arriba a la derecha pulsa **+ → New repository**. Ponle de nombre `mis-finanzas`, márcalo como **Public** y pulsa **Create repository**.
3. En la página del repositorio vacío pulsa **uploading an existing file**.
4. Descomprime el ZIP en tu PC y arrastra **el contenido** de la carpeta (index.html, manifest.webmanifest, sw.js, LEEME.md y la carpeta icons), no la carpeta entera. Pulsa **Commit changes**.
5. Ve a **Settings → Pages**. En *Build and deployment*, elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y pulsa **Save**.
6. Espera uno o dos minutos y recarga esa página. Aparecerá tu dirección, algo como `https://TU-USUARIO.github.io/mis-finanzas/`.

El repositorio es público, pero solo contiene el código de la app, no tus datos. No escribas nunca tu clave de Gemini en los archivos.

## 2. Instalarla en el móvil

1. Abre esa dirección en **Chrome** en tu Android.
2. Menú de los tres puntos → **Instalar aplicación** (o **Añadir a pantalla de inicio → Instalar**).
3. Ya tienes el icono en el móvil. Se abre a pantalla completa y funciona sin internet.

## 3. Activar Gemini

1. Entra en https://aistudio.google.com/apikey con tu cuenta de Google y pulsa **Create API key**.
2. Copia la clave, abre la app → rueda de **Ajustes** → pégala en *Clave de API de Gemini* → **Guardar ajustes**.
3. En la pestaña **Consejos**, pulsa **Analizar mis finanzas**.

El modelo por defecto es `gemini-flash-latest`, que apunta siempre al Flash más reciente. Si Google lo cambia y da error, pon en Ajustes otro nombre de modelo de la lista de AI Studio.

Ojo: en el plan gratuito, Google puede usar lo que envías para mejorar sus productos. La app solo manda totales por categoría, sin notas ni nombres.

## 4. (Opcional) Convertirla en APK

1. Entra en https://www.pwabuilder.com y pega tu dirección de GitHub Pages.
2. Pulsa **Package for stores → Android → Generate Package**.
3. Descarga el ZIP, pásalo al móvil e instala el archivo `.apk` (Android te pedirá permitir instalar apps de origen desconocido).

Guarda también el archivo de firma (*signing key*) que viene en ese ZIP por si quieres generar versiones nuevas más adelante.

## Copias de seguridad

Si borras los datos de Chrome o desinstalas la app, se pierde lo guardado. Usa de vez en cuando **Ajustes → Guardar copia** y guarda el archivo en Drive o en el PC. Con **Restaurar copia** lo recuperas en cualquier móvil.

## Actualizar la app

Si cambias `index.html`, súbelo de nuevo a GitHub y cambia en `sw.js` la línea `misfinanzas-v1` por `misfinanzas-v2` (y así sucesivamente). El móvil cogerá la versión nueva al abrirla con conexión.
