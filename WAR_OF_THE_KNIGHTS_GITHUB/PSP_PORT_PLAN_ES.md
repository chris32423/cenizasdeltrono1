# Plan de adaptación a PSP — WAR OF THE KNIGHTS

## Diagnóstico del archivo recibido

El juego entregado es una aplicación web HTML/JavaScript que utiliza **Three.js r128** y crea un renderizador **WebGL**. El código también depende de funciones de navegador como `requestAnimationFrame`, eventos de teclado/ratón y Pointer Lock.

Por eso, el archivo HTML no se puede empaquetar directamente como `EBOOT.PBP`, y la PSP no puede ejecutar este juego web tal cual.

## Qué habría que hacer para una versión PSP real

La vía realista es un port: reconstruir el juego como aplicación homebrew de PSP, normalmente con C/C++ y el PSP SDK, y adaptar sus sistemas:

1. Rehacer el renderizado 3D con una tecnología compatible con la GPU de PSP; Three.js/WebGL no está disponible como en un navegador moderno.
2. Simplificar escenario, modelos, iluminación, sombras, efectos y número de personajes para ajustarse al hardware de PSP.
3. Sustituir ratón y Pointer Lock por los controles del mando PSP.
4. Adaptar físicas, IA, animaciones, audio, interfaz y gestión de memoria.
5. Compilar y probar el ejecutable en hardware PSP o en un emulador compatible.
6. Empaquetar la aplicación homebrew como `EBOOT.PBP` usando las herramientas del SDK.

## Alcance

Esto es una adaptación considerable, no una conversión automática. El paquete actual prepara la versión web para GitHub y conserva el HTML original como `index.html`; no contiene un EBOOT.PBP ni afirma que el juego ya funcione en PSP.

## Recomendación de desarrollo

Primero publicar y probar la versión web desde GitHub Pages. Después, hacer un prototipo PSP pequeño (pantalla, cámara, movimiento y un personaje) antes de portar todo el juego. Así se comprueba la viabilidad técnica antes de reconstruir el resto.
