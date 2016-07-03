# Addons

Addons are modules that are automatically updated by the engine. **It's not necessary to update a class extended by United.Addons** ! The abstract class addons is extended by **EventEmitter** which allows to manage events on each extended class.

For exemple, i make a new building class for my game : 

```ts
class Building extends United.Addons {
    
    public mineral: number;

    private timer: United.Timer;
    private day: number;
    private delay: number;
    
    constructor(public name: string,day: number,delay: number) {
        super();
        this.mineral = 0;
        this.day = day;
        this.delay = delay;
        this.timer = new United.Timer();
    }
    
    update() : void {
        if(this.timer.walk(this.delay)) {
            this.mineral += this.day;
            this.emit("receivingMineral",this.mineral);
        }
    }
}

const MineralFactory : Building = new Building("MineralFactory",150,U.FPS * 15);
const GazFactory : Building = new Building("GazFactory",30,U.FPS * 17);
const PlasmaFactory : Building = new Building("PlasmaFactory",200,U.FPS * 60);

MineralFactory.on("receivingMineral",(mineral) => {
    // Catch event and update the interface ! 
    UIText.textRenderer.setText(`${mineral}`);
});
```

No need to update these buildings... The engine do it for you ! That simplify many process where you need behavior. That doesn't means you dont need a real behavior with an actor when you make a graphical game ! But that can separate the update process properly and save the update component for renderer events.

## Complete Abstract class 

```ts
export abstract class Addons extends EventEmitter {
    constructor() {
        super();
        United.Engine.registerAddon(this);
    }
    abstract update();
}
```