# Chunk 

Les chunks sur l'United frameworks permettent la gestion de chunk de variables. Ils vont permettrent une meilleure gestion des variables à travers vos jeux (en supprimant les variables qui se balade librement) et en vous offrant une vision un peu plus orienté objet.

## Exemples 

```javascript
var JeuInstance : United.Chunk = new United.Chunk();
JeuInstance.declare('myVar',5);
JeuInstance.declare('level',0);

Sup.log(JeuInstance.$.level); // 0

JeuInstance.$.level++; 
Sup.log(JeuInstance.$.level); // 1

JeuInstance.resetVar('level');
Sup.log(JeuInstance.$.level); // 0
```

Vos variables seront toujours accessible de partout si votre Chunk est en global.

## Existence uniquement à travers une instance de jeu 

L'united framework vous permet aussi de restreindre l'existence du chunk à une instance de Jeu. Votre chunk prend la forme d'une interface qui n'existera qu'en présence des instances de jeu auquel il est relié.

```javascript
const PlayerChunk : United.Chunk = new United.Chunk(); 
PlayerChunk.declare('level',0); 
PlayerChunk.declare('defaultPosition',new Sup.Math.Vector(10,15,0));
PlayerChunk.loadObjects({
    "name" : "fraxken",
    "magicPower" : 85,
    "clan" : "Antarka"
});

const InGame : United.Game = new United.Game();
const HorsGame : United.Game = new United.Game();
InGame.linkChunk(PlayerChunk); 
```
> Attention ne possède aucune gestion de doublon. Il écrase les variables de même nom.

## Méthodes 

Permet de créer un nouveau chunk.

```javascript
constructor(defaultVars? : { [key:string] : any })
```
___

Permet de charger une liste de variables à partir d'un objet.

```javascript
loadObject(o: { [key:string] : any })
```
___

Permet de déclarer une nouvelle variable.

```javascript
declare(name: string,variable) : void
```
___

Permet de remove une variable du chunk. Renvoie false si la variable n'existe pas dans le chunk.

```javascript
remove(name: string) : boolean
```
___

Permet de renomner une variable du chunk. Renvoie false si la variable n'existe pas.

```javascript
rename(name: string,newName: string) : boolean
```

> La méthode renvoie aussi false si name et newName sont de même valeur.
___

Permet de reset tout les variables du chunk à leur valeurs de base.

```javascript
resetAll() : void
```
___

Permet de reset une variable seulement.

```javascript
resetVar(name: string) : boolean
```
___

Permet de clear le chunk.

```javascript
clear() : void
```
___