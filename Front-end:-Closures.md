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
Met closures kunnen event handlers en callbacks variabelen vast leggen. Ze worden gebruikt bij functional programming.

### Inner functions

De reden dat we binnen deze function tot outerVariable kunnen komen is te danken aan closures.

```js   
function outerFunction(outerVariable) {
  return function innerFunction(innerVariable) {
    console.log('Outer Variable: ' + outerVariable)
    console.log('Inner Variable: ' + innerVariable)
  }
}
 ```

Wanneer je vervolgens onderstaande code runt, zal je een error krijgen. outerVariable is alleen maar beschikbaar in de function outerFunction. Wanneer de code klaar is met uitvoeren, is de outerVariable niet langer meer bereikbaar.

```js
const newFunction = outerFunction('outside')
console.log('outer.Variable')
 ```

```js
const newFunction = outerFunction('outside')
newFunction('inside')
 ```

### Outer functions 

## Bronnen

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures