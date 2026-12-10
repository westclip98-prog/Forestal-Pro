# Forestal Pro

Aplicación web progresiva (PWA) para inventario forestal y levantamiento GPS.

## Funciones incluidas
- Inventario de árboles: código, especie, DAP, altura total/comercial, estado, notas y coordenadas GPS.
- GPS para ubicar el dispositivo y georreferenciar árboles.
- Grabación de rutas mediante GPS, distancia, puntos y exportación GPX.
- Dibujo de polígonos en el mapa y cálculo aproximado de superficie en hectáreas.
- Exportación CSV, GPX, GeoJSON y respaldo/restauración JSON.
- Almacenamiento local y shell PWA cacheado.

## Ejecutar
Sirve esta carpeta desde un servidor HTTPS (o localhost durante desarrollo). Ejemplo:
`python -m http.server 8000`
Luego abre `http://localhost:8000`.

Para instalar en Android: abre la URL HTTPS en Chrome y elige "Instalar aplicación" o "Añadir a pantalla principal".
Para iPhone: abre la URL HTTPS en Safari, toca Compartir y elige "Añadir a pantalla de inicio".

## Importante: límites reales
- El GPS requiere permiso del usuario y contexto seguro (HTTPS/localhost). La grabación continua puede pausarse si el sistema suspende el navegador; mantener la pantalla activa mejora la captura.
- El mapa base de OpenStreetMap necesita internet y sus mosaicos no se descargan para uso offline. El shell de la app y los datos guardados permanecen disponibles según el navegador.
- Los datos se guardan en el almacenamiento local del navegador; no existe cuenta, nube ni sincronización entre dispositivos.
- El cálculo de área es aproximado (proyección local) y el GPS de un teléfono no sustituye equipo topográfico.
- Esta versión no calcula volumen comercial validado ni sustituye protocolos técnicos de inventario forestal.

## Publicación
Para uso en campo, publica esta carpeta en un hosting HTTPS (por ejemplo GitHub Pages). No contiene servicios pagos ni backend.
