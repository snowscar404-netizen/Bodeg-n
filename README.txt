KIT PWA PARA CONVERTIR BODECACALC BCV EN APK (ANDROID)
=======================================================

Archivos incluidos en este paquete:
1. manifest.json  -> Configuración de nombre, colores e íconos de la app.
2. sw.js          -> Service Worker para que funcione sin conexión (offline).
3. icon-192.png   -> Ícono 192x192 para Android / PWA.
4. icon-512.png   -> Ícono 512x512 para la pantalla de carga y tienda.

PASOS PARA GENERAR TU APK CON PWABUILDER:
-----------------------------------------
1. Coloca tu archivo 'bodegacalc_bcv.html' en esta misma carpeta y cámbiale el nombre a:
   index.html

2. Abre 'index.html' con el Bloc de notas (o VS Code) y pega estas líneas justo antes de </head>:
   <link rel="manifest" href="manifest.json">
   <meta name="theme-color" content="#10b981">

3. Pega este script justo antes de </body>:
   <script>
     if ('serviceWorker' in navigator) {
       window.addEventListener('load', () => {
         navigator.serviceWorker.register('./sw.js').catch(console.error);
       });
     }
   </script>

4. Sube toda la carpeta (index.html, manifest.json, sw.js, icon-192.png e icon-512.png) a un hosting HTTPS gratuito como:
   - GitHub Pages (github.com)
   - Netlify Drop (app.netlify.com/drop)
   - Vercel (vercel.com)

5. Entra a https://www.pwabuilder.com/, pega la URL HTTPS de tu app y pulsa "Package for Stores" -> "Android" para descargar tu archivo .apk listo para instalar en tu teléfono.
