# Que es el coverage?
Cómo bien sabemos, todo el código C/C++ está formado por una serie de objetos y/o similares con sus funciones. Para testear esto seria ideal que nuestro código de test llamara a todas estas funciones y ejecutara cada una de sus lineas de código. El porcentaje de lineas ejecutadas con nuestro código de test es lo que se llama coverage. a mayor porcentaje de lineas de código probadas menor probabilidad de obtener un error inesperado en el futuro. Cómo es lógico, realizar este proceso manualmente es inviable, así que existen herramientas que lo hacen por nosotros. A continuación vamos a explicar cómo hacer este proceso.

# Cómo realizar coverage testing
Para poder realizar coverage testing necesitamos la herramienta gcov, la cual ya viene introducida como utilidad con GCC y G++, así que no tendremos que preocuparnos de instalar ninguna herramienta más.

Para realizar coverage sobre nuestro codigo lo primero que tendremos que hacer es compilar nuestro codigo de una forma muy similar a la explicada en el apartado de compilacion y ejecución, solo tendremos que añadir un nuevo parametro al comando. Este nuevo parametro es `--coverage` quedando el comando de la siguiente forma:

`g++ -DGOOGLE_TEST_ENABLED --coverage ../Codi/calculadora.cpp AllTests.cpp test_calculadora.cpp -o test -lgtest -lpthread`

`g++ -DCPPUNIT_TEST_ENABLED --coverage ../Codi/calculadora.cpp AllTests.cpp test_calculadora.cpp -o test -lcppunit`

`./test`

`gcov -abcfu calculadora.cpp`

