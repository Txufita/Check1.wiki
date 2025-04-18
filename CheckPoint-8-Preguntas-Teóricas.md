
# CheckPoint 8 Preguntas Teóricas 

## ¿Qué tipo de bucles hay en JS?


En JavaScript los bucles (loops) son utilizados para realizar tareas repetitivas en base a una condición. Las condiciones típicamente devuelven true (verdadero) o false(falso) al ser evaluados. El bucle continuará ejecutándose hasta que la condición devuelva  false.

Los tres tipos más comunes de bucles son:

**for**
**while**
**do while**


### for loop

**Sintaxis**

`for ([initializacion]); [condicion]; [expresion-final]) {`
   `// sentencias`
`}`

La sentencia **for** en javascript consiste de tres expresiones y una declaración:

**Descripción**

Inicialización - Sucede antes de la primera ejecución del bucle. Esta expresión es comúnmente utilizada para crear contadores. Las variables creadas tienen un alcance (scope) limitado al cuerpo del bucle. Una vez que el bucle ha terminado su ejecución las variables son destruidas.
condición - Expresión que es evaluada antes de la ejecución de cada iteración. Si se omite, esta expresión es evaluada como verdadera. Si devuelve true, la sentencia del cuerpo del bucle se ejecuta. Si devuelve false, el bucle se detiene.
expresión-final - Expresión que se ejecuta luego de cada iteración. Usualmente es utilizada para incrementar un contador. Pero también puede ser utilizada para decrementar el contador.


Sentencia o declaración - Código que será ejecutado repetidamente por el bucle.
Cualquiera de estas tres expresiones o la sentencia del cuerpo del bucle pueden ser omitidas. Los bucles **For** son comúnmente utilizados para contar un cierto número de iteraciones para repetir una sentencia. Puedes utilizar una sentencia **break** para salir del bucle antes que la expresión de condición devuelva false.

**Complicaciones comunes**

1. Exceder los límites del array.

Cuando recorremos un array utilizando los índices es fácil exceder los límites (ej. intentar referenciar el 4º elemento de un array de 3 elementos).

`    // Esto ocasionará un error.`
    `// Los límites del array serán excedidos.`
    `var arr = [ 1, 2, 3 ];`
    `for (var i = 0; i <= arr.length; i++) {`
       `console.log(arr[i]);`
    `}`

    `resultado:`
    `1`
    `2`
    `3`
    `undefined`
Hay dos maneras de arreglar este código. Que la condición sea `i < arr.length o i <= arr.length - 1.`

_Ejemplos_

Iterar a través de los enteros del 0-8

`for (var i = 0; i < 9; i++) {`
   `console.log(i);`
`}`

`resultado:`
`0`
`1`
`2`
`3`
`4`
`5`
`6`
`7`
`8`

Salir de un bucle antes que la condición evalúe a false

`for (var elefante = 1; elefante < 10; elefante+=2) {`
    `if (elefante === 7) {`
        `break;`
    `}`
    `console.info('elefante es ' + elefante);`
`}`

`resultado:`
`elefante es 1`
`elefante es 3`
`elefante es 5`

## for...in loop

La declaración **for...in** itera sobre las propiedades incontables de un objeto, en orden arbitrario. Para cada propiedad distinta, se pueden ejecutar sentencias.

`for (variable in object) {`
`...`
`}`

**Descripción**

Variable: Un nombre distinto es asignado a la variable en cada iteración.

Objeto: Objeto cuyas propiedades incontables (no de tipo symbol) son iteradas.

_Ejemplos_


`// Inicializar objecto.`
`a = { "a": "Athens", "b": "Belgrade", "c": "Cairo" }`

`// Iterar sobre las propiedades.`
`var s = ""`
`for (var key in a) {`
    `s += key + ": " + a[key];`
    `s += "<br />";`
    `}`
`document.write (s);`

`// Resultado:`
`// a: Athens`
`// b: Belgrade`
`// c: Cairo`

`// Inicializar el array (arreglo).`
`var arr = new Array("cero", "uno", "dos");`

`// Agregar algunas propiedades expando al array.`
`arr["naranja"] = "fruta";`
`arr["zanahoria"] = "vegetal";`

`// Iterar sobre las propiedades y elementos.`
`var s = "";`
`for (var key in arr) {`
    `s += key + ": " + arr[key];`
    `s += "<br />";`
`}`

`document.write (s);`

`// Output:`
`//   0: cero`
`//   1: uno`
`//   2: dos`
`//   naranja: fruta`
`//   zanahoria: vegetal`

`// Forma eficiente de obtener los índices (keys) de un objeto usando la expresión dentro de las condiciones del bucle for-in`

`var myObj = {a: 1, b: 2, c:3}, myKeys = [], i=0;`
`for (myKeys[i++] in myObj);`

`document.write(myKeys);`

`//Resultado:`
`//   a`
`//   b`
`//   c`

## for...of loop

La declaración **for...of** crea un bucle que itera a través de objetos iterables (incluyendo Array, Map, Set, el objeto Argumentos y así sucesivamente), llamando a una función de iteración con sentencias a ejecutar para el valor de cada propiedad distinta.


   ` for (variable of object) {`
        `statement`
    `}`

**Descripción**

Variable: En cada iteración se asigna un valor de una propiedad distinta a la variable.

Objeto: Objeto cuyas propiedades son iteradas.

_Ejemplos_

`Array`
    `let arr = [ "fred", "tom", "bob" ];`

    `for (let i of arr) {`
        `console.log(i);`
    `}`

    `// Resultado:`
    `// fred`
    `// tom`
    `// bob`
`Map`
    `var m = new Map();`
    `m.set(1, "negro");`
    `m.set(2, "rojo");`

    `for (var n of m) {`
        `console.log(n);`
    `}`

    `// Resultado:`
    `// 1,negro`
    `// 2,rojo`
`Set`
    `var s = new Set();`
    `s.add(1);`
    `s.add("rojo");`

    `for (var n of s) {`
        `console.log(n);`
    `}`

    `// Resultado:`
    `// 1`
    `// rojo`
`Arguments object`
    `// tu navegador debe tener soporte para el for..of loop`
    `// y variables con alcance-let (let-scoped) en bucles for`

    `function mostrarObjetoArguments() {`
        `for (let n of arguments) {`
            `console.log(n);`
        `}`
    `}`


    `mostrarObjetoArguments(1, 'rojo');`

    `// resultado:`
    `// 1`
    `// rojo`

## while loop

El bucle **while** empieza por evaluar la condición. Si la condición es verdadera (devuelve true), entonces las sentencias son ejecutadas. Si la condición es falsa (devuelve false), entonces las sentencias no son ejecutadas. Luego el bucle finaliza.

Aquí la sintaxis del bucle while:

Sintaxis:

`while (condicion)`

`{`

  `sentencia(s);`

`}`

Sentencia(s): Una sentencia es código que se ejecuta si la condición devuelve verdadero ( true ).

Condición: Es una expresión booleana (**Boolean**) que es evaluada antes de cada paso (iteración) por el bucle. Si esta condición evalúa a verdadero ( true ), las sentencias son ejecutadas. Cuando la condición evalúa a falso ( false ), la ejecución continúa con la siguiente sentencia luego del bucle **while**.

_Ejemplo:_

    `var i = 1;`
    `while (i < 10) `
    `{`
      `console.log(i);`
       `i++; // i=i+1 esto sería lo mismo `
    `}`

    `Resultado:`
    `1 `
    `2 `
    `3 `
    `4`
    `5`
    `6`
    `7`
    `8`
    `9`

## Como iterar usando bucles en JavaScript

Los bucles **while** se ejecutan mientras que la condición dentro de los ( ) devuelve verdadero ( true ). Ejemplo:

`while(condicion){`
`codigo...`
`}`

**Pista 1:**

Usa una variable de iteración como la variable i en la condición de tu bucle.

`var i = 0;`
`while(i <= 4){`
`}`

**Solución:**


`var miArray = [];`

`var i = 0;`
`while (i <= 4){`
    `miArray.push(i);`
    `i++;`
`}`

### Do...while loop

El bucle  **do...while** está cercanamente relacionado al bucle **while** . En el bucle  **do...while** , la condición se evalúa al final.

**Sintaxis:**

` do {`

   `*Sentencias;*`

`} while (*condicion*);`

Sentencia(s): Una sentencia es ejecutada por lo menos una vez antes de que la condición o expresión booleana sea evaluada y es re-ejecutada cada vez que la condición devuelve true.

Condición: Aquí la condición es una expresión booleana. Si la expresión booleana evalúa a true, las sentencias son ejecutadas de nuevo. Cuando la expresión booleana devuelve false, el bucle finaliza.

_Ejemplo:_

`var i = 0;`
`do {`
  `i = i + 1;`
  `console.log(i);`
`} while (i < 5);`

`Resultado:`
`1`
`2`
`3`
`4`
`5`

Como iterar con bucles Do...While en Javascript.

Los bucles Do...While aseguran que el código se ejecute por lo menos una vez, y luego de esta primera ejecución, si la condición dentro del while() es true, continúa con el bucle, de otra forma, se detiene.
Solución:

var miArray = [];
var i = 10;

do {
  miArray.push(i);
  i++;
} while(i <= 10);
DEVCAM
Qué tipos de bucles hay en JavaScript?
Los bucles son un tipo de herramienta que nos permiten automatizar tareas que se van a repetir un número de veces -conocidas o no- dentro de una parte del programa.

 

Existen diferentes tipos de bucles, cada uno de ellos lo aplicaremos en el código según conozcamos el número de iteraciones a realizar, según la estructura de datos que estemos iterando (no será lo mismo un objeto con varios atributos que trabajar sobre un array), según el comportamiento deseado o incluso según las preferencias de legibilidad del código, entre otras.

A continuación se enumeran los diferentes tipos de bucles:

 

Bucle for: El bucle for se utiliza cuando conoces de antemano cuántas veces se va a ejecutar un bloque de código. Es útil para iterar sobre elementos en matrices, representar una serie conocida de número, y otros tipos de colecciones.

 

Estructura:

 

for (inicialización; condición; incremento) {

 // código a ejecutar

}

 

Ejemplo:

 

for (let i = 0; i < 10; i++) {

 console.log(i); // Imprime los números del 0 al 9

}

 

Bucle while: El bucle while repite un bloque de código mientras la condición especificada sea verdadera. La condición se evalúa antes de la ejecución de cada iteración. Se utiliza cuando la condición no depende de un número fijo de iteraciones, sino de una condición que puede cambiar durante la ejecución del bucle.

 

Estructura:

 

While (condición) {

 // código a ejecutar

}

          

Ejemplo:

 

let i = 0;

while (i < 5) {

 console.log(i);

 i++;

}

 

Bucle do…while: El bucle do...while es similar al anterior, pero la condición se evalúa 

después de que se ejecuta el bloque de código; la diferencia principal es que en este tipo de bucle, el bloque de código se ejecute al menos una vez..

 

Estructura:

 

do {

 // código a ejecutar

} while (condición);

 

Ejemplo:

 

let i = 0;

do {

 console.log(i);

 i++;

} while (i < 5);

 

Bucle for…in: El bucle for...in se utiliza para iterar sobre todas las propiedades enumerables de un objeto. Es útil para recorrer todas las propiedades de un objeto.

 

Estructura:

 

for (variable in objeto) {

 // código a ejecutar

}

 

Ejemplo:

 

const person = {firstName: "John", lastName: "Doe", age: 25};

for (let key in person) {

 console.log(key + ": " + person[key]);

}

// Imprime:

// firstName: John

// lastName: Doe

// age: 25

 

Bucle for...of: El bucle for...of se utiliza para iterar sobre valores de objetos iterables como arrays, strings, mapas, conjuntos y otros. A diferencia de for...in, que itera sobre las propiedades enumerables de un objeto, for...of itera sobre los valores directamente.

 

Estructura:

 

for (variable of iterable) {

 // código a ejecutar

}

 

Ejemplo:

 

const array = ['a', 'b', 'c'];

for (let value of array) {

 console.log(value);

}

// Imprime:

// a

// b

// c

 

Bucle forEach: El bucle forEach es específico de arrays y se utiliza para ejecutar una función proporcionada una vez por cada elemento del array.

 

Estructura:

 

array.forEach(function(element) {

 // código a ejecutar

});

 

Ejemplo:

 

const array = ['a', 'b', 'c'];

array.forEach(function(element) {

 console.log(element);

});

// Imprime:

// a

// b

// c

 

 

Consideraciones acerca de la legibilidad del código y de su mantenimiento. 

 

Como indicábamos al inicio, una de las razones por las cuales se elige entre los diferentes tipos de bucle, puede ser el hecho de que resulte más fácil de interpretar cuando se ha de modificar el código, ya sea para actualizarlo/mejorarlo, o bien cuando necesitan realizar labores rutinarias de mantenimiento.

 

A continuación se repasan ambas casuísticas acompañando sendos ejemplos al respecto:

Legibilidad del Código: A veces, la elección del bucle se basa en la legibilidad del código. Por ejemplo, for...of y forEach suelen ser más legibles y fáciles de interpretar un bucle for tradicional cuando se trabaja con matrices.

 

Mantenimiento del Código: Bucle como forEach y for...of tienden a ser más fáciles de mantener, ya que reducen la posibilidad de errores relacionados con el manejo de índices y la longitud de los arrays.

 

Uso de for con respecto a for Each:

 

// Usando for

 

for (let i = 0; i < array.length; i++) {

 console.log(array[i]);

}

 

// Usando forEach

 

array.forEach(element => {

 console.log(element);

});

 

Uso de for con respecto a for of:

 

const person = {firstName: "John", lastName: "Doe", age: 25};

 

// Usando for...in para iterar sobre propiedades del objeto

 

for (let key in person) {

 console.log(key + ": " + person[key]);

}

const array = ['a', 'b', 'c'];

 

// Usando for...of para iterar sobre valores del array

 

for (let value of array) {

 console.log(value);

}

 

En ambos ejemplos resulta más claro, eficiente, y menos susceptible a fallos el código que sea más simple en su redacción e interpretación, y mejor gestione el tipo de datos que se han de tratar en el código.

 

Resumen de Comportamientos Deseados para Cada Tipo de Bucle.

Una serie de ejemplos de cada bucle, desde la perspectiva de su comportamiento:

 

for: Iterar un número conocido de veces.

 

const array = [1, 2, 3];

for (let i = 0; i < array.length; i++) {

  console.log(array[i]); // Imprime 1, 2, 3

}

 

while: Repetir mientras una condición sea verdadera.

 

let count = 0;

while (count < 3) {

  console.log(count); // Imprime 0, 1, 2

  count++;

}

 

do...while: Ejecutar al menos una vez y luego repetir mientras una condición sea verdadera.

 

count = 0;

do {

  console.log(count); // Imprime 0, 1, 2

  count++;

} while (count < 3);

 

for...in: Iterar sobre las propiedades enumerables de un objeto.

 

const obj = {a: 1, b: 2, c: 3};

for (let key in obj) {

  console.log(`${key}: ${obj[key]}`); // Imprime "a: 1", "b: 2", "c: 3"

}

 

for...of: Iterar sobre los valores de un objeto iterable.

 

const array = [1, 2, 3];

for (let value of array) {

  console.log(value); // Imprime 1, 2, 3

 

forEach: Ejecutar una función para cada elemento de un array.

 

const array = [1, 2, 3];

array.forEach(value => {

  console.log(value); // Imprime 1, 2, 3

});

 





JavaScript Loops
Last Updated : 26 Dec, 2024
Loops in JavaScript are used to reduce repetitive tasks by repeatedly executing a block of code as long as a specified condition is true. This makes code more concise and efficient.

Suppose we want to print ‘Hello World’ five times. Instead of manually writing the print statement repeatedly, we can use a loop to automate the task and execute it based on the given condition.


for (let i = 0; i < 5; i++) {
    console.log("Hello World!");
}

Output
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Let’s now discuss the different types of loops available in JavaScript

1. JavaScript for Loop
The [for loop](https://www.geeksforgeeks.org/javascript-for-loop/) repeats a block of code a specific number of times. It contains initialization, condition, and increment/decrement in one line.

Syntax

for (initialization; condition; increment/decrement) {
    // Code to execute
}



for (let i = 1; i <= 3; i++) {
    console.log("Count:", i);
}

Output
Count: 1
Count: 2
Count: 3
In this example

Initializes the counter variable (let i = 1).
Tests the condition (i <= 3); runs while true.
Executes the loop body and increments the counter (i++).
2. JavaScript while Loop
The [while loop](https://www.geeksforgeeks.org/javascript-while-loop/) executes as long as the condition is true. It can be thought of as a repeating if statement. 

Syntax

while (condition) {
    // Code to execute
}
while loop


let i = 0;
while (i < 3) {
    console.log("Number:", i);
    i++;
}

Output
Number: 0
Number: 1
Number: 2
In this example

Initializes the variable (let i = 0).
Runs the loop body while the condition (i < 3) is true.
Increments the counter after each iteration (i++).
3. JavaScript do-while Loop
The [do-while loop](https://www.geeksforgeeks.org/javascript-do-while-loop/) is similar to while loop except it executes the code block at least once before checking the condition.

Syntax

do {
    // Code to execute
} while (condition);
do-while

let i = 0;
do {
    console.log("Iteration:", i);
    i++;
} while (i < 3);

Output
Iteration: 0
Iteration: 1
Iteration: 2
In this example:

Executes the code block first.
Checks the condition (i < 3) after each iteration.
4. JavaScript for-in Loop
The [for…in loop](https://www.geeksforgeeks.org/for-in-loop-in-javascript/) is used to iterate over the properties of an object. It only iterate over keys of an object which have their enumerable property set to “true”.

Syntax

for (let key in object) {
    // Code to execute
}

const obj = { name: "Ashish", age: 25 };
for (let key in obj) {
    console.log(key, ":", obj[key]);
}

Output
name : Ashish
age : 25
In this example:

Iterates over the keys of the person object.
Accesses both keys and values.
5. JavaScript for-of Loop
The [for…of loop](https://www.geeksforgeeks.org/javascript-for-of-loop/) is used to iterate over iterable objects like arrays, strings, or sets. It directly iterate the value and has more concise syntax than for loop.

Syntax

for (let value of iterable) {
    // Code to execute
}

let a = [1, 2, 3, 4, 5];
for (let val of a) {
    console.log(val);
}

Output
1
2
3
4
5
Choosing the Right Loop
Use for loop when the number of iterations is known.
Use while loop when the condition depends on dynamic factors.
Use do-while loop to ensure the block executes at least once.
Use for…in loop to iterate over object properties.
Use for…of loop for iterating through iterable objects.


JavaScript Loops

Comment

More info

[Advertise with us](https://www.geeksforgeeks.org/about/contact-us/?listicles)
[Next Article ](https://www.geeksforgeeks.org/javascript-for-loop/?ref=next_article)
[JavaScript For Loop](https://www.geeksforgeeks.org/javascript-for-loop/?ref=next_article)
Similar Reads
JavaScript Tutorial
JavaScript is a programming language used to create dynamic content for websites. It is a lightweight, cross-platform, and single-threaded programming language. JavaScript is an interpreted language that executes code line by line providing more flexibility. HTML adds Structure to a web page, CSS st
11 min read
JavaScript Basics
JS Variables & Datatypes
JS Operators
JS Statements
JS Loops
JavaScript Loops
Loops in JavaScript are used to reduce repetitive tasks by repeatedly executing a block of code as long as a specified condition is true. This makes code more concise and efficient. Suppose we want to print 'Hello World' five times. Instead of manually writing the print statement repeatedly, we can
3 min read
JavaScript For Loop
JavaScript for loop is a control flow statement that allows code to be executed repeatedly based on a condition. It consists of three parts: initialization, condition, and increment/decrement. [GFGTABS] javascript // for loop begins when x=2 // and runs till x <= 4 for (let x = 2; x <= 4; x++)
5 min read
JavaScript While Loop
The while loop executes a block of code as long as a specified condition is true. In JavaScript, this loop evaluates the condition before each iteration and continues running as long as the condition remains true Here's an example that prints from 1 to 5. [GFGTABS] JavaScript let count = 1; while (c
3 min read
JavaScript For In Loop
The JavaScript for...in loop iterates over the properties of an object. It allows you to access each key or property name of an object. [GFGTABS] JavaScript const car = { make: "Toyota", model: "Corolla", year: 2020 }; for (let key in car) { console.log(`${key}: ${car[key]}`); }
3 min read
JavaScript for...of Loop
The JavaScript for...of loop is a modern, iteration statement introduced in ECMAScript 2015 (ES6). Works for iterable objects such as arrays, strings, maps, sets, and more. It is better choice for traversing items of iterables compared to traditional for and for in loops, especially when we have bre
3 min read
JavaScript do...while Loop
A do...while loop in JavaScript is a control structure where the code executes repeatedly based on a given boolean condition. It's similar to a repeating if statement. One key difference is that a do...while loop guarantees that the code block will execute at least once, regardless of whether the co
4 min read
JS Perfomance & Debugging
JS Object
JS Function
JS Array