# Triggers API

Les triggers sont comme des functions "global" avec une gestion un peu plus précise (notamment avec la possibilité de préciser le nombre d'exécution maximum d'un trigger).

```typescript
awake() {
    new United.triggers({
        name : "test",
        game : United.Game.name,
        action : () => {
            Sup.log("Hello world!");
        }
    });
}
```


> Prototype peu stable

## Interface constructor 

```typescript
export interface trigger_constructor {
    name : string
    game? : string
    action : United.callback<any> 
    exec? : number
    dt? : number
}
```

## Méthodes 

```typescript
static add(gameName : string) : void 
```

> Ajoute une exception pour une class game. (Le framework gère tout seul)

```typescript
constructor(conf : trigger_constructor)
```

> Permet de construire un trigger

```typescript
execute() : void 
```

> Permet d'exécuter manuellement un trigger.

```typescript
static call(name: string) : boolean
```

> Permet d'appeler un trigger.

## United.Behavior

Le behavior du framework vous permet d'appeler un trigger de n'importe ou grâce à la méthode `call`

```typescript
update() {
    if(Sup.Input.wasKeyJustReleased("A")) {
        this.call("triggerName");
    }
}
```