# Que es el coverage?
Cómo bien sabemos, todo el código C/C++ está formado por una serie de objetos y/o similares con sus funciones. Para testear esto seria ideal que nuestro código de test llamara a todas estas funciones y ejecutara cada una de sus lineas de código. El porcentaje de lineas ejecutadas con nuestro código de test es lo que se llama coverage. a mayor porcentaje de lineas de código probadas menor probabilidad de obtener un error inesperado en el futuro. Cómo es lógico, realizar este proceso manualmente es inviable, así que existen herramientas que lo hacen por nosotros. A continuación vamos a explicar cómo hacer este proceso.

# Cómo realizar coverage testing
Para poder realizar coverage testing necesitamos la herramienta gcov, la cual ya viene introducida como utilidad con GCC y G++, así que no tendremos que preocuparnos de instalar ninguna herramienta más.

Para realizar coverage sobre nuestro codigo lo primero que tendremos que hacer es compilar nuestro codigo de una forma muy similar a la explicada en el apartado de compilacion y ejecución, solo tendremos que añadir un nuevo parametro al comando. Este nuevo parametro es `--coverage` quedando el comando de la siguiente forma:

**Para Google Test**

`g++ -DGOOGLE_TEST_ENABLED --coverage ../AppEjemplo/calculadora.cpp AllTests.cpp test_clase.cpp -o test -lgtest -lpthread`

**Para CppUnit**

`g++ -DCPPUNIT_TEST_ENABLED --coverage ../AppEjemplo/calculadora.cpp AllTests.cpp test_clase.cpp -o test -lcppunit`

> Nota: los resultados seran iguales en ambos casos. Estos comandos estan realizados dentro de la carpeta con los archivos de test.

Una vez realizado uno de estos comandos se generaran los siguientes archivos:

* calculadora.gcno
* AllTests.gcno
* test_clase.gcno
* test

A continuación debemos ejecutar el ejecutable que acabamos de crear, en este caso el archivo test de la siguiente forma `./test`. Esto nos generar algunos archivos más, en este caso:

* calculadora.gcda
* AllTests.gcda
* test_clase.gcda

Cuando ya hemos generados todos los archivos mencionados anteriormente, ya estamos dispuestos para obtener los resultados de nuestro coverage testing. Para ello, ejecutamos el siguiente comando:

`gcov -abcfu calculadora.cpp`

Esto nos mostrará por pantalla los resultados del coverage test de una forma similar a la siguiente:

    Function '_ZN11Calculadora7calculaEv'
    Lines executed: 86.67% of 15
    No branches 
    No calls

    Function '_ZN11Calculadora5modulEv'
    Lines executed: 100.00% of 5
    No branches 
    No calls
                  ·
                  ·
                  ·
    File '../AppEjemplo/calculadora.cpp'
    Lines executed:61.64% of 73
    Branches executed:21.95% of 41
    Taken at least once:19.51% of 41
    Calls executed:32.00% of 25
    Creating 'calculadora.cpp.gcov'
                  ·
                  ·
                  ·
