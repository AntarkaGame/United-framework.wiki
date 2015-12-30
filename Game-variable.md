# Game variable

Cet page traite de la gestion des variables d'environnement dans l'United framework. Dans l'united framework vous allez pouvoir consulter et récupérer vos variables d'environnement avec `United.$`. Rien ne vous empêche de crée une variable `$` tout court si vous n'utilisez pas Jquery par exemple.

```typescript
class HUDBehavior extends U.Core {
    
    awake() {
        super.awake();
        this.game.add("test",0);
    }

    each() {
        this.game.udp("test",U.$("test")+1);
    }
    
    update() {
        super.update();
        if(U.$("test") > 5) {
        }
    }
    
}
Sup.registerBehavior(HUDBehavior);

```