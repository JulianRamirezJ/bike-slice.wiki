A continuación se listan las reglas que debe seguir al desarrollar los diferentes elementos del proyecto. Todos los commits
serán revisados verificando que se cumplan estas reglas, el incumplimiento de alguna de estas reglas llevará a que no se acepten.

Reglas de programación:

1. Nunca haga un echo en un controlador. 

2. Toda ruta debe estar asociada a un controlador.
 
3. Toda vista debe extender del layout app, o del secondary app.#Not confirmed
 
4. Todas las vistas deben ser Blade.
 
5. Nunca abra y cierre php dentro de las vistas, solo puede usar blade.

6. Para mandar mensajes de estado se debe hacer con "return back()->with('')".

7. Siempre documentar las clases con sus respectivos atributos.

8. Dentro de las clases definir siempre el fillable.

9. Para crear y eliminar campos de la BD, hágalo con el create y destroy. 

10. Las validaciones de formularios se deben hacer en el modelo.

11. Para enviar datos a la vista siempre hágalo con un arreglo asociativo llamado '$viewData'.

12. Utilize lang para los textos en pantalla.

13. En todos los archivos que edite o haga algo, ponga su nombre en la parte de arriba como un comentario.
