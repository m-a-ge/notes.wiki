
## Other Non-Java Languages on the JVM

* Groovy
* Scala
* Clojure (often compare to LISP)
* JRuby
* Jython

## Installing Groovy

**Prerequisite**: JDK should be already installed

Download applicable distribution from http://groovy-lang.org/download.html

And set `GROOVY_HOME` environment variable accordingly 

You can also use _Groovy enVironment Manager_ (UNIX)

## Ways to run Groovy code

You can compile it with `groovyc` compiler or you can also run scripts without compiling in `groovysh`

## "Hello, World!" in Groovy

```groovy
void sayHello(String name) {
  println "Hello, ${name}!"
}

sayHello('Dolly')
```

```groovy
groovy -e "println InetAddress.localHost"
```