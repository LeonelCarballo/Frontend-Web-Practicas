# Práctica 22 – El panel del gimnasio: crear y editar clases

## Preguntas

### Si el formulario ya valida, ¿por qué también valida el servidor?

Porque la validación del formulario se puede saltar: alguien puede mandar la petición directo con curl o desde las DevTools. La del formulario es para la comodidad del usuario; la del servidor es la que protege los datos.

### ¿Por qué httpResource para leer y HttpClient para crear, editar y eliminar?

httpResource está hecho para leer: hace la petición sola y la vuelve a hacer cuando cambian sus signals. Crear, editar y eliminar deben pasar solo cuando el usuario da clic, una vez. Por eso se usa HttpClient y se llama a mano.

### ¿Qué pasa si se olvida el subscribe()?

No se manda la petición. Los métodos de HttpClient regresan un Observable, y este no hace nada hasta que alguien se suscribe.

### ¿A qué pieza de React corresponden las rutas hijas (children), el interceptor y el guardia?

Las rutas hijas corresponden a las rutas anidadas dentro de un <Layout> con <Outlet />.
El interceptor corresponde al interceptor de Axios.
El guardia corresponde al componente <RutaProtegida>.

### ¿Cuándo se ejecuta el guardia y por qué salir() tiene que navegar al login?

El guardia se ejecuta cada vez que se intenta entrar a una ruta del panel, antes de mostrarla. salir() tiene que navegar al login porque borrar la sesión no saca al usuario de la página en la que está: el guardia solo vuelve a revisar cuando hay una navegación.

### ¿Cómo decide un mismo formulario, con dos rutas, si manda POST o PATCH?

Por el id que llega de la URL como input. Si hay id (ruta /clases/:id/editar), manda PATCH; si no lo hay (ruta /clases/nueva), manda POST.

### ¿Por qué el estado del formulario no se puede observar con un computed()?

Porque los formularios reactivos no son signals: sus valores y su estado cambian por Observables (valueChanges, statusChanges). Un computed() solo se recalcula cuando cambia algún signal que lee, así que no se enteraría.

### ¿Qué diferencia hay entre canActivate y canDeactivate, y qué casos no cubre la guarda de salida?

canActivate decide si se puede entrar a una ruta y canDeactivate si se puede salir. La guarda de salida no cubre cerrar la pestaña, recargar la página ni escribir otra URL a mano, porque en esos casos no hay navegación del router de Angular.

