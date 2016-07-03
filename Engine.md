# Engine

> Page under development

Engine is the hearth of the United framework. 

## Define your main scenes 

Make a "global" script on your superpowers project (put it under the framework). And now register your main scenes to the engine :

```ts
United.Engine.addScene("menu","Projets/Scenes/menu");
United.Engine.addScene("game","Projets/Scenes/Jeu");
United.Engine.activeScene = "menu";
```

## Changing scene 

Do not use the Superpowers "loadScene" but use the `United.Engine.loadScene("menu")` . The Engine have to make a bulk of modification into the core for switching correctly between scenes (Like chunk & addons clearing). 

## Class methods

Return the global Chunk.
```ts
static get $() : United.Collections.Chunk<any>
```

Register a new addon into the current active Scene or into a specific sub scene.
```ts
registerAddon<T extends United.Addons>(addon: T,scene?: string) : boolean
```

Add a new main scene to the engine!
```ts
static addScene(name: string,assetPath: string) : boolean
```

Load a new main scene.
```ts
static loadScene(name: string) : boolean
```

Break the entiere game.
```ts
static break(sleepTime?:number) : void
```

Dont use it (the main while already use it by default). 
```ts
static update() : void
```
