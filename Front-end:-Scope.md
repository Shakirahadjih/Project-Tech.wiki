Met Scope heb je het over variabelen en hoe je die kan bereiken binnen je code. Afhankelijk waar jij bepaalde variabelen schrijft binnen je code wordt bepaalt of deze toegankelijk zijn voor de JS-engine. 

Binnen scopes heb je twee soorten variabelen:

* _Global variables_ waarvan de waarde buiten een blok is aangegeven. Dit betekent dus dat je deze variable kunt gebruiken vanuit elke scope.
* _Local variables_ waarvan de waarde binnen een blok is aangegeven. Dit is dus een variable binnen de scope.

## Verschillende types scope

Er zijn meerdere soorten scopes:

* Global scope
* Local/ Function scope
* Module scope
* Block scope
* Nested scope
* Lexical scope

### Global 

Je begint met het creëren van een globale variabel. Dit is dus een variabele buiten een function. Deze globale scope is te bereiken voor alle scripts en functions. 

```js
var carName = "Volvo";
function myFunction() {

// code here can also use carName 

}
```

### Local 

Variables declared within a JavaScript function, become LOCAL to the function. Variabels die je binnen een function declared, zijn local scopes. Dit betekent ook dat de variabelen alleen maar vanuit de function bereikbaar zijn.

```js
function myFunction() {
  var carName = "Volvo";
```

> Global scope leeft zolang je code leeft. Local Scope leeft todat je functions uitgevoerd worden.

### Module scope

Vóór modules was een variabele die buiten een functie werd gedeclareerd, een globale variabele. In modules is een variabele die buiten een functie is gedeclareerd niet beschikbaar voor andere modules, tenzij deze expliciet wordt geëxporteerd.

Door `export` en `import` te gebruiken wordt een functie of object uit andere modules beschikbaar voor de huidige module.

### Block

Block statements zoals `if` creëren geen nieuwe scope. 

```js
if (true) {
    // this 'if' conditional block doesn't create a new scope
    var name = 'Shakira'; // name is still in the global scope
}

console.log(name); // logs 'Shakira'
```

`let` en `const` zijn block scoped en kunnen worden gebruikt ipv `var`. In tegenstelling tot `var`, kun je met `let` en `const` declareren in een local scope in block statements. `var` kan je dus binnen block scopes declaren en buiten de scope gebruiken, `let` en `const` niet.
Het `if` block is dus de scope.

```js
if (true) {
    // this 'if' conditional block doesn't create a scope

    // name is in the global scope because of the 'var' keyword
    var name = 'Shakira';
    // likes is in the local scope because of the 'let' keyword
    let likes = 'Coding';
    console.log(likes); // wanneer je binnen het statement de message logt, dus binnen de scope, werkt het wel.
    // skills is in the local scope because of the 'const' keyword
    const skills = 'JavaScript and PHP';
}

console.log(name); // logs 'Shakira'
console.log(likes); // Uncaught ReferenceError: likes is not defined
console.log(skills); // Uncaught ReferenceError: skills is not defined
```
### Scopes can be nested
### Lexical scope

## Bronnen

Ahmed, H. (2019, July 8). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript#toc-block-statements

Rascia, T. (2018, February 20). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript

JavaScript Scope. (n.d.). W3schools. Retrieved May 11, 2021, from https://www.w3schools.com/js/js_scope.asp

Pavlutin, D. (2020, April 24). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/#7-lexical-scope

Scope in JavaScript Explained in 5 Minutes. (2018, January 15). [Video]. YouTube. https://www.youtube.com/watch?v=gNhdufVqXeE