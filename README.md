# Práctica 21 – El panel del gimnasio: rutas, la API y eliminar

## Preguntas

### ¿Qué pieza de React Router corresponde a router-outlet, a routerLink y a routerLinkActive?

router-outlet corresponde a <Outlet />, routerLink a <Link> y routerLinkActive a <NavLink>, que agrega una clase cuando la ruta está activa.

### ¿Por qué la ruta comodín (**) va al final y la ruta vacía necesita pathMatch: 'full'?

Angular revisa las rutas en orden y usa la primera que coincide. Como ** coincide con todo, si va antes se queda con todas las rutas. La ruta vacía necesita pathMatch: 'full' porque '' es el inicio de cualquier ruta; sin eso, todas redirigirían a /clases.

### ¿Dónde vive el valor de un campo en un formulario reactivo y en qué se diferencia del useState de React?

Vive en el FormControl, dentro del FormGroup del componente. A diferencia de useState, el control guarda el valor, sus validaciones y su estado (tocado, válido), y Angular lo actualiza solo con formControlName, sin un onChange manual.

### ¿Qué regresa un validador propio cuando el valor es válido y cuando no, y cómo se relaciona con hasError?

Regresa null si el valor es válido. Si no, regresa un objeto con el error, es true cuando ese objeto trae esa clave.

### ¿Qué cambió en el servicio del catálogo y por qué ningún componente se enteró?

Las clases locales se cambiaron por un httpResource que hace GET a /clases, y se agregaron cargando y error. Los componentes no se enteraron porque siguen leyendo los mismos signals (visibles, minutosTotales, seleccionada); solo cambió de dónde salen los datos.

### ¿Por qué no hizo falta iniciar sesión para leer el catálogo?

Porque en el backend la ruta GET /clases es pública: cualquiera puede consultarla. Solo las rutas que crean, modifican o borran piden token.

