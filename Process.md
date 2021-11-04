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

## Week 2

### Maandag

Vorige week heb ik de `keys` hernoemd en vervolgens de `properties` gefilterd die ik wil gebruiken. De property values bevatten echter nog `-` characters, `undefined` values, `whitespace`, zijn niet `lowercased` en kunnen sommige values beter in een `array` geplaatst worden. Om de property values op te schonen heb ik de volgende functions geschreven:

```js
function removeUndefined(obj) {
    const notAnswered = Object.entries(obj).map(([key, val]) => [
        key,
        val === '' ? 'Geen antwoord' : val,
    ]);

    return Object.fromEntries(notAnswered);
}

function toLowerCase(obj) {
    const upperCase = Object.entries(obj).map(([key, val]) => [
        key,
        typeof val === 'string' ? val.toLowerCase() : val,
    ]);

    return Object.fromEntries(upperCase);
}

function trimWhiteSpace(key) {
    return function newObj(obj) {
        const trimmed = obj[key].replace(/\s+/g, '');
        return { ...obj, [key]: trimmed };
    };
}

function removeDashCharacter(key) {
    return function newObj(obj) {
        const dashRemoved =
            obj[key].indexOf('-') > -1 ? obj[key].replace('-', '') : obj[key];
        return { ...obj, [key]: dashRemoved };
    };
}

function stringToArray(reference) {
    return function newObj(obj) {
        const toArray = Object.entries(obj).map(([key, val]) => [
            key,
            obj[reference] === obj[key]
                ? obj[key].toLowerCase().split(' ')
                : val,
        ]);

        return Object.fromEntries(toArray);
    };
}
```

Nu bevatten de antwoorden geen '-' characters, white space, undefined values en zijn de antwoorden die beter in een list geplaatst kunnen worden in een array geplaatst.

De data is dan als volgende opgeschoond:

```js
// Van:
{
 eyeColor: 'groen - grijs',
 clothesWearingToday: 'zwart, blauw, grijs',
}

// Naar:
{
 eyeColor: 'groengrijs',
 clothesWearingToday: ['zwart', 'blauw', 'grijs'],
}
```

## Dinsdag

De values voor de property eyeColor wou ik vandaag graag converten naar een HEX Color. Dit heb ik gedaan door een function te schrijven die een string value naar een HEX value convert op basis van een referentie tabel. De function ziet er als volgt uit:

```js
const referenceTable = {
    blauw: '#0000FF',
    groen: '#00b300',
    bruin: '#a52a2a',
    grijs: '#808080',
    groengrijs: '#0d98ba',
    groenblauw: '#1f3438',
}

function stringToHex(reference) {
    return function keyName(key) {
        return function newObj(obj) {
            const matched = Object.keys(reference).find(
                (element) => element === obj[key]
            );
            return { ...obj, [key]: reference[matched] };
        };
    };
}
```

Ik heb dit ook meteen geprobeerd op de `clothesWearingToday` property, maar hier liep ik echter op vast.

## Woensdag

Tijdens het bestuderen van Functional Programming stuitte ik ook nog het principe `composition`. Dit houdt dat je meer complexe functions kunt creëeren door kleinere functions te composen. Deze functions worden bij wijze van in een soort pijplijn gegooid waarin het resultaat van elke function wordt doorgegeven naar de volgende function in de pijplijn tot dat je het gewenste resultaat krijgt.

Van een internet artikel heb ik de `pipe()` function gebruikt om een function chain te creëren. Door partial application toe te passen op een aantal functions kan ik een function chain schrijven die een aantal specifieke properties opschoont. Dit ziet er als volgende uit:

```js
// Partially apply curried functions
const trimStr = trimWhiteSpace('eyeColor');
const removeDashStr = removeDashCharacter('eyeColor');
const strToHex = stringToHex(colorsMap)('eyeColor');
const renameKeys = renameKeyTo(keysMap);
const newObj = filterInProps(propsMap);
const clothesToArray = stringToArray('clothesWearingToday');

// Function chains
function cleanProps(x) {
    return pipe(
        renameKeys,
        newObj,
        toLowerCase,
        removeUndefined,
        clothesToArray
    )(x);
}

function cleanEyeColor(x) {
    return pipe(trimStr, removeDashStr, strToHex)(x);
}
```

Hiervoor heb ik de volgende bronnen gebruikt:

- [Compose and Pipe in JavaScript](https://betterprogramming.pub/compose-and-pipe-in-javascript-medium-d1e1b2b21f83#:~:text=In%20algebra%2C%20function%20composition%20allows,the%20function%20f%20to%20x%20.)
- [Mostly Adequate Guide To Functional Programming - chapter 5](https://mostly-adequate.gitbook.io/mostly-adequate-guide/ch05)

## Wat heb ik geleerd?

Tijdens dit vak heb ik veel geleerd over Functional Programming patterns. Dit vak had ik ook vorig jaar gevolgd, maar toen begreep ik er nog niet veel van omdat mijn JS skills nog op beginner level waren. Dit jaar had ik het anders aangepakt door in mijn vrije tijd veel over Functional Programming te lezen en de principes vervolgen toe te passen op de dataset. Het project zelf heb ik express klein gehouden, omdat mijn prioriteit lag op het leren van de principes van Functional Programming en hoe ik deze in de praktijk toepas. 

Het muntje viel voor mij echt toen ik begreep hoe je `Currying` en `Partial Application` toe kan passen. Doormiddel van Currying en Partial Application kan ik van bestaande curried functions, nieuwe functions maken door Partial Application toe te passen. Deze partially applied functions kan ik vervolgens composen om complexe functions te schrijven die in een grotere specifieke taak vervullen.

Daarnaast heb ik tijdens dit vak ook veel geleerd over `array.prototype.reduce`. Hiervoor begreep ik nog niet zo goed in welke situatie een reduce van pas komt en hoe de method uberhaupt in elkaar zit. Omdat de data objects bevat, was een `map` of een `filter` meestal niet de meest voor de hand liggende oplossing. Hier kwam reduce te pas en heb ik veel geleerd over hoe deze method nou precies werkt.

Methods en syntax zoals `... (spread syntax)`, `Object.prototype.keys`, `Object.prototype.entries`, `Object.prototype.fromEntries` had ik ook nooit eerder gebruikt en kwamen erg van pas in het creëren van nieuwe objects. De bovengenoemde methods en spread syntax zie je ook vaak terug komen in de geschreven functions.

Samengevat heb ik de volgende dingen geleerd:

- Hoe Functional Programming patterns en principes toe te passen om data op te schonen
- Currying
- Partial Application
- Function composition
- Object.prototype.keys
- Object.prototype.entries
- Object.prototype.fromEntries
- Array.prototype.reduce
- Spread syntax
- Bracket notation

