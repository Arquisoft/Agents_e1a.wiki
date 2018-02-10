# Instalacion de Maven en Windows

En el proyecto va a ser fundamental el uso de Maven aqui una breve explicacion de 
como descargarlo y configurarlo
En primer lugar descargamos Maven desde  https://maven.apache.org/download.cgi

Después añadimos a la variable Path la ruta de la carpeta bin que hemos descargado ,la variable M2_HOME con la ruta del fichero maven y asegurate de que la variable JAVA_HOME señale al jdk de Java
  * Deberia de quedar asi 
    * Path     |  C:\Usuario\apache-maven-3.5.2\bin
    * M2_HOME  |  C:\Usuario\apache-maven-3.5.2
    * JAVA_HOME|  C:\Program Files (x86)\Java\jdk1.8.0_144

Para asegurarte de que funciona escribe en la consola mvn -v y te deberia aparecer
la ubicacion de Maven de Java y las especificaciones del sistema operativo
