# Chunk 

Chunks are used to manage global variables and reseatable variables. The chunks offer object-oriented vision, an automatic & intelligent implementation with the other components of the framework.

> Warning : Do not use Chunk to replace behavior properties (this is a wrong and a bad solution). 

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
Player.reset(); // Reset all variables of player chunk.
```

## Class methodes