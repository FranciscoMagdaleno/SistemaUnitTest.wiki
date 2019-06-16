# Escribir Tests
Quieres saber donde esta fallando tu aplicación? pues vamos a testearla con este framework.

## Estructura del proyecto
Este framework esta basado en 4 archivos:
 * Archivo main (AllTests.cpp)
 * Archivo ejecutor de tests (test_clase.cpp)
 * Archivo con la lógica de tests (test_clase.test) 
 * Archivo de macros de la solución (test.h)
                                                                    
Mi recomendación para seguir la misma estructura de la explicación es que separéis el código de vuestro proyecto del código de los test, quedando de la siguiente forma:

![image](https://user-images.githubusercontent.com/18424748/58715190-a1091100-83c6-11e9-8e82-7d4f1fef8f03.png)

Sois libres de utilizar otra estructura y adaptarla a vuestro gusto, pero recordar adaptar el código a vuestra estructura.
Una vez estructurados los ficheros podemos comenzar a escribir los test para testear nuestro proyecto.

## Escribiendo tests
Una vez estructurado el proyecto como acabamos de ver anteriormente, vamos a ver como escribir los tests. Con esta estructura es muy sencillo crear test, tan solo necesitamos modificar 2 de los 4 archivos anteriores, estos son: 
 1. test_clase.cpp
 2. test_clase.test 
                                                                                               
A continuación, vamos a ver que necesitamos hacer en cada uno de ellos.

### test_clase.cpp
En este fichero solo es necesario modificar el interior del namespace, creando tantos test suite como sean necesarios y con tantos tests como necesitemos. El resultado sera algo similar a lo siguiente:

    namespace
    {
       TEST_SUITE_BEGIN(test_suiteX)
       TEST_METHOD(test_suiteX,testX1)
       TEST_METHOD(test_suiteX,testX1)
                   .
                   .
                   .
       TEST_METHOD(test_suiteX,testX15)
       TEST_SUITE_END()

       TEST_SUITE_BEGIN(test_suiteY)
       TEST_METHOD(test_suiteY,testY1)
       TEST_METHOD(test_suiteY,testY2)
       TEST_METHOD(test_suiteY,testY3)
       TEST_SUITE_END()
                   .
                   .
                   .
    }


### test_clase.test
Este fichero es c++ puro así que no tiene gran dificultad. Aquí deberemos implementar los test que hemos declarado anteriormente en el fichero "test_clase.cpp". Para ello necesitaremos incluir al principio del fichero los archivos necesarios de la clase que vamos a utilizar, en nuestro caso, con la estructura mencionada al inicio de esta pagina y ejecutando los test de prueba sobre el ejemplo de la calculadora, necesitaremos el siguiente archivo:

 `#include "../Codigo/calculadora.hpp"`

A continuación, creamos los objetos necesarios para la ejecución y comprobación de los test, de nuevo, en nuestro caso, necesitamos un objeto calculadora el cual pondremos a prueba.

 `static Calculadora c;`

Después de estos dos sencillos pasos, ya podemos comenzar a crear los propios tests. Recordad que es necesario crear todos los tests que hayamos declarado en el anterior fichero o si no nuestro código no compilará. Por ejemplo, si queremos testear la ejecución de una suma necesitaremos una función similar a la siguiente:

    void test_suma()
    {
        //Preparamos nuestro objeto
        c.setNum1(2);
        c.setNum(5);
        c.setOp('+');
        //Comprobamos los resultados
        CHECK_NE(c.getNum1(),c.getNum2());
        CHECK_LT(c.getNum2(),c.getNum1());
        CHECK_GT(c.getNum1(),c.getNum2());
        CHECK_GT(exp,c.getNum1());
        CHECK_EQ_INT(7,c.calcula());
    }
        
   Podeis encontrar toda la información acerca de las macros disponibles consultando la [documentación.](https://github.com/FranciscoMagdaleno/SistemaUnitTest/blob/master/SistemaUnitTest.pdf)    