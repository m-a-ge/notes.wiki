JavaScript cheatsheet


- [JavaScript Best Practices](https://github.com/m-a-ge/notes/wiki/JavaScript-Best-Practices)

# Syntax

## Core syntax
```js
// single-line comment

/*
    Multi-line comment
*/

// declaring a variables
var x; 
var x = 6;
var x = 1, y = 2, z = 3; // not recommended

x = 3 + y; // assignment 

foo(x, y); // function call
obj.bar(3); // calling method 'bar' of object 'obj'

// A conditional statement
if (x === 0) {
  x = 123;
}

// Defining a function
function func1(param1, param2) {
  return param1 + param2;
}

```


## Logic Flow

### Conditionals 
```js
// typical conditinal statemet
var x;
if (y >= 0) {
  x = y;
} else {
  x = -y;
}
// ^^^ the same result as above but as an expression
var x = y >= 0 ? y : -y;
// you can use expressions as a function arguments
myFinction(y >= 0 ? y : -y) {}


if (myvar === 0) {
  // then
} else if (myvar === 1) {
  // else-if
} else if (myvar === 2) {
  // else-if
} else {
  // else
}

if (x < 0) return -x;

switch (fruit) {
  case 'banana':  // === equality operator is used
    // ...
    break;
  case 'apple':
    break;
  default:  // all other cases
    // ...
}
```

### Loops
```js
// for loop
for (var i=0; i < arr.length; i++) {
  console.log(arr[i]);
}

// while loop
var i = 0;
while (i < arr.length) {
  console.log(arr[i]);
  i++;
}

do {
  // always execute at least once
} while (condition);

break; // leaves the loop
continue; // starts a new loop iteration
```

## Functions
```js
function add(param1, param2) {
  return param1 + param2;
}

add(6,1); // 7

// preferred
var add = function (param1, param2) {
  return param1 + param2;
};

// function expression
someOtherFunction(function (p1, p2) { ... });

// function declarations are hosted
function foo() {
  bar(); // Ok, bar is hoisted
  function bar() {
    // ...
  }
}
// variables are also hoisted
function foo() {
  bar(); // Ok, bar is hoisted
  var bar = function () {
    // ...
  }
}

// Special variable arguments
function f() { return arguments }
var args = f('a', 'b', 'c');
args.length; // 3
args[0] // 'a'


// COMMON PATTERN FOR ASSIGNING DEFAULT VALUES TO PARAMETS
function pair(x, y) {
  x = x || 0; // (1)
  y = y || 0;
  return [ x, y ];
}

// ENFORCING AN ARITY
function pair(x, y) {
  if (arguments.length !== 2) {
    throw new Error('Need exactly 2 arguments');
  }
  // ...
}

// CONVERTING ARGUMENTS TO AN ARRAY
// 'arguments' is not an array, you cannot remove elements, etc
function toArray(arrayLikeObject) {
  return Array.prototype.slice.call(arrayLikeObject);
}
```

## Exception Handling
```js
function getPerson(id) {
  if (id < 0) {
    throw new Error('ID must not be negative: '+id);
  }
  return { id: id }; // normally: retrieved from db
}

function getPersons(ids) {
  var result = [];
  ids.forEach(function (id) {
    try {
      var person = getPerson(id);
      result.push(person);
    } catch (exception) {
      console.log(exception);
    }
  });
  return result;
}
// ^^^ result
getPersons([2, -5, 137]);
// [Error: ID must not be negative: -5]
// [ { id: 2 }, { id: 137 } ]
```

## Properties

```js
// value.propKey

var str = 'abc';
str.length // outputs 3
'abc'.length // also outputs 3
```
You can also invoke methods as properties of an object: `'hello'.toUpperCase()`

#### Creating property with dot operator
```js
var obj = {};
obj.foo = 123;  // creating a new property
// accessing the property of an object
console.log(obj.foo); // outputs 123
```
## Objects

```js
// Plain object
{
  firstName: 'Jane',
  lastName: 'Doe'
}

// Array, indexing starts from 0
['apple', 'banana', 'cherry']

// Regular expression
/^a+b+$
```

## Data types

### Booleans
#### Operators
Produce `true` or `false`:
- binary logical operators: `&&` (and), `||` (Or)
- Prefix logical operator: `!` (Not)
- Comparison operators: `>`, `>=`, `<`, `<=`
- Equality operators: `===`, `!==`, `==`, `!=`

`Boolean()` converts its parameter to a boolean
```js
Boolean(undefined) // false

Boolean(3) // true

Boolean({}) // true
```

### Numbers
All numbers in JavaScript are floating-point: `1 === 1.0 // true`

#### NaN and Infinity
```js
Number('xyz') // 'xyz' can't be converted to a number
NaN

3 / 0
Infinity

Math.pow(2, 1024) // number too large
Infinity
```
(-)Infinity is larger(smaller) than any other number (except NaN)

#### Operators
- Addition: `nuber1 + number2`
- Substraction: `nuber1 - number2`
- Multiplication: `nuber1 * number2`
- Division: `nuber1 / number2`
- Remainder: `nuber1 % number2`
- Increment: `++variable, variable++`
- Decrement: `--variable, variable--`
- Negate: `-value`
- Convert to number: `+value`

### Strings
```js
"Did she say \"Hello\"?" // \ escapes characters 

var str = 'abc';
str[1] // 'b'

'abc'.length // 3
```

### Checking for `undefined` or `null`
```js
if (x === undefined || x === null) {
  ...
}

// undefined and null are considered false
if (!x) {
  ...
}
```
**Be careful! `false`, `0`, `NaN` and `''` are also considered `false`**

### Checking data type or object type
```js
// typeof value
typeof true // 'boolean'
typeof 'abc' // 'string'
typeof {} // 'object' empty object literal
typeof [] // 'object' empty array literal
typeof null // 'object' this is a bug

// value instanceof Constr
var b = new Bar();
b instanceof Bar // true
{} instanceof Object // true
[] instanceof Array // true
[] instanceof Object // true // Array is a subconstructor of Object
```