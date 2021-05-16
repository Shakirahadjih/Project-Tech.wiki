Context is de waarde van het `this` keyword. Dit woord verwijst naar de code waar het op dat moment naar verwijst. 

> De waarde van `this` ligt aan het object waar de function runt. Daarom heeft het woord verschillende waardes afhankelijk waar het woord in gebruik is.

### Wat is het verschil tussen Scope en Context?

"The answer is short and simple: Scope pertains to the visibility of variables, and context refers to the object to which a function belongs."

Scope gaat om de var en functions. Dit kan binnen een function zijn, of er buiten. Hierdoor wordt de toegankelijkheid van een variabele bepaalt. De context binnen js gaat over objects. Het refereert naar het object waar de functie bij hoort. 

Wanneer je binnen een function `this.pizzaTijd` schrijft, verwijs je naar de “pizzaTijd”, die bij een object van de function hoort. 

### Execution context

Execution context is de omgeving waarin je code uitgevoerd wordt. De omgeving kan de waarde van een variabele, een object, een functie en de waarde van het `this` object.

## Bronnen

What is the difference between scope and context in JavaScript. (2021, February 10). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

Gupta, D. (2019, December 26). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Medium. https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786

What is the “Execution Context” in JavaScript exactly? (2012, February 21). Stack Overflow. https://stackoverflow.com/questions/9384758/what-is-the-execution-context-in-javascript-exactly

this - JavaScript | MDN. (2021, May 5). This. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this

Understand the context in javascript. (2020, July 23). [Video]. YouTube. https://www.youtube.com/watch?v=_JMXlGt3OSo