# Triggers API 2.0

Les triggers sont comme des functions "global" avec une gestion un peu plus précise (notamment avec la possibilité de préciser le nombre d'exécution maximum d'un trigger).

```typescript
awake() {
    const myTrigger : United.triggers = new United.triggers({
        name : "test",
        exec : 2,
        action : () => {
            Sup.log("Hello world!");
        }
    });
    myTrigger.execute();
}
```


> Prototype peu stable

## Interface constructor 

```typescript
export interface trigger_constructor {
    name : string // Nom du déclencheur
    action : United.callback<any> // Callback
    exec? : number // Nombre maximum d'exécution
}
```

## Méthodes 

```typescript
constructor(conf : trigger_constructor)
```

> Permet de construire un trigger

```typescript
execute() : boolean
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