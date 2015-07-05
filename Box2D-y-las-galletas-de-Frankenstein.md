## Bienvenidos al laboratorio de Frankenstein del monstruo de las galletas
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

#### 1. El interruptor
Vamos a colocar un interruptor para dar corriente al laboratorio _(uno de aquellos de palanca, ya sabes, a la vieja usanza)_. :grin:

Lo haremos así:
```java
Box2D.init(); //Init de inicializar o de iniciar o de lo que quieras. Que empiece, vamos.
```
Queremos que el interruptor esté nada más entrar a nuestro juego, porque vamos a querer tener el laboratorio encendido desde el principio, así que buscaremos un lugar al principio del código y lo pondremos ahí.
> Yo lo tengo en `Juego.java`, que es como se llama el primer archivo que se abre en mi juego, dentro del método `create()`, que es lo primero que va a leer cuando empiece.

#### 2. El mundo
Ya que vamos a jugar a Frankenstein, hagámoslo a lo grande. Vamos a darle a nuestro laboratorio todo un mundo en el que construir! :smile:
> O varios... :speak_no_evil:

Un mundo es un lugar donde hay cuerpos y donde pasan cosas. Cuando creemos cuerpos, los crearemos dentro de nuestro mundo, y cuando pidamos al mundo que avance en el tiempo, nuestros cuerpos se moverán.
> Y cuando digo cuerpo no quiero decir sólo una persona o un mamut, quiero decir también una pelota, una caja, una pared o una estrella deforme con los pinchos amorfos. :stuck_out_tongue:

##### Inicialización (Y se hizo el mundo...)

Nuestro mundo va a querer saber dos cosas:

1. Hacia dónde va la **gravedad**?  :raising_hand: 
2. Puedo dejar que las cosas se **duerman**?  :raising_hand:

La primera es un vector en 2D (`Vector2`), que en la tierra valdría `(0,-10)`, pero que vaya, lo que te apetezca.

La segunda es un boleano (`boolean`), y en general es algo bueno, así que si no tienes un buen motivo para ponerlo `false`, mejor que lo pongas `true`.
> las cosas quieren dormir, tío...  :information_desk_person:

Cómo le decimos al mundo las dos cosas que quiere saber? Pues en su inicialización, dentro del archivo de la pantalla (`Pantalla.java`, o lo que sea):

```java
World mundo = new World(new Vector2(0,-10),true); //A colocar junto a las declaraciones de variables y eso
```
O, si nos va más inicializar las cosas en el constructor:
```java
//junto con las declaraciones de variables:
World mundo;

//Y dentro del constructor:
mundo = new World(new Vector2(0,-10),true);
```

##### Hacer avanzar el mundo
Si queremos que pase algo, lo que va a tener que pasar es el tiempo. Para hacer que el tiempo pase en nuestro mundo llamaremos al método `mundo.step()`