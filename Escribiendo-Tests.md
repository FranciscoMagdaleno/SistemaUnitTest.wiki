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
En este archivo solo es necesario modificar el interior del namespace, creando tantos test suite como sean necesarios y con tantos tests como necesitemos. El resultado sera algo similar a lo siguiente:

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
