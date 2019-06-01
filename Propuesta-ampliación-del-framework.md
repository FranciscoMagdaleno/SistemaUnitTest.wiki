# Requisitos del framework
Para poder ampliar este framework añadiendole otro nuevo a los ya incluidos Google Test y CppUnit, necesitamos que este que vamos a incluir cumpla básicamente dos requisitos.
1. Posibilidad de crear un test suite vacío.
2. Posibilidad de añadir tests dinamicamente al test suite.

Cumpliendo estos dos requisitos probablemente podamos añadirlo sin grandes problemas ni cambios sobre lo ya existente.
En caso de que no los cumpla, no quiere decir que no se pueda añadir pero es probable que necesites modificar la estructura/transformación ya existente.

# Añadiendo un nuevo framework
Para añadir un nuevo framework necesitaremos modificar 3 de los 4 ficheros en los que se basa este framework. Estos ficheros son:
* AllTests.cpp
* test_clase.cpp
* test.h 

A continuación vamos a ver que cambios necesitamos hacer en cada uno de ellos.
## AllTest.cpp y test_clase.cpp
En estos dos archivos necesitamos hacer la misma modificación. Esta modificación consiste en añadir las librerias necesarios del framework que estamos introduciendo quedando el codigo de la siguiente forma.

**AllTests.cpp**

    #include "gtest/gtest.h"
    
    #include <cppunit/TestCase.h>
    #include <cppunit/TestRunner.h>
              .
              .
              .

    <NUEVAS LIBRERIAS>

    int MAIN {
       RUN_TESTS()
    }

**test_clase.cpp**

    #include "gtest/gtest.h"
    
    #include <cppunit/TestCase.h>
    #include <cppunit/TestRunner.h>
              .
              .
              .

    <NUEVAS LIBRERIAS>

    namespace
    {
       TEST_SUITE_BEGIN(X)
       TEST_METHOD(X,Y)
       TEST_SUITE_END()
    }

Por ultimo necesitamos hacer la modificación más importante sobre el framework. Este cambio consiste en la definición de la macros para este nuevo framework que queremos introducir. Recordad introducir todas las macros que existen en para los frameworks existentes, si no, podríais utilizar macros que no están definidas en alguno de ellos. El resultado seria el siguiente:

**test.h**

    #ifdef GOOGLE_TEST_ENABLED
    #define CHECK_EQ_INT ASSERT_EQ
              .
              .
              .
    #endif

    #ifdef CPPUNIT_TEST_ENABLED
    #define CHECK_EQ_INT CPPUNIT_ASSERT_EQUAL(X,Y)
              .
              .
              .
    #endif

    #ifdef FRAMEWORK_X_ENABLED
    #define CHECK_EQ_INT ASSERT_FRAMEWORK_X(X,Y)
              .
              .
              .
    #endif

Tras realizar los cambios mencionados anteriormente, ya tandremos el nuevo framework introducido en esta solución.
