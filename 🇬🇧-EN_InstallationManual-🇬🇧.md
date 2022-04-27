# 1. Hardware and software requirements.-

## 1.1. Minimum requirements:

| Name | Definition |
| ------------- | ------------- |
| Processor | CPU 2 Cores at 1.5 GHZ |
| RAM | 4GB |
| Storage | 2GB |
| ------------- | ------------- |
| SW. | Windows 10, MacOS 11 or Linux |
| Java | JDK 1.8, JRE 8 |
| Maven | 3.0.8 |
| BDD | MySQL |
| SDI | Visual Code 1.44, NetBeans 8, IntelliJ 2020 |

## 1.2. Recommended Requirements:

| Name | Definition |
| ------------- | ------------- |
| Processor | CPU 4 Cores at 2.8 GHZ |
| RAM | 8GB |
| Storage | 4GB |
| ------------- | ------------- |
| SW. | Windows 10, MacOS 11 or Linux |
| Java | JDK 1.8, JRE 8 |
| Maven | 3.0.8 |
| BDD | MySQL |
| SDI | Visual Code 1.66, NetBeans 10, IntelliJ 2022 |

# 2. Installation.-

Through this [link](https://www.oracle.com/es/java/technologies/javase/javase8-archive-downloads.html#license-lightbox) you have all the files to download and install Java in the different S.O.

Also with this [link](https://maven.apache.org/download.cgi) you have the files in compressed format for the download, decompression and installation of Maven.

## 2.1. Windows:

We check with the `java -version` command our version of Java on our computer.

We add the following to the PATH environment variables: 

```
C:\apache-maven-3.8.3\bin
```

, and create a system variable with name MAVEN_HOME and value `C:\apache-maven-3.8.3`.

With the `mvn -version` command we check if we have successfully completed our installation.

## 2.2. MacOS:

We check if we have Java installed on Mac with the `java -version` command.

Through the Maven download link we will attribute the relevant permissions with the following command <br>

```
chown -R root:yourusername Downloads/apache-maven*
```

## 2.3. Linux:

We will proceed to use the following commands:

```
$ sudo apt-get update
$ sudo apt install openjdk-XX-jdk
$ java-version
```

And for Maven:

```
$ sudo apt update
$ sudo apt install maven
```

And we check that it has been installed correctly with the command `$ mvn -version`.
