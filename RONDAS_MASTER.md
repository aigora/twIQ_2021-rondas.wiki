Este programa consiste en la ayuda de la preparación de los estudiantes que recientemente ingresaron en análisis instrumental. Con el cual podrán preparar la asignatura para los exámenes y pruebas.
El usuario puede elegir entre 3 opciones, la primera consiste en preguntas aleatorias tomadas de los cinco temas de la asignatura, en la segunda el usuario podrá elegir entre los cinco temas para preparar el tema elegido, y en el tercero el usuario podrá observar las preguntas de los temas sin necesidad de responder a estas.
De las opciones dos primaras opciones el usuario será evaluado con una nota de cero a diez, tras responder a estas, según si acierta las respuestas.
Cabe destacar que seria fácil añadir mas código a este programa dado que esta optimizado para poder hacerse y añadir más temario.


* EXPLICACIÓN DEL CÓDIGO

Para empezar tenemos cuatro librerías usadas:<stdio.h>, <stdlib.h>, <string.h>, define nombre.
Tras las librerías tenemos dos struct uno nombre y otro pregunta 
Uso de cuatro funciones tipo void, que son las siguientes:

   void comenzar_con_examen(Pregunta* preguntas);

   void comenzar_examen_por_temas(Pregunta* preguntas);

   void ver_preguntas_tema_concreto(Pregunta* preguntas);

   void llenar_estructuras(Pregunta* preguntas);



* RECURSOS ALTERNATIVOS NO DADOS EN CLASE

También se han utilizado punteros en este código