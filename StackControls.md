# StackControls 

Permet de gérer des combinaisons d'actions et un support multikey pour une seul et même action. Permet aussi de gérer le clavier et le gamepad en même temps. 

## Exemple 

```javascript
class sampleControls extends United.StackControls.Controls {
    
    UP : United.StackControls.Action = new United.StackControls.Action({
        keyboard: ["Z", "W", "UP"]
    });

    LEFT : United.StackControls.Action = new United.StackControls.Action({
        keyboard: ["Q", "A", "LEFT"]
    });

    RIGHT : United.StackControls.Action =  new United.StackControls.Action({
        keyboard: ["D", "RIGHT"],
    });

    JUMP : United.StackControls.Action =  new United.StackControls.Action({
        keyboard: ["SPACE"],
        mButton: [2]
    });

    __ROULADE : United.StackControls.Action = new United.StackControls.Action({
        keyboard:["SHIFT"]
    });

    roulade() : boolean {
        return this.__ROULADE.isDown() && (this.LEFT.wasJustPressed() || this.RIGHT.wasJustPressed())
    }

    constructor(){super(null)}
}
```