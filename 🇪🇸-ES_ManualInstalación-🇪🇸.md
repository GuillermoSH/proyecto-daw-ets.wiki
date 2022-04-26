<h1>Índice</h1>

1)Requisitos mínimos <br>

2)Requisitos recomendados<br>

3)Instalación<br>

4)Windows<br>

5)MacOS<br>

6)Linux<br>

<h1>1)Requisitos mínimos</h1>

| Nombre | Definición |
| ------------- | ------------- |
| Procesador  | CPU 2 Núcleos a 1,5 GHZ  |
| RAM  | 4 GB |
| Almacenamiento | 2 GB |
| ------------- | ------------- |
| S.O. | Windows 10, MacOS 11 o Linux |
| Java | JDK 1.8 , JRE 8 |
| Maven | 3.0.8 |
| BDD | Mysql |
| IDE | Visual Code 1.44, NetBeans 8, IntelliJ 2020 |

<h1>2)Requisitos Recomendados</h1>

| Nombre | Definición |
| ------------- | ------------- |
| Procesador  | CPU 4 Núcleos a 2.8 GHZ  |
| RAM  | 8 GB |
| Almacenamiento | 4 GB |
| ------------- | ------------- |
| S.O. | Windows 10, MacOS 11 o Linux |
| Java | JDK 1.8 , JRE 8 |
| Maven | 3.0.8 |
| BDD | Mysql |
| IDE | Visual Code 1.66, NetBeans 10, IntelliJ 2022 |

<h1>3)Instalación</h1>

A través de este  [enlace](https://www.oracle.com/es/java/technologies/javase/javase8-archive-downloads.html#license-lightbox) tienes todos los ficheros para descargar e instalar Java en los distintos S.O.<br>
Además con este [enlace](https://maven.apache.org/download.cgi) tienes los ficheros en formato comprimido para la descarga <br>, descompresión e instalación de Maven.

<h1> 4)Windows </h1>

Comprobamos con el comando java -version nuestra versión de Java en nuestro equipo.
Añadimos a las variables de entorno PATH lo siguiente: C:\apache-maven-3.8.3\bin , y creamos una variable del sistema con nombre MAVEN_HOME y con valor C:\apache-maven-3.8.3.
Con el comando mvn -version coomprobamos si hemos realizado con éxito nuestra instalación.

<h1> 5)MacOS </h1>

Comprobamos si tenemos instalado Java en Mac con el comando java -version.
Mediante el enlace de descarga Maven atribuiremos los permisos pertinentes con el siguiente comando <br>

"chown -R root:nombredetuusuario Downloads/apache-maven*" .


<h1> 6)Linux </h1>

Procederemos a utilizar los siguientes comandos: <br>
$ sudo apt-get update<br>
$ sudo apt install openjdk-XX-jdk<br>
$ java -version.<br>

Y para Maven :<br>
$ sudo apt update<br>
$ sudo apt install maven<br>
Y comprobamos que se ha instalado correctamente con el comando $ mvn -version.<br>
