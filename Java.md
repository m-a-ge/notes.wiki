TO DO:
* http://www.java-examples.com/

Topics:

1. [Java Overview](https://github.com/m-a-ge/notes/wiki/Java-Overview)
2. [Java Versions](https://github.com/m-a-ge/notes/wiki/Java-Versions)
3. [Programming in Java: Basic Concepts](https://github.com/m-a-ge/notes/wiki/Programming-in-Java:-Basic-Concepts)
4. [Basics of OOP in Java](https://github.com/m-a-ge/notes/wiki/Basics-of-OOP-in-Java)
5. [Basics of Java Syntax](https://github.com/m-a-ge/notes/wiki/Basics-of-Java-Syntax)
6. [Handling Exceptions in Java](https://github.com/m-a-ge/notes/wiki/Handling-Exceptions-in-Java)
7. [Java IO Libraries](https://github.com/m-a-ge/notes/wiki/Java-IO-Libraries)
8. [Java Style Guidelines](https://github.com/m-a-ge/notes/wiki/Java-Style-Guidelines)
9. [Primitive data types in Java](https://github.com/m-a-ge/notes/wiki/Primitive-data-types-in-Java)
10. [Reference types in Java](https://github.com/m-a-ge/notes/wiki/Reference-types-in-Java)
11. [Type Conversion in Java](https://github.com/m-a-ge/notes/wiki/Type-Conversion-in-Java)
12. [How To Develop A Class in Java](https://github.com/m-a-ge/notes/wiki/How-To-Develop-A-Class-in-Java)
13. [Java library](https://github.com/m-a-ge/notes/wiki/Java-library-(the-API))

Code Review:
* [Java Code Review](https://github.com/m-a-ge/notes/wiki/Java-Code-Review)

Practical examples:
* [RegExps in Java](https://github.com/m-a-ge/notes/wiki/RegExp-in-Java)


# Other Non-Java Languages on the JVM

* Groovy<br/>Most mature and easiest for Java developers to learn
* Scala<br/>Statically typed with immutables; a good transitional language from OOP to functional programming
* Clojure<br/>Lisp on the JVM; pure functional language with immutables
* JRuby<br/>Compiles Ruby
* Jython<br/>Compiles Python

# Build automation Software for Java

- Ant - `build.xml`
- Gradle - `build.gradle`
- [Maven](https://github.com/m-a-ge/notes/wiki/Maven) - `pom.xml`

## Java + Gradle
```bash
./gradlew
./gradlew clean build
```

# Configuration

## Adding self-signed certificate to JVM keystore

```sh
echo -n | openssl s_client -connect example.com:443 | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > /tmp/examplecert.crt
openssl x509 -in /tmp/examplecert.crt -text
sudo keytool -import -trustcacerts -keystore /usr/lib/jvm/java-8-openjdk-amd64/jre/lib/security/cacerts -storepass changeit -noprompt -alias mycert -file /tmp/examplecert.crt
```

## Notes

Find out about dependencies for compiled classes:
```
javap ClassName
```

Execute compiled Groovy classes:
```
java -cp $GROOVY_HOME/embeddable/groovy-all-2.4.7.jar:. class_name # unix
or
java -cp %GROOVY_HOME%\embeddable\groovy-all-2.4.7.jar:. class_name # windows
```