<h1>Index</h1>

1)Minimum requirements<br>

2)Recommended Requirements<br>

3)Installation<br>

4)Windows<br>

5)Mac OS<br>

6)Linux<br>

<h1>1)Minimum requirements</h1>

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

<h1>2)Recommended Requirements</h1>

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

<h1>3)Installation</h1>

Through this [link](https://www.oracle.com/es/java/technologies/javase/javase8-archive-downloads.html#license-lightbox) you have all the files to download and install Java in the different S.O.<br>
Also with this [link](https://maven.apache.org/download.cgi) you have the files in compressed format for the download <br>, decompression and installation of Maven.

<h1> 4) Windows </h1>

We check with the java -version command our version of Java on our computer.
We add the following to the PATH environment variables: C:\apache-maven-3.8.3\bin , and create a system variable with name MAVEN_HOME and value C:\apache-maven-3.8.3.
With the mvn -version command we check if we have successfully completed our installation.

<h1> 5) MacOS </h1>

We check if we have Java installed on Mac with the java -version command.
Through the Maven download link we will attribute the relevant permissions with the following command <br>

"chown -R root:yourusername Downloads/apache-maven*" .


<h1> 6) Linux </h1>

We will proceed to use the following commands: <br>
$ sudo apt-get update<br>
$ sudo apt install openjdk-XX-jdk<br>
$ java-version.<br>

And for Maven :<br>
$ sudo apt update<br>
$ sudo apt install maven<br>
And we check that it has been installed correctly with the command $ mvn -version.<br>