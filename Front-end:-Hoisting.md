Hoisting is gerelateerd met scope. Ook hoisting gaat over wanneer en hoe je variables kan bereiken in je code. Met name hoe JS omgaat met de variables (geschreven met het var keyword) die je aanmaakt binnen je code. Let en Const gaan anders om met hoisting. 

``` js
function issaFunc () {
  console.log('I'm a function');
}

issaFunc();
```

Dit voorbeeld werkt zoals we zouden verwachten; we hebben een function die we vervolgens aanroepen. Maar wanneer we de code omdraaien, zoals in het voorbeeld, werkt de code en krijgen we dus dezelfde output. Dit is hoisting.

``` js
issaFunc();

function issaFunc () {
  console.log('I'm a function');
}
```

In JS zijn variable en function declarations hoisted naar de top van hun scope. Daarom hebben we toegang tot issaFunc voordat het geschreven is in onze code.  
Hoisting betekend niet dat je variable en function declarations naar de bovenkant van de scope wordt getild. 

### Execution Context

Bij Scope hebben we geleerd dat functions nieuwe execution contexts creëert. Deze execution context kunnen we opsplitsen in twee fasen:
1. Compile phase
2. Execution phase

Om te begrijpen wat er gebeurt tijdens hoisting moeten we kijken naar de compile phase. Tijdens deze fase zal JS door je function lopen en al je variable en function declarations onthouden. Wanneer deze fase klaar is zal de execution phase beginnen, dit is waarom je toegang hebt tot je variable en function declarations wanneer je code wordt gerund. Zelfs wanneer je ze probeert te bereiken voordat je ze schrijft, zoals in het voorbeeld hierboven. 

_Let op!_ Alleen variable en function declarations worden gehoist. Opdrachten niet. 
`notHoisted = "I'm not hoisted";` 
Onderstaande code werkt dus niet.

``` js
var doesThisWork = function () {
   console.log("No, it's not hoisted");
}

var doesThisWork; // declaration
function = (); //initialization
```

### Let & Const

Hier wordt de `counter` declared met het `let` keyword. JS geeft vervolgens een foutmelding:

``` js
console.log(counter);
let counter = 1;

"ReferenceError: Cannot access 'counter' before initialization"
```

Achter de schermen tilt de JS de declarations van variabelen op die het let-keyword gebruiken. Het initialiseert deze variabelen echter niet. Als je een variabele opent die niet bestaat, geeft JS een andere foutmelding aan:

``` js
console.log(alien);
let counter = 1;

"ReferenceError: alien is not defined
```

Dus:
* Variabelen die met `var` worden gedeclareerd, zijn toegankelijk in de gehele scope (groter bereik). Je kunt ze openen voordat ze worden aangegeven. 
* `Let` gedraagt zich anders. Je hebt er pas toegang toe nadat het is gedeclareerd. Tot die tijd wordt aangenomen dat de variabele zich in de 'Temporal Dead Zone' bevindt. Hierboven bevindt de variabele zich een zone waarvan het openen resulteert in een referentiefout.
* Const gedraagt zich vergelijkbaar aan `let`; const kan niet worden gebruikt voordat het is declared. Het verschil is dat zodra een variabele, een waarde heeft gekregen, je deze niet opnieuw kan toewijzen.

``` js
var foo = 42;
console.log(window.foo) //42


let foo = 42;
console.log(window.foo) //undefined

const foo = 42;
console.log(window.foo) //undefined
```

### Best practices

Het is een goed idee om altijd eerst een declaration te schrijven voordat je een variabele of functie gebruikt. Zet deze vervolgens gezamenlijk boven de scope waarop ze van toepassing zijn. Het is veel makkelijker om te zien welke variabelen in een bepaald bereik worden gebruikt en gemakkelijker om een declaration te vinden wanneer je ernaar zoekt.

### Bronnen

Hoisting in JavaScript Explained in (About) 5 Minutes. (2018, January 29). [Video]. YouTube. https://www.youtube.com/watch?v=AplVrrwY1TI

Ruzicka, V. (2018, February 9). Javascript hoisting, var, let and const variables. Vojtech Ruzicka’s Programming Blog. https://www.vojtechruzicka.com/javascript-hoisting-var-let-const-variables/

JavaScript Hoisting Explained By Examples. (2020, April 30). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/