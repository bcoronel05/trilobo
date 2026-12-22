# Trilobo

Juego de mesa para dos personas en la misma computadora. Un solo archivo, sin instalación. El modo local funciona sin conexión; el modo a distancia necesita internet.

## Jugar en tu equipo
Haz doble clic en `index.html`. La partida se guarda en el navegador.

## Publicar gratis en GitHub Pages
1. Crea en github.com un repositorio **público**.
2. Usa **Add file → Upload files**, sube `index.html` y `README.md` y confirma (Commit).
3. En **Settings → Pages**, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y **Save**.
4. En unos minutos estará en `https://TU_USUARIO.github.io/NOMBRE_REPO/`.

## Jugar a distancia
1. Ambos abren el mismo juego. Una persona pulsa **Crear sala** y envía el código.
2. La otra escribe el código y pulsa **Unirme**. Quien crea la sala es el Jugador 1.

Usa PeerJS (servicio público gratuito). Quien creó la sala no debe cerrar ni recargar la página: la partida se pierde. No hay deshacer en línea. Algunas redes bloquean la conexión.

## Pruebas
Botón **Ejecutar pruebas**, o abre `index.html#dev`.

## Supuestos
- La cantidad de fichas por tamaño se configura igual para ambos jugadores.
- Las pilas, como las líneas, solo puntúan dentro del 3×3 actual.
- En una línea cuenta cualquiera de las fichas apiladas en cada casilla.
- Una colocación da como máximo 1 punto.
- La partida termina cuando quien tiene el turno no puede colocar (no hay pase).
- Deshacer revierte una acción a la vez: colocar una ficha o mover el marco.
- No se incluyó la imagen de referencia: las fichas y la madera siguen la descripción escrita.
