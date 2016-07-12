This is a place to store different Java-related notes

A list of covered topics:
* [RegExps in Java](https://github.com/m-a-ge/notes/wiki/RegExp-in-Java)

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
