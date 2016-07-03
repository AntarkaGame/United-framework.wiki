# StackControls 

> Contribued by Purexo : @Purexo_ on twitter! 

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

## Exemple d'utilisation dans un behavior 

```javascript
class PlayerBehavior extends United.Behavior {
    
    private controls : sampleControls = new sampleControls();
    
    awake() {
        Sup.log("Player awake!");
        Game.declare('playerSpeed',0.004);
        Game.declare('playerJumpSpeed',0.15);
    }

    main($) {
        Sup.ArcadePhysics2D.collides(this.actor.arcadeBody2D,Sup.ArcadePhysics2D.getAllBodies());
        const Velocity : Sup.Math.Vector2 = this.actor.arcadeBody2D.getVelocity();
        
        if(this.controls.RIGHT.isDown()) {
            Velocity.x += $.playerSpeed;
        }
        else if(this.controls.LEFT.isDown()) {
            Velocity.x -= $.playerSpeed;
        }
        else {
            Velocity.x = 0;
        }
        
        if(this.controls.UP.wasJustPressed()) {
            Velocity.y += $.playerJumpSpeed;
        }
        
        this.actor.arcadeBody2D.setVelocity(Velocity);
    }
}
Sup.registerBehavior(PlayerBehavior);
```

## Actions méthodes 

#### isDown() 
#### isAllDown() 
#### wasJustPressed() 
#### wasJustReleased()