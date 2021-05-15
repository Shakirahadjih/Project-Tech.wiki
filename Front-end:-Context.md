Context is de waarde van het `this` keyword. Dit woord verwijst naar de code waar het op dat moment naar verwijst. 

> De waarde van `this` ligt aan het object waar de function runt. Daarom heeft het woord verschillende waardes afhankelijk waar het woord in gebruik is.

objecten/wis
closures> inner en outer functions

### Wat is het verschil tussen Scope en Context?

"The answer is short and simple: Scope pertains to the visibility of variables, and context refers to the object to which a function belongs."

Scope gaat om de var en functions. Dit kan binnen een function zijn, of er buiten. Hierdoor wordt de toegankelijkheid van een variabele bepaalt. De context binnen js gaat over objects. Het refereert naar het object waar de functie bij hoort. 

Wanneer je binnen een function `this.accountNumber` schrijft, verwijs je naar de “accountNumber”, deze behoort tot het object van de function. 

## Bronnen

What is the difference between scope and context in JavaScript. (2021, February 10). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

Gupta, D. (2019, December 26). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Medium. https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this

Understand the context in javascript. (2020, July 23). [Video]. YouTube. https://www.youtube.com/watch?v=_JMXlGt3OSo