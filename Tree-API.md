# Tree API

This module allow a set of verification and interaction with the superpowers tree assets.

## Examples 

```ts
const sceneName : string = "Assets/Scenes/Game";
if(United.tree.exist(sceneName)) {
    Sup.loadScene(sceneName);
}
else {
    Sup.log(`${sceneName} was not found in the superpowers tree.`);
}
```

## Functions 

> Test if the asset name exist or not !

```ts
exist(path: string) : Sup.Asset
```

> Test the type of asset (Sprite ? Models ?).. 

```ts
is(path: string,type: string) : boolean
```