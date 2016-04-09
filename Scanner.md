# Scanner

Le scanner permet de récupérer et stocker dans un objet un ensemble d'acteurs avec le même préfix. 

## Exemple

```javascript
let Scanner = new United.Scanner(this.actor,["UI_","TD_"]);
Scanner.forEach("UI_",(actor: Sup.Actor) => {
    Sup.log(actor.getName());
});
```

## Méthodes 

> Permet de scanner un nouveau container tout en ajoutant/créant des préfixs.
```javascript
scan(container: Sup.Actor, prefix: string[]): void
```

> Retourne un objet d'acteurs en passant le prefix du groupe en argument.
```javascript
get(group: string): { [key: string]: Sup.Actor } | boolean
```

> On récupère tout les acteurs d'un groupe dans une boucle avec un callback.
```javascript
forEach(group: string, callback: (actor: Sup.Actor) => void): boolean
```

> Mettre à jour les groupes de préfix. (Obsolète)
```javascript
update(group: string[]): void
```
