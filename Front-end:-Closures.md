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

### Inner & Outer functions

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

De reden dat we binnen deze function tot outerVariable kunnen komen is te danken aan closures. De innerFunction onthoud de outerVariable. Daarom krijg je met onderstaande code de output die je zou verwachten. 

```js
const newFunction = outerFunction('outside')
newFunction('inner')
 ```

Alles binnen een scope heeft dus toegang tot alles buiten een scope. Wanneer je een function binnen een andere function hebt gedefinieerd, heeft de inner funtion toegang tot de variables en scope van de outer function. Ook wanneer deze outer function klaar is met uitvoeren en niet langer meer beschikbaar is buiten die function.

## Bronnen

Elliott, E. (2020, August 26). Master the JavaScript Interview: What is a Closure? Medium. https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-closure-b2f0d2152b36

Pavlutin, D. (2021, March 25). A Simple Explanation of JavaScript Closures. Dmitri Pavlutin Blog. https://dmitripavlutin.com/simple-explanation-of-javascript-closures/

Web Dev Simplified. (2019, December 3). Learn Closures In 7 Minutes [Video]. YouTube. https://www.youtube.com/watch?v=3a0I8ICR1Vg

Closures - JavaScript | MDN. (2021, April 27). Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
