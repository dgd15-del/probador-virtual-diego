# Probador virtual de Diego — PWA 0.2

## Qué es
Aplicación web progresiva (PWA) diseñada primero para móvil Android. Puede instalarse desde Chrome y abrirse como una aplicación independiente.

## Incluye
- Colección con búsqueda y filtros.
- Añadir y editar prendas y subir fotografías.
- Selección múltiple para preparar pruebas.
- Guardado y recuperación de outfits.
- Historial de configuraciones.
- Modelo base importado.
- Manifiesto PWA, iconos y caché básica para uso sin conexión después de la primera carga.

## Instalación en Android
La PWA debe servirse desde una dirección HTTPS (o localhost). Abrir `index.html` directamente como archivo no permite instalarla como PWA.
1. Publica el contenido de esta carpeta en un alojamiento HTTPS estático.
2. Abre esa dirección en Chrome en Android.
3. Usa el botón «Instalar» si aparece, o el menú de Chrome > «Instalar aplicación» / «Añadir a pantalla de inicio».

## Datos y privacidad
Los datos se guardan en el almacenamiento local del navegador/dispositivo. No hay cuentas ni sincronización en la nube en esta versión. Exporta una copia de seguridad antes de borrar los datos del navegador o cambiar de dispositivo.

## Limitaciones conocidas
- El motor de generación de imágenes todavía no está conectado.
- La generación local con ComfyUI no está configurada ni validada en este paquete.
- La app puede gestionar fotos de prendas, pero no genera pruebas nuevas hasta integrar un motor compatible.
- Las pruebas históricas exportadas no incluyen los bytes de sus imágenes de resultado; sus metadatos sí se conservan.
- Las fotografías de las prendas originales no estaban incluidas en el JSON de exportación.

## Requisito de coste
La aplicación no incorpora servicios de pago. La futura generación se integrará únicamente con una opción gratuita/local, después de comprobar la compatibilidad del equipo. No se incluyen APIs de pago ni claves.


## Publicación en GitHub Pages
Este paquete es la versión pública de la aplicación y comienza con una colección vacía.
No contiene el modelo personal, prendas, outfits ni historial exportados desde el artefacto original.
No subas el archivo de exportación personal `datos-iniciales.json` ni copias de seguridad con fotos a un repositorio público.
