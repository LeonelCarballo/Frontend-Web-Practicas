# Práctica 19 – El panel del gimnasio: el tablero en Angular

## Preguntas

### ¿Qué archivo de Angular hace el papel de main.tsx, de App.tsx y de vite.config.ts?

main.tsx → src/main.ts, que arranca la aplicación.
App.tsx → src/app/app.ts, con su template app.html; es el componente raíz.
vite.config.ts → angular.json, que tiene la configuración del build y del servidor.

### ¿Por qué clase() lleva paréntesis y para qué sirve track?

clase es un input(), que en Angular es un signal. Para leer el valor de un signal hay que llamarlo como función, por eso lleva paréntesis. track le dice a @for cómo identificar cada elemento (aquí, por su id). Así, cuando la lista cambia, Angular solo actualiza las tarjetas que cambiaron en lugar de volver a crearlas todas.

