# Fade

Permet de gérer des fadesIn/Out avec un acteur possédant un spriteRenderer qui couvre toute la caméra du jeu.

# Installation du fade dans le gamecore : 

```javascript
class GameBehavior extends United.Behavior {

    awake() {
        Game.init();
        Game.loadPlugin<United.Fade,United.FadeConstructor>(United.Fade,{
            fadeActor: Sup.getActor("Fade"),
            defaultState : true,
            autoStart: true
        },"fade");
    }
    main($) {
        Game.update();
    }
        
}
Sup.registerBehavior(GameBehavior);
```

# Interface de construction

L'interface de construction de la class United.Fade : 

```javascript
interface FadeConstructor {
    fadeActor: Sup.Actor;
    defaultState?: boolean;
    autoStart?: boolean;
    callback?: United.callback<any>;
}
```

## Méthodes

Constructeur du fade. Prend en argument la target (l'acteur du fade). Le callback s'exécute à la fin de chaque cycle d'animation.

```javascript
constructor(conf : United.FadeConstructor)
```

---

Permet de start ou restart le fade. Passe en paramètre le callback de fin d'exécution (optionnel).

```javascript
start(callback?: United.callback<any>)
```
---

Permet de récupérer la state via Getter/Setter

```javascript
get state() : boolean
set state(value: boolean)
```
---

Permet de récupérer l'opacity via Getter/Setter. 

```javascript
set opacity(value: number)
get opacity() : number
```
---

Permet de mettre à jouer et assurer la bonne exécution du fade. (Marche automatiquement avec le loadPlugin).

```javascript
update() : void
```
---