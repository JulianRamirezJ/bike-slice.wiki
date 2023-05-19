A continuación se listan las reglas que debe seguir al desarrollar los diferentes elementos del proyecto. Todos los commits
serán revisados verificando que se cumplan estas reglas, el incumplimiento de alguna de estas reglas llevará a que no se acepten.

Reglas para controladores:

1. Nunca haga un echo en un controlador. 

2. Toda ruta debe estar asociada a un controlador.
 
3. Siempre llame a los métodos del modelo con '()' al final para que se entienda que es un método. 

4. Para mandar mensajes de estado se debe hacer con "return back()->with('')".

5. Para crear y eliminar campos de la BD, hágalo con el create y destroy. A excepción de un caso
   en el que sea necesario pasar por los setters.

6. Para enviar datos a la vista siempre hágalo con un arreglo asociativo llamado '$viewData'.

7. Utilize lang para los textos en pantalla. Inicialmente se trabajará en inglés, español y frances.

 
Reglas para las vistas

1. Todas las vistas deben ser Blade.
 
2. Nunca abra y cierre php dentro de las vistas, solo puede usar blade.

3. Siempre llame a los métodos del modelo con '()' al final para que se entienda que es un método.

4. Para obtener datos nunca llame directamente a un atributo, debe llamar getters.

5. Utilize lang para los textos en pantalla. Inicialmente se trabajará en inglés, español y frances.
 


Reglas para Modelos

1. Siempre documentar las clases con sus respectivos atributos.

2. Dentro de las clases definir siempre el fillable.

3. Las validaciones de formularios se deben hacer en el modelo.

4. Cuando necesite obtener de una clase un atributo no primitivo, cree en el modelo un metodo que permita
    accederlo.
