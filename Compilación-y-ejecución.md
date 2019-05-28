## Compilar y ejecutar en Google Test
### Compilación
Para compilar nuestros tests necesitamos incluir todos aquellos ficheros necesarios para la ejecución de los test. En nuestro caso con el framework y la aplicación de prueba de la calculadora necesitamos los siguientes:
 * Framework
   1. AllTests.cpp
   2. test_clase.cpp
 * Aplicación
   1. calculadora.cpp                                                                                               

Así pues, con el terminal en la carpeta del framework ejecutamos el siguiente comando:  
            
 `g++ -DGOOGLE_TEST_ENABLED AllTests.cpp test_clase.cpp ../Codi/calculadora.cpp -o gtest -lgtest -lpthread`

Nota: En este caso incluimos ../Codi/ al archivo calculadora.cpp debido a que el este archivo se encuentra en la carpeta Codi, un directorio mas arriba del que esta situado el terminal. Adaptar este comando a vuestra estructura.

### Ejecución
Una vez compilado nuestro test sin errores, procedemos a la ejecución de los mismos. Para ello simplemente ejecutamos el siguiente comando:

 `./gtest`

Nota: En este caso ejecutamos gtest ya que en el comando de compilación hemos llamado gtest al archivo de salida en la opción "-o". De nuevo adaptar esto a cómo le queráis llamar.

Una vez ejecutado deberia apareceros por pantalla algo similar a lo siguiente:

    
    [==========] Running 2 tests from 1 test case.               
    [··········] Global test environment set-up.            
    [··········] 2 tests from ctest_calculadora  
    [ RUN      ] ctest_calculadora.test_cal_run_tests               
    [       OK ] ctest_calculadora.test_cal_run_tests (0 ms)        
    [ RUN      ] ctest_calculadora.test_suma               
    [       OK ] ctest_calculadora.test_suma (0 ms)     
    [----------] 2 tests from ctest_calculadora (0 ms total)              

    [----------] Global test environment tear-down           
    [==========] 2 tests from 1 test case ran. (0 ms total)            
    [  PASSED  ] 2 tests. 

## Compilar y ejecutar en CppUnit Test
### Compilación
Al igual que en el caso anterior con Google Test, para compilar nuestros tests necesitamos incluir todos los ficheros necesarios para la ejecución de los test. En este caso los mismos que en el caso anterior.
 * Framework
   1. AllTests.cpp
   2. test_clase.cpp
 * Aplicación
   1. calculadora.cpp                                                                                               

Después de recordar esto, con el terminal en la carpeta del framework ejecutamos el siguiente comando, esta vez para el framework de CppUnit:  
            
 `g++ -DCPPUNIT_TEST_ENABLED AllTests.cpp test_calculadora.cpp ../Codi/calculadora.cpp -o cppUnit -lcppunit`

Nota: En este caso incluimos ../Codi/ al archivo calculadora.cpp debido a que el este archivo se encuentra en la carpeta Codi, un directorio mas arriba del que esta situado el terminal. Adaptar este comando a vuestra estructura.

### Ejecución
Otra vez igual que en el caso de Google Test, una vez compilado nuestro test sin errores, procedemos a la ejecución de los mismos. Para ello simplemente ejecutamos el siguiente comando:

 `./cppUnit`

Nota: En este caso ejecutamos cppUnit ya que en el comando de compilación hemos llamado cppUnit al archivo de salida en la opción "-o". De nuevo adaptar esto a cómo le queráis llamar.

Una vez ejecutado deberia apareceros por pantalla algo similar a lo siguiente:

    
    (anonymous namespace)::ctest_calculadoratest_cal_run_tests::runtest_cal_run_tests : OK
    (anonymous namespace)::ctest_calculadoratest_suma::runtest_suma : OK 
    OK (2)

