# MLB Score Ticker

Este es un *widget* (ticker) en HTML/JavaScript puro para mostrar en tiempo real los resultados de los juegos de la MLB, diseñado especialmente para ser utilizado por streamers y creadores de contenido directamente en **OBS Studio** (u otro software de transmisión).

<img width="1273" height="102" alt="image" src="https://github.com/user-attachments/assets/033b12f2-0b3a-4fbc-8987-c889629e37ea" />


## 🚀 Cómo usarlo en OBS (Instrucciones de Instalación)

¡Es súper fácil! Solo tienes que descargar/guardar el archivo en tu computadora y agregarlo a tu OBS. Sigue estos pasos:

1. Guarda el archivo `ticker.html` en una carpeta de tu PC (asegúrate de que sea una carpeta de donde no lo vayas a borrar).
2. Abre **OBS Studio**.
3. En la sección de **Fuentes**, haz clic en el botón **+** y selecciona **Navegador** (Browser).
4. Escribe un nombre para la fuente (por ejemplo, "MLB Ticker") y dale a **Aceptar**.
5. En la ventana de propiedades que se abre, marca la casilla que dice **"Archivo local"** (Local file).
6. Haz clic en el botón **Examinar** (Browse) y busca el archivo `ticker.html` que guardaste en el paso 1.
7. Ajusta la resolución del navegador a tu gusto. Se recomienda:
   - **Ancho (Width):** `1920` (o el mismo ancho de tu lienzo/pantalla)
   - **Alto (Height):** `60`
8. Dale a **Aceptar**. ¡Y listo! Acomoda el ticker en la parte de la pantalla que prefieras.

## 📅 Cómo cambiar la fecha de los juegos manualmente

Por defecto, el ticker detecta el día actual y muestra los juegos en vivo (se actualizan solos cada 5 minutos). Pero si por alguna razón quieres mostrar los resultados de una fecha específica (por ejemplo, de los juegos de ayer), puedes ajustarlo fácilmente:

1. Ve a la carpeta de tu PC donde tienes guardado el archivo `ticker.html`.
2. Haz clic derecho sobre el archivo, selecciona **"Abrir con"** y elige el **Bloc de notas** (Notepad), VS Code, o cualquier editor de texto simple.
3. Busca la siguiente línea de código (alrededor de la línea 104):
   ```javascript
   let todayInDR = `${year}-${month}-${day}`;
   ```
4. Justo debajo de esa línea, verás las siguientes instrucciones:
   ```javascript
   // --- CÓMO CAMBIAR LA FECHA ---
   // Para establecer una fecha fija manualmente, descomenta (quita las //) de la 
   // línea de abajo y coloca la fecha que deseas en formato 'YYYY-MM-DD'.
   // todayInDR = '2024-05-15';
   ```
5. Para cambiar la fecha, simplemente quítale las dos barras `//` a la última línea y ajusta el año, mes y día (YYYY-MM-DD). Debe quedar así:
   ```javascript
   todayInDR = '2024-04-10'; // <- Pon aquí la fecha que quieras
   ```
6. **Guarda** los cambios.
7. Ve a OBS, haz doble clic en tu fuente de Navegador del ticker, y al final de la ventana presiona el botón **"Actualizar caché de la página actual"** (Refresh cache of current page) para que tome los cambios de la nueva fecha.

## ⚙️ Características Principales
- **Fondo Transparente:** La barra oscura aparece automáticamente solo cuando se están cargando y mostrando juegos, quedando perfecto como *overlay* encima de tu contenido.
- **Logos Oficiales:** Conecta con la base de datos oficial para extraer los logos en alta calidad de cada equipo.
- **Auto-Refresh:** El ticker consulta a la API de MLB cada 5 minutos y actualiza todos los extra innings, carreras y el estado del juego automáticamente.
