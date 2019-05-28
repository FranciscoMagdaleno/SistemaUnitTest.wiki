# Instalación gcc
1. Abrimos un terminal

2. Ejecutamos el siguiente comando: `sudo apt-get install gcc`

# Instalación g++
1. Abrimos un terminal

2. Ejecutamos el siguiente comando: `sudo apt-get install g++`

# Instalación Google Test
1. Abrimos un terminal

2. Ejecutamos el siguiente comando: `sudo apt-get install libgtest-dev`

3. Ejecutamos el siguiente comando para instalar cmake:`sudo apt-get install cmake`

4. A continuación cambiamos de directorio para poder construir la libreria de google test: `cd /usr/src/gtest`

5. Ejecutamos el comando: `sudo cmake CMakeLists.txt`

6. Seguimos ejecutando un make: `sudo apt-get install libgtest-dev`

7. Para finalizar ejecutamos:  `cp *.a /usr/lib`

# Instalación CppUnit Test 
1. Abrimos un terminal

2. Ejecutamos el siguiente comando: `sudo apt-get install libcppunit-doc libcppunit-dev`