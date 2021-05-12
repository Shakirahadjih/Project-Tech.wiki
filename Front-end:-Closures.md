Een closure is een function + de omgeving (lexical environment) waarin die function is gecreëerd.

Bij Scope hadden we geconstateerd dat variabels bij een lokale of globale scope kunnen passen. 
Globale variabelen kunnen lokaal worden gemaakt met closures. 

We zien hieronder een globale variabel, die beschikbaar is vanuit de function. 

```js   
const myName = 'Shakira'

function printName() {
console.log(myName)
}

printName()
 ```

 ```
Output: Shakira
 ```

Elke scope heeft toegang tot alles buiten zijn scope. De function printName heeft dus toegang tot alles binnen de file. 

```js   
let myName = 'Shakira'

function printName() {
console.log(myName)
}

myName = 'Joey'

printName()
 ```

 ```
Output: Joey
 ```

Wanneer we het bestand veranderen in het volgende zal de naam veranderen in Joey. De meest recente waarde van de variabel wordt dus gelezen. 

### Het gebruik van closures

Closures worden dus gecreëerd wanneer er een function wordt gecreëerd. 
It is unwise to unnecessarily create functions within other functions if closures are not needed for a particular task, as it will negatively affect script performance both in terms of processing speed and memory consumption.

For instance, when creating a new object/class, methods should normally be associated to the object's prototype rather than defined into the object constructor. The reason is that whenever the constructor is called, the methods would get reassigned (that is, for every object creation).

It is unwise to unnecessarily create functions within other functions if closures are not needed for a particular task, as it will negatively affect script performance both in terms of processing speed and memory consumption.

For instance, when creating a new object/class, methods should normally be associated to the object's prototype rather than defined into the object constructor. The reason is that whenever the constructor is called, the methods would get reassigned (that is, for every object creation).

In functional programming, closures are frequently used for partial application & currying. This requires some definitions:
Application: The process of applying a function to its arguments in order to produce a return value.
Partial Application: The process of applying a function to some of its arguments. The partially applied function gets returned for later use. Partial application fixes (partially applies the function to) one or more arguments inside the returned function, and the returned function takes the remaining parameters as arguments in order to complete the function application.
Partial application takes advantage of closure scope in order to fix parameters. You can write a generic function that will partially apply arguments to the target function. It will have the following signature:


### Inner functions

```js   
function outerFunction(outerVariable) {
  return function innerFunction(innerVariable) {
    console.log('Outer Variable: ' + outerVariable)
    console.log('Inner Variable: ' + innerVariable)
  }
}

const newFunction = outerFunction('outside')
newFunction('inside')
 ```

### Outer functions 

## Bronnen

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures