# Práctica 17 – El gimnasio: rutas protegidas e inscripciones

## Preguntas

### ¿La ruta protegida hace segura la aplicación? ¿Qué es lo que de verdad protege los datos?

No. Solo redirige en el navegador, y se puede saltar llamando directo a la API, como con el curl. Lo que protege los datos es el backend, porque valida el token JWT en cada petición.

### ¿Por qué no se manda el miembroId al inscribirse?

Porque el usuario podría cambiarlo e inscribir a otra persona. El servidor saca el miembro del token, que no se puede alterar.

### ¿Qué diferencia hay entre un 401 y un 403?

401: la API no sabe quién eres, porque no hay token o el token es inválido. 403: sí sabe quién eres, pero no tienes permiso, como Ana, que es entrenadora y no miembro.

