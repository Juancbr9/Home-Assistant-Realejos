# Home-Assistant-Realejos

Configuración y recursos del Home Assistant de casa.

## Plano 3D interactivo a partir del mapa del Dreame (`www/plano3d.html`)

Plano 3D de la vivienda (Three.js) para el dashboard de la tablet. **La geometría sale del mapa LiDAR del robot Dreame**, así que paredes y habitaciones son las reales y se actualizan solas si el robot vuelve a mapear la casa.

- Las paredes se levantan en 3D a partir de la imagen del mapa y las habitaciones se identifican con las del Dreame (mismos nombres e ids).
- El robot aparece en 3D en su posición real (y se mueve mientras limpia), junto con la base de carga.
- **💡 Luces**: tocar una habitación enciende/apaga su luz (el suelo se ilumina). Mantener pulsado → detalle en HA.
- **🧹 Aspirar**: toca las habitaciones que quieras (se marcan en azul) y pulsa **▶ Limpiar N habitaciones**. Sin selección, **▶ Limpiar todo**. También pausa y volver a la base. El panel del robot muestra estado, batería y en qué habitación está.
- **🗺️ Mapa Dreame**: alterna entre el suelo "limpio" (madera/baldosa, sombras junto a las paredes) y la imagen original del Dreame (con el recorrido, que se refresca cada 5 s mientras limpia).
- **✥ Colocar**: arrastra los dispositivos (TV, Sonos, termo, V2C…) a su sitio. Se guarda en la tablet; **📋 Copiar posiciones** da el texto para pegar en `DEVICE_POS` y fijarlo para todas las pantallas.
- **🐈 Aspirar arenero**: botón con una zona naranja en el suelo, colocado encima del arenero. Tócalo y vuelve a tocarlo para confirmar: el robot va a aspirar solo ese rectángulo (1,2 × 1,0 m, 2 pasadas). Mantener pulsado muestra las coordenadas de la zona. Muévelo a su sitio con **✥ Colocar**; se pueden añadir más zonas en `ZONES`.
- Botones: vista 3D / planta, paredes bajas, ocultar nombres.
- Fuera de HA se abre en **modo demo**, con un mapa Dreame simulado a partir de las medidas de la casa.

### Requisitos

- Integración **Dreame Vacuum** (HACS, `Tasshack/dreame-vacuum`) configurada, con la entidad de mapa `camera.<robot>_map` activa. El plano usa sus atributos `calibration_points`, `rooms`, `vacuum_position` y `charger_position`.
- El robot, la cámara de mapa y el sensor de batería se **detectan solos**. Si hay varios robots o no los encuentra, indícalos en `CONFIG` o en la URL: `?camera=camera.mi_robot_map&vacuum=vacuum.mi_robot`.

### Instalación

1. Copia `www/plano3d.html` a `/config/www/plano3d.html` del Home Assistant, sustituyendo al anterior (si `www` no existía, reinicia HA).
2. La tarjeta del dashboard es la misma de antes (mejor en una vista tipo *Panel*). Solo sube el número de versión:

   ```yaml
   type: iframe
   url: /local/plano3d.html?v=2
   aspect_ratio: 60%
   ```

   Sube el número de `?v=` cada vez que actualices el archivo para evitar la caché.

Parámetros opcionales de la URL: `view=top` (abre en planta), `walls=low` (paredes bajas), `bg=transparent` (fondo transparente), `map=dreame` (empieza con la imagen original del Dreame), `camera=` / `vacuum=` (entidades del robot).

Si el iframe no puede acceder a la sesión de HA, añade `&token=TOKEN_DE_LARGA_DURACION` para conectar por WebSocket (ten en cuenta que el token queda visible en la configuración del dashboard).

### Configuración

Al principio del archivo, en el bloque `CONFIGURACIÓN`:

- `CONFIG` → entidades del robot (o `null` para autodetectar), servicio de limpieza por habitaciones (`dreame_vacuum.vacuum_clean_segment`), altura de paredes y umbrales de detección de paredes.
- `ROOM_CONFIG` → asocia cada habitación del Dreame (por su nombre, sin tildes; o por `ids`) con su luz (`light.*`) y tipo de suelo (`wood`, `tile`, `tile2`, `pave`). Si en la app del Dreame las habitaciones tienen otros nombres, añádelos a `match`.
- `DEVICES` → TV LG, Sonos, Chromecast, termo Ariston, cargador V2C, altavoces IKEA: entidad, icono, habitación inicial y altura.
- `ZONES` → zonas de limpieza rápida (arenero): nombre, icono, tamaño en metros y pasadas.
- `DEVICE_POS` → posiciones exactas de los dispositivos y zonas (lo que copia "📋 Copiar posiciones").

Las luces o dispositivos cuya entidad no existe en HA aparecen con borde rojo.

### Botón "Aspirar arenero" en el dashboard

Además del botón del plano, `ha/aspirar_arenero.yaml` tiene un script (`script.aspirar_arenero`) y una tarjeta de botón con confirmación para cualquier panel o para usarlo en automatizaciones. Hay que poner la entidad del robot y la zona del arenero: colócalo en el plano con **✥ Colocar** y al soltarlo te muestra la zona `[x0, y0, x1, y1]` para copiarla en el script.

### Si algo no se ve bien

- **No aparecen paredes o salen paredes de más**: el plano detecta como pared los píxeles grises del mapa. Con el esquema de color *Dreame Light* (por defecto) funciona tal cual; con otros esquemas ajusta `CONFIG.wallDetect` (`maxLum` = lo claro que puede ser un gris para contar como pared).
- **Una habitación no se ilumina**: su nombre en el Dreame no coincide con ningún `match` de `ROOM_CONFIG`.
- **"No encuentro el mapa del robot Dreame"**: comprueba que la entidad `camera.…_map` está habilitada (en algunas instalaciones viene deshabilitada por defecto).

### Pendiente

- Sustituir los nombres de entidad genéricos por los reales.
- Versión realista: texturas a partir de fotos e iluminación horneada con Blender (exportar a `.glb`).
