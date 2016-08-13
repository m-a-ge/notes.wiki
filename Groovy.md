
## Other Non-Java Languages on the JVM

* Groovy<br/>Most mature and easiest for Java developers to learn
* Scala<br/>Statically typed with immutables; a good transitional language from OOP to functional programming
* Clojure<br/>Lisp on the JVM; pure functional language with immutables
* JRuby<br/>Compiles Ruby
* Jython<br/>Compiles Python

## Installing Groovy

**Prerequisite**: JDK should be already installed

Download applicable distribution from http://groovy-lang.org/download.html

And set `GROOVY_HOME` environment variable accordingly 

You can also use _Groovy enVironment Manager_ (UNIX)

## Tools

* `groovyc` - compiler<br/>
`> groovyc hello_world.groovy // creates hello_world.class`<br/>
NOTE: The Groovy compiler knows how to compile Java, too
* `groovy` - command for running Groovy code<br/>
`> groovy -e 'println InetAddress.localHost' // prints name and IP address of host system`<br/>
`groovy hello_world.groovy `
* `groovysh` - groovy shell 
* `groovyConsole` - a simple IDE distributed with the language (something similar to Python`s IDLE)

## The Language

### Automatic imports
In Java, if you don’t add any import statements you get `java.lang.*` automatically.

In Groovy, if you don’t add any import statements, you get:
```groovy
java.lang.*
java.util.*
java.net.*
java.io.*
java.math.BigInteger
java.math.BigDecimal
groovy.lang.*
groovy.util.* 
```
Groovy classes therefore have far fewer import statements than Java classes. 

### assert
Java has an `assert` keyword that is rarely used and turned off by default.

Groovy uses a "power assert" that returns a lot of information when it fails
```groovy
int x = 3 
int y = 4 
assert 7 == x + y // true, so returns nothing 
assert 7 == x + y + 1

Assertion failed:
assert 7 == x + y + 1
          |  | | | |
          |  3 7 4 8
          false
```
All that extra debugging information means most Groovy developers use `assert` in all their tests 

### The `def` keyword
**Groovy is optionally typed**. If you declare a variable to be of type `String`, or `Date`, or `Employee`, then that’s all that can be assigned to them.
```groovy
Integer x = 1 
x = 'abc' // throws ClassCastException
```

The `def` keyword tells the compiler we are not declaring a type, which will be determined at runtime.
```groovy
def x = 1 
assert x.getClass() == Integer

x = new Date() 
assert x.getClass() == Date

x = 'abc' 
assert x.getClass() == String
```
In [Grails](https://github.com/m-a-ge/notes/wiki/Grails), properties in domain classes — which are mapped to database tables — require actual data types. The `def` keyword is often used as the return type on controller methods, however.


### Numbers
Groovy uses the same numeric types as Java, **but there are no primitives in Groovy**. Instead, Groovy uses the wrapper classes (like `Integer`, `Double`, and `Boolean`) for **any primitive values**.

The default type for a non-floating point literal is `Integer` or longer:

_Non-floating point literals_
```groovy
assert 3.getClass() == Integer
assert 33333333333333.getClass() == Long
assert 33333333333333333333333.getClass() == BigInteger
```

Groovy uses `BigDecimal` for all floating-point literals and arithmetic calculations.
_Floating-point values_
```groovy
(2.5).getClass() == java.math.BigDecimal
(2/3).getClass() == java.math.BigDecimal
```

Unlike Java, division is done at `BigDecimal` levels even if both arguments are integers. If you want integer division, use the `intdiv` method in `java.lang.Number`.


## Ways to run Groovy code

You can compile it with `groovyc` compiler or you can also run scripts without compiling in `groovysh`

## "Hello, World!" in Groovy

```groovy
void sayHello(String name) {
  println "Hello, ${name}!"
}

sayHello('Dolly')
```

## References
Special thanks to **Ken Kousen**

* https://www.safaribooksonline.com/library/view/learning-path-groovy/9781491958148/