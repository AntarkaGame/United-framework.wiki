# Game

Permet la création d'une instance de jeu. C'est un des éléments les plus importants dans la création de votre jeu ! L'instance embarque un chunk qui lui est propre et possède deux méthodes pour la déclaration et suppression de clés à travers le chunk.

___

Voiçi un exemple très simpliste d'un core de jeu : 
```javascript
const Game : United.game = new United.game("test");
Game.declare('level',1);

class TestBehavior extends United.Behavior {

    awake() {
        Game.init();
        Game.linkBehavior(this.reset);
        // Game.pause = true (main is automatically stopped !)
    }
    
    reset() {
        Sup.log("reset testBehavior");
    }
    
    main($) { // $ == store du chunk de l'instance de jeu en cours.
        Game.update();
        $.level++;
        Sup.log($.level);
        Sup.log($.playerPosition);
        if(Sup.Input.wasKeyJustPressed("A")) {
            Game.reset();
        }
    }
        
}
Sup.registerBehavior(TestBehavior);

class PlayerBehavior extends United.Behavior {
    
    awake() {
        Game.declare('playerPosition',this.actor.getPosition());
    }
    
    main($) {
        $.playerPosition = this.actor.getPosition();
    }
    
}
Sup.registerBehavior(PlayerBehavior);
```

## Chargement d'un plugin : 

Voiçi un exemple de chargement de plugin : 

```javascript
awake() {
    Game.init();
    Game.loadPlugin<United.Fade,United.FadeConstructor>(United.Fade,{
        fadeActor: Sup.getActor("Fade"),
        defaultState : true,
        autoStart: true
    },"fade");
}
```

Un plugin possède forcément une méthode `update`. Le loadPlugin enregistre aussi une instance de Chunk si nécessaire. Voiçi la méthode : 

```javascript
loadPlugin<T,I>(plugin: { new(configuration): T }, configuration: I,chunkName?: string) : T
```