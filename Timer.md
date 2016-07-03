# Timer

Timers are simple clock that increments by 1 each frame. They help you to execute triggers at specific time or creating ... clock ^^.

# Example in a Superpowers behavior 

```ts
class gameBehavior extends Sup.Behavior {
    private timer : United.Timer;

    awake() {
        this.timer = new United.Timer();
    }

    update() {
        if(this.timer.walk(U.FPS * 2)) { // FPS * 2 equal 120 frames
            // Execute this block every two seconds
        }
        if(this.timer.elapsed(U.FPS * 160)) { 
            // Execute one time this block when 160 seconds have elapsed.
            this.timer.reset(); // The end of the round ? Restart the game :D
            // RestartGame();
        }
    }
}
```

## Class methode 

```ts
constructor(autoStart?: boolean) 
```

```ts
public start()
```

```ts
public stop() 
```

```ts
public reset() : void
```

Not implemented !
```ts
toFormat(format: string) : number
```

```ts
walk(interval: number) : boolean
```

```ts
elapsed(elapsedFrame: number) : boolean
```

Timer are updated by the Engine.
```ts
public update() : void
```