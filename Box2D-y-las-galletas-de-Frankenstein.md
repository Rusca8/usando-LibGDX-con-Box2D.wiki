## Box2D: El laboratorio de Frankenstein del monstruo de las galletas
Si el monstruo de las galletas tuviera un laboratorio para jugar a hacer monstruos de Frankenstein, eso sería Box2D.
> Eeeeeeeeeeeeeeeeeh? :scream: 

Vale, empecemos por el principio. :joy:

### Qué es esto de Box2D?
**Box2D** es un motor de física para nuestro proyecto de **libGDX**. Qué significa esto? Que tú le das los objetos de tu juego, y él ya se las apañará para mirar si chocan o rebotan o _toman el té_.

Si tuviéramos que calcular estas cosas nosotros mismos probablemente no tendríamos ni idea, pero **tranquilos** :bow: , alguien sí que tuvo idea y nos preparó un cacharro que lo hace él solito! :speak_no_evil: 

Ese cacharro se llama **Box2D**. 
> Gracias, señor que sí supo hacerlo! :smile: :smile: :smile:

### Preparando el laboratorio...
Nuestro laboratorio antes de poder funcionar va a necesitar un par de cosas. La primera, que le demos a la corriente.

##### 1. El interruptor

Éste es nuestro interruptor _(de aquellos de palanca, ya sabes, a la vieja usanza)_:
```java
Box2D.init(); //Init de inicializar o de iniciar o de lo que quieras. Que empiece, vamos.
```
Queremos que el interruptor esté nada más entrar a nuestro juego, porque vamos a querer tener el laboratorio encendido desde el principio, así que buscaremos un lugar al principio del código y lo pondremos ahí.
> Yo lo tengo en `Juego.java`, que es como se llama el primer archivo que se abre en mi juego, dentro del método `create()`, que es lo primero que va a leer cuando empiece.

