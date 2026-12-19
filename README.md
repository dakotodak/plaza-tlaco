# Plaza Santa Ana Tlacotenco

Juego 3D para recorrer la plaza de Santa Ana Tlacotenco, Milpa Alta: platica con las vecinas y los vecinos, completa 7 misiones, vuela en realidad virtual sobre el pueblo y juega **Tejo** en el puesto de SECTEI.

Funciona en computadora, tableta y celular (en horizontal). Se puede instalar como app y jugar sin internet.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El juego completo (incluye Tejo y la música). |
| `manifest.webmanifest` | Permite instalarlo como app. |
| `sw.js` | Lo guarda en el dispositivo para jugar sin internet. |
| `icon-*.png` | Íconos de la app. |

## Publicarlo en GitHub Pages

1. Entra a <https://github.com> y presiona **New** para crear un repositorio. Ponle un nombre, por ejemplo `plaza-tlacotenco`, y márcalo como **Public**.
2. En el repositorio nuevo elige **Add file → Upload files**.
3. Arrastra **todos los archivos de esta carpeta** (no la carpeta, sino lo que tiene dentro) y presiona **Commit changes**.
4. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y presiona **Save**.
5. Espera uno o dos minutos y recarga esa página: aparecerá tu dirección, por ejemplo `https://tu-usuario.github.io/plaza-tlacotenco/`.

## Instalarlo en celulares y tabletas

**Android (Chrome):** abre la dirección, toca **📲 Instalar en este dispositivo** en el menú del juego, o el menú **⋮ → Instalar app / Agregar a la pantalla principal**.

**iPhone y iPad (Safari):** abre la dirección, toca **Compartir** y luego **Agregar a inicio**.

La app queda con su ícono, se abre a pantalla completa y, después de abrirla una vez con internet, funciona sin conexión.

## Actualizar el juego

Sube el `index.html` nuevo con **Add file → Upload files** (reemplaza al anterior). Los dispositivos que ya lo tenían instalado descargan la versión nueva en segundo plano: la verán la **segunda vez** que lo abran con internet.

## Minijuegos

- **Tejo** (puesto de videojuegos con Carlos): botón **🏠 Volver a la plaza** siempre visible fuera de la partida, en la pausa y en los resultados; tecla Q.
- **Reto de tiros libres** (cancha, con Kevin): 10 tiros; la zona verde de fuerza cambia de lugar en cada tiro. Guarda tu récord.
- **Práctica de básquet** (cancha, con el Entrenador Chava): 10 tiros con un consejo después de cada uno.
- **Carrera espacial** (gafas VR de la carpa de SECTEI): vista de gafas de realidad virtual, música electrónica propia («Hipervelocidad»), 3 vueltas contra 5 naves, turbo y rampas de impulso. Guarda tu mejor tiempo.

## Controles

- **Computadora:** WASD caminar · Mayús correr · Espacio saltar · E platicar · N mapa · M música · V vistas · Esc pausa.
- **Tableta y celular:** palanca a la izquierda para caminar (al borde corre) · arrastra a la derecha para mirar · botones Saltar, E (platicar), 📷 vistas, 🔍 zoom, 🎵 música, ❚❚ pausa · toca el minimapa para ver el mapa completo.

## Notas

- En tabletas y celulares el juego arranca en calidad **Normal**; se puede cambiar en el menú.
- El progreso de las misiones y los puntajes de Tejo se guardan en cada dispositivo. En el menú está **Reiniciar misiones** para eventos con varias personas.
- No necesita ningún otro archivo ni servidor: todo está dentro de `index.html`.
