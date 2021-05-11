# JS concept of Scope

Met Scope heb je het over variabelen en hoe je die kan bereiken binnen je programma. Afhankelijk waar jij bepaalde variabelen schrijft binnen je code bepaalt of deze toegankelijk zijn voor javascript. Dat is positief, anders zou onze code vervuilt worden met variabelen.

De twee soorten scope zijn:

* _Global variables_ waarvan de waarde buiten een blok is aangegeven
* _Local variables_ waarvan de waarde binnen een blok is aangegeven

### Global 

Je begint met het creëren van een globale variabel.

    // Initialize a global variable
    var creature = "wolf";

Deze kan je vervolgens makkelijk loggen nadat je hem hebt gedeclareerd.  

    // Initialize a global variable
    var species = "human";
    function transform() {

    // Initialize a local, function-scoped variable
    var species = "werewolf";
    console.log(species);
    }

    // Log the global and local variable
    console.log(species);
    transform();
    console.log(species);


Het voorbeeld hierboven is _function-scoped_, dit is de meest voorkomende variabel

## Local

### Bronnen

Rascia, T. (2018, February 20). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript

Scope in JavaScript Explained in 5 Minutes. (2018, January 15). [Video]. YouTube. https://www.youtube.com/watch?v=gNhdufVqXeE
