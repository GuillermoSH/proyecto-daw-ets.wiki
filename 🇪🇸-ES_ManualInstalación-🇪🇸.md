# Índice

- Requisitos de hardware y software.-
  - Requisitos mínimos 
  - Requisitos recomendados
- Instalación.-
  - Windows.-
  - MacOS.-
  - Linux.-

# Requisitos de hardware y software.-

## Requisitos mínimos:

| Nombre | Definición |
| ------------- | ------------- |
| Procesador  | CPU 2 Núcleos a 1,5 GHZ  |
| RAM  | 4 GB |
| Almacenamiento | 2 GB |
| ------------- | ------------- |
| S.O. | Windows 10, MacOS 11 o Linux |
| Java | JDK 1.8 , JRE 8 |
| Maven | 3.0.8 |
| BDD | MySQL |
| IDE | Visual Code 1.44, NetBeans 8, IntelliJ 2020 |

## Requisitos Recomendados:

| Nombre | Definición |
| ------------- | ------------- |
| **Procesador**  | CPU 4 Núcleos a 2.8 GHZ  |
| **RAM**  | 8 GB |
| **Almacenamiento** | 4 GB |
| ------------- | ------------- |
| **S.O.** | Windows 10, MacOS 11 o Linux |
| **Java** | JDK 1.8 , JRE 8 |
| **Maven** | 3.0.8 |
| **BDD** | MySQL |
| **IDE** | Visual Code 1.66, NetBeans 10, IntelliJ 2022 |

# Instalación.-

A través de este [enlace](https://www.oracle.com/es/java/technologies/javase/javase8-archive-downloads.html#license-lightbox) tienes todos los ficheros para descargar e instalar Java en los distintos S.O.

Además con este [enlace](https://maven.apache.org/download.cgi) tienes los ficheros en formato comprimido para la descarga, descompresión e instalación de Maven.

## Windows:

Comprobamos con el comando `java -version` nuestra versión de Java en nuestro equipo.

Añadimos a las variables de entorno PATH lo siguiente: 

```
C:\apache-maven-3.8.3\bin
```

, y creamos una variable del sistema con nombre MAVEN_HOME y con valor `C:\apache-maven-3.8.3`.

Con el comando `mvn -version` coomprobamos si hemos realizado con éxito nuestra instalación.

## MacOS:

Comprobamos si tenemos instalado Java en Mac con el comando `java -version`.

Mediante el enlace de descarga Maven atribuiremos los permisos pertinentes con el siguiente comando:

```
chown -R root:nombredetuusuario Downloads/apache-maven*
```

## Linux:

Procederemos a utilizar los siguientes comandos:

```
$ sudo apt-get update
$ sudo apt install openjdk-XX-jdk
$ java -version.
```

Y para Maven:

```
$ sudo apt update
$ sudo apt install maven
```

Y comprobamos que se ha instalado correctamente con el comando `$ mvn -version`.

