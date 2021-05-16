Met Scope heb je het over variabelen en hoe je die kan bereiken binnen je code. Afhankelijk waar jij bepaalde variabelen schrijft binnen je code wordt bepaalt of deze toegankelijk zijn voor de JS-engine. 

Binnen scopes heb je twee soorten variabelen:

* _Global variables_ waarvan de waarde buiten een blok is aangegeven. Dit betekent dus dat je deze variable kunt gebruiken vanuit elke scope.
* _Local variables_ waarvan de waarde binnen een blok is aangegeven. Dit is dus een variable binnen de scope.

### Global 

Je begint met het creëren van een globale variabel. Dit is dus een variabele buiten een function. Deze globale scope is te bereiken voor alle scripts en functions. 

    var carName = "Volvo";
    function myFunction() {

      // code here can also use carName 

    }

### Local 

Variables declared within a JavaScript function, become LOCAL to the function. Variabels die je binnen een function declared, zijn local scopes. Dit betekent ook dat de variabelen alleen maar vanuit de function bereikbaar zijn.

    function myFunction() {
      var carName = "Volvo";

## Verschillende types scope

Er zijn meerdere soorten scopes:

* Global scope
* Function scope)
* Module scope
* Block scope
* Module scope
* Nested scope
* Lexical scope

### Block



### Function scope

 dit is de meest voorkomende variabel

### Module scope




### Scopes can be nested




### Global scope




### Lexical scope






## Bronnen

Rascia, T. (2018, February 20). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript

Scope in JavaScript Explained in 5 Minutes. (2018, January 15). [Video]. YouTube. https://www.youtube.com/watch?v=gNhdufVqXeE

JavaScript Scope. (n.d.). W3schools. Retrieved May 11, 2021, from https://www.w3schools.com/js/js_scope.asp

Pavlutin, D. (2020, April 24). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/#7-lexical-scope