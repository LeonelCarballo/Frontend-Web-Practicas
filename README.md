# Práctica 18 – El gimnasio: lazy loading, el build y Zustand

## Preguntas

### ¿Cuánto se ahorró y por qué el ahorro es pequeño en esta aplicación?

El archivo principal bajó de 327.71 kB a 322.81 kB, un ahorro de unos 4.9 kB. Es poco porque las páginas son muy chicas (de 1 a 2 kB cada una). Casi todo el peso está en las librerías que comparten todas las páginas, como React, React Router y Axios, y esas siempre se tienen que cargar.

### ¿Por qué falla la API si el preview corre en el puerto 4173?

Porque el backend solo permite peticiones desde http://localhost:5173 en su configuración de CORS. Desde el 4173 el origen es otro, y el navegador bloquea la respuesta.

### ¿Cuándo conviene un contexto y cuándo un store?

El contexto conviene para datos simples que cambian poco, como la sesión. El store conviene cuando varias páginas leen y cambian los mismos datos seguido, como las inscripciones, porque solo se vuelven a renderizar los componentes que usan lo que cambió.

