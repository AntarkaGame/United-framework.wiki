# Chunk 

Chunks are used to manage global variables and reseatable variables in the most case. Chunks also offer object-oriented automatic & intelligent implementation with others components.

> Warning : Do not use Chunk to replace behavior properties (this is a wrong solution). 

# Example

```ts
interface IPlayer {
    name: string;
    exp: number;
    level: number;
}
const Player : United.Collections.Chunk<IPlayer> = new United.Collections.Chunk<IPlayer>({
    name: "fraxken",
    exp: 0,
    level: 0
});
Sup.log(Player.$.name); // log fraxken
Player.$.level = 10; // Set level to 10
Player.resetVar("level"); // Reset level to the original value : 0
Player.resetAll(); // Reset all variables of player chunk.
```

## Class methodes

Constructor with no argument.
```ts
constructor()
```

Unstable method. Do not use ! 
```ts
public set authentification(value: boolean)
```

Clear the entiere chunk.
```ts
clear() : boolean
```

Clone the chunk.
```ts
clone() : United.Collections.Chunk<T>
```

declare new variables (any or linked to the interface).
```ts
declare(Object: I) : boolean
```

remove one or multiple variables from the chunk.
```ts
remove(varName: string | string[])
```

know if the chunk have a variable
```ts
has(varName: string) : boolean
```

Reset specific variable.
```ts
resetVar(varName: string) : boolean
```

Reset all variables
```ts
resetAll() : void
```

Rename a variable !
```ts
rename(varName: string,newName: string) : boolean
```

## Roadmap 

- Observable & intelligent mapping functions integration.