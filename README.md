# Práctica 23 – El panel del gimnasio: el buscador con RxJS

## Preguntas

### ¿Qué diferencia hay entre un signal y un Observable?

Un signal siempre tiene un valor actual, que se lee al instante llamándolo, por ejemplo texto(). Un Observable es un flujo de valores en el tiempo: no tiene un valor "actual" y no hace nada hasta que alguien se suscribe. Los signals sirven para guardar estado; los Observables, para manejar eventos y peticiones que llegan con el tiempo.

### ¿Qué problema evita switchMap y qué pasaría con mergeMap?

switchMap cancela la búsqueda anterior cuando llega una nueva, así que solo se muestra la respuesta de lo último que se escribió. Con mergeMap todas las peticiones seguirían vivas y podrían llegar en desorden. Por ejemplo, la respuesta de "b" podría llegar después que la de "box" y mostrar resultados equivocados.

### ¿Qué pasa si se quita catchError y la API se apaga?

El error llega hasta el toSignal y el Observable se termina. El buscador deja de funcionar: aunque la API vuelva, las búsquedas nuevas ya no hacen nada hasta que se recarga la página. Con catchError, el error se convierte en un resultado normal con el mensaje y el flujo sigue vivo.

