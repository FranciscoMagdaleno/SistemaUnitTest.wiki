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

Nota: En este caso incluimos es gtest ya que en el comando de compilación hemos llamado gtest al archivo de salida en la opción "-o". De nuevo adaptar esto a cómo le queráis llamar.


