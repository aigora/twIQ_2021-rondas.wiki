***Bienvenidos a Rondas_Master***

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/logo.PNG)

Este programa consiste en la ayuda de la preparación de los estudiantes que recientemente ingresaron en análisis instrumental. Con el cual podrán preparar la asignatura para los exámenes y pruebas.
El usuario puede elegir entre 3 opciones, la primera consiste en preguntas aleatorias tomadas de los cinco temas de la asignatura, en la segunda el usuario podrá elegir entre los cinco temas para preparar el tema elegido, y en el tercero el usuario podrá observar las preguntas de los temas sin necesidad de responder a estas.
De las opciones dos primaras opciones el usuario será evaluado con una nota de cero a diez, tras responder a estas, según si acierta las respuestas.
Cabe destacar que seria fácil añadir mas código a este programa dado que esta optimizado para poder hacerse y añadir más temario.

***Diagrama de funcionamiento***

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/Flujograma.png)

***FUNCIONAMIENTO DEL PROGRAMA*** 

1.Menú principal donde tienes 4 opciones.
![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/intro.PNG)

Opción 1: saldrán diez cuestiones aleatorias tomadas de los 5 temas.

Opción 2: podrás elegir el tema en el que te quieres evaluar con 10 cuestiones por cada tema.

Opción 3: aquí puedes leer solamente las cuestiones de cada tema.

Opción 4: salir del programa.

Solo en la opción 1 y 2 puedes ponerte el nombre que deseas.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/nom.PNG)

* Opción 1.

Comienzan el examen con preguntas aleatorias.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/1.PNG)

Si se teclea incorrectamente se podrá volver a elegir la opción a, b, c, d.

* Opción 2.

Comienza el examen con las preguntas en orden del tema que se haya escogido

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/3.PNG)

Las preguntas salen en orden.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/4.PNG)

* Resultado.

Saldrá tu resultado final con tu nombre ya sea de la opción 1 o 2.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/2.PNG)

* Opción 3.

En esta parte solo puedes ver la preguntas.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/5.PNG)

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/6.PNG)



***EXPLICACIÓN DEL CÓDIGO***

Para empezar tenemos tres librerías usadas:<stdio.h>, <stdlib.h>, <string.h>, define nombre.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/A.PNG)

Tras las librerías tenemos dos struct uno nombre y otro pregunta.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/B.PNG)

Uso de cuatro funciones tipo void, que son las siguientes:

   void llenar_estructuras(Pregunta* pregunta);  Se podría considerar esta función como la más importante dado que esta es la que se encarga de transformar el fichero con las preguntas en una estructura para poder manejarlas.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/C.PNG)

   void comenzar_con_examen(Pregunta* preguntas);  Esta función lleva acabo la de poner en aleatorio diez preguntas de los cinco temas.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/D.PNG)

   void comenzar_examen_por_temas(Pregunta* preguntas);   En esta función se elige un tema especifico.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/E.PNG)

   void ver_preguntas_tema_concreto(Pregunta* preguntas);  Esta otra función se encarga  de dar visual de las preguntas que hay dentro de cada tema.

![](https://github.com/aigora/twIQ_2021-rondas/blob/master/img/F.PNG)

También cabe destacar la utilización de un recurso llamado "op" que permite sin tener que enumerar de seguido las preguntas de todos los temas poder solo enumerarlas del 1 al 10. Por ejemplo no habría que enumerar del tema dos la pregunta 1 como la 11 ni la pregunta 10 como la 20. 

***RECURSOS ALTERNATIVOS NO DADOS EN CLASE***

También se han utilizado punteros en este código