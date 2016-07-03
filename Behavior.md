# Behavior

The United behavior is a high-level implementation of Sup.Behavior that implements own framework feature like Timer & Events.

With the behavior you can easily make timer or acceed to the global chunk. 

```ts
class TestBehavior extends United.Behavior {
    awake() {
        this.$.playerActor = this.actor; // Register playerActor on the global chunk, retrieve it anywhere on your game
        // Equal to = United.Engine.$.playerActor = this.actor;
        
        // Send and receive events between different behavior with the actor!
        this.$.playerActor.events.on("yolo",function() {
            Sup.log("Yolo emit !!");
        });
    }

    update() {
        // Native timer implementation !
        if(this.walk(60)) {
            this.events.emit("yolo");
        }
    }
}
Sup.registerBehavior(TestBehavior);
```

Behavior component is under development, we need to review many thing about it (and maybe add new cool methode to the behavior).