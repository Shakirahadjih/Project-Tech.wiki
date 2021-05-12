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

Elke scope heeft toegang tot alles buiten zijn scope. De function printName heeft dus toegang tot alles binnen de file. 
Wanneer we het bestand veranderen in het volgende:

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

### Het gebruik van closures

### Inner functions

### Outer functions 

## Bronnen

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures