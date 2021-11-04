# Process

## Week 1

### Maandag

In de avond ben ik aan de slag gegaan met de dataset. Ik heb de dataset eerst bestudeerd en gekeken welke relevante data de dataset bevat en op welke manier de data schoongemaakt kan worden. Hieruit zijn de volgende zaken mij opgevallen:

- De dataset bevat vragen die niet van toegevoegde waarde zijn
- Property key names zijn te lang
- Vragen zijn niet ingevuld

Vervolgens heb ik onderzoek gedaan naar Functional Programming patterns, met name:

- Pure and impure functions
- High-order functions
- First class functions
- Currying
- Partial application
- Function composition

Hiervoor heb ik de volgende bron gebruikt:

- [mostly-adequate-guide-to-functional-programming](https://mostly-adequate.gitbook.io/mostly-adequate-guide/)

Morgen wil ik graag beginnen met het veranderen van de property key names naar meer herbruikbare namen.

### Dinsdag

De eerste todo die op mijn lijstje stond, was het veranderen van de property key names naar key names die korter en concreter zijn. De property keys moeten als volgt veranderd worden.

`'Wat is je oogkleur?' => eyeColor`

In de eerste instantie heb ik functie als volgt geschreven om de property key names te hernoemen.

```js
function renameKeyTo(data) {
 return data.map(obj => ({
  eyeColor: obj['Wat is je oogkleur?'],
  favoritePet: obj['Wat is je favoriete soort huisdier?']
 }))
}
```

Deze oplossing is naar mijn mening nogal hard coded en de functionaliteit valt niet te herbruiken voor andere use cases. Het zou me makkelijker lijken om in de arguments aan te geven welke property key ik wil veranderen en naar welke value deze veranderd moet worden.

### Woensdag

Het is me vandaag gelukt om de `renameKeyTo` function te refactoren naar een function die meer declarative is geschreven. Tijdens dit process heb ik onderzoek gedaan naar de volgende methods:

- [Array.prototype.reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)
- [Object.prototype.entries](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries?retiredLocale=nl)
- [Object.prototype.keys](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/keys)

De refactored function ziet er als volgt uit:

```js
function renameKeyTo(keysMap, obj) {
         return Object.keys(obj).reduce(
            (acc, key) => ({
                ...acc,
                ...{ [keysMap[key] || key]: obj[key] },
            }),
            {}
        );
}
```

De keys worden hernoemd door een referenceMap te gebruiken. Hierin geef ik aan welke specifieke key ik graag wil hernoemen en naar welke value ik deze wil hernoemen. Doormiddel van de reduce method creeër ik een nieuw object met de hernoemde keys en de oude keys.

### Donderdag

Vandaag ben ik aan de slag gegaan met het filteren van properties die ik wil gebruiken voor de nieuwe dataset. Hiervoor heb ik de volgende function geschreven:

```js
export function filterKey(obj, arr) {
    return arr.reduce((acc, curr) => {
        obj[curr] ? acc[curr] = obj[curr] : ''
        return acc
    }, {})
}
```

Doormiddel van de reduce method wordt er een nieuwe object gecreëerd met alleen de properties die in de arguments zijn doorgegeven. De logica in de callback function vond ik nogal moeilijk te lezen, dus ik hebt het gerefactored naar het volgende:

```js
function filterInProps(props) {
    return function newObj(obj) {
        return props.reduce((acc, curr) => {
            acc[curr] = obj[curr];
            return acc;
        }, {});
    };
}
```

### Vrijdag

Gedurende deze week had ik in de avond ook veel gelezen over Functional Programming van de volgende bronnen:

- [mostly-adequate-guide-to-functional-programming](https://mostly-adequate.gitbook.io/mostly-adequate-guide/)
- [Functional-Light Javascript](https://github.com/getify/Functional-Light-JS)

In beide bronnen probeerde ik de concepten currying en partial application beter te begrijpen. Ik begrijp nog niet echt goed voor welke use cases deze patterns handig zijn, maar als eerste stap heb ik mijn functions gecurried. Dit ziet er als volgt uit.

```js
function filterInProps(props) {
    return function newObj(obj) {
        return props.reduce((acc, curr) => {
            acc[curr] = obj[curr];
            return acc;
        }, {});
    };
}
```
Bovenstaande is de function filterInProps die als argument `props` heeft. Hierin wordt gespecificeerd welke properties ik graag wil filteren. Vervolgens wordt de function `newObj` gereturned die als argument 'obj' heeft. Dit is het object die dient getransformeerd te worden. In de eerste instantie begreep ik de gedachte achter deze principe niet, maar op een gegeven moment viel het muntje.

Wanneer een curried function minder arguments ontvangt dan het verwacht wordt er een function gereturned. In het geval van de function filterInProps, als ik alleen de props argument doorgeef wordt de function newObj gereturned die nog een argument verwacht. Dit maakt het mogelijk om partial application toe te passen op de function. Dit gebeurt als volgt:

```js
const filterEyeColor = filterInProps(['eyeColor'])

function filterInProps(props) {
    return function newObj(obj) {
        return props.reduce((acc, curr) => {
            acc[curr] = obj[curr];
            return acc;
        }, {});
    };
}

module.exports = { filterEyeColor }
```

Nu is de function `newObj` aan filterEyeColor toegewezen. Deze function kan ik later gebruiken als ik de data wil ophalen. Doormiddel van `closure` kunnen de `props` die eerder zijn meegegeven gebruikt worden als de function `newObj` uiteindelijk wordt gecalled. 

