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

##### Inicializar el mundo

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
> Yo lo tengo hecho de la segunda manera, pero probablemente la primera hace pensar menos al ordenador. Ni idea. :sweat_smile: :joy:

##### Hacer avanzar el mundo
Si queremos que pase algo, lo que va a tener que pasar es el tiempo. Para hacer que el tiempo pase en nuestro mundo llamaremos al método `step()`, dentro del método `render()` que tiene nuestra pantalla:
```java
mundo.step(1/45f,6,2); //valores recomendados (1/45f o 1/300f)
```
El primer argumento es la cantidad de tiempo a simular, y los otros dos cosas sobre iteraciones que nos dan bastante igual (algo sobre cuánto poder de computación va a gastar, supongo).

Esta manera sencilla de hacer avanzar el mundo funciona, pero no va a ser muy fiel a la realidad. A poco que queramos un sistema realista tendremos que usar el método _"avanzado"_, que añadiré al final para no volverte loco con tanta información. Si tienes curiosidad o lo necesitas puedes saltar al final. Te dejo. :joy:

### Cómo cocinar un cuerpo para un juego.

Los cuerpos de **Box2D** son como un monstruo de Frankenstein, y se hacen igual: Cogemos un cacho de carne y un molde de galletas. Recortamos. Cogemos otro cacho de carne y otro molde de galletas. Recortamos. Y vamos pegando los cachos.
> Taraaaaaaaaaaa :sunglasses:

Al final tenemos una cosa hecha de muchos cachos de materiales distintos, todos pegados entre ellos.

Pero vayamos paso a paso.

#### Cómo va a ser el cuerpo?

Para poder hacer un cuerpo primero tenemos que decidir qué tipo de cuerpo va a ser, y dónde vamos a poner la chincheta :pushpin: que nos dirá dónde está y nos permitirá moverlo.

Tenemos tres tipos de cuerpos: dinámico, cinemático, y estático.

##### 1. Dinámico: :runner::point_left: 
Los cuerpos dinámicos (`BodyType.DynamicBody`) se pueden mover, y otros cuerpos pueden empujarlos. Aquí entran pelotas, personas, mamuts, bicicletas, ... casi todo, en realidad.

##### 2. Cinemático: :runner::dash:
Los cuerpos cinemáticos (`BodyType.KinematicBody`) se pueden mover, pero no les puede empujar nadie. Aquí entran las plataformas que se mueven y cosas así. Cualquier parte del escenario que se mueva probablemente será cinemática.

##### 3. Estático: :bamboo: 
Los cuerpos estáticos son todo lo que no se puede mover: el escenario y tal. Todos los cuerpos serán estáticos si no decimos nada, así que para los otros dos tipos de cuerpos hay que avisar.

----

Para pedir todas estas cosas (el tipo y la posición de la chincheta), hay que crear lo que ellos llaman la _definición del cuerpo_ (`BodyDef`). 
> Nos lo podemos tomar como la carta de solicitud que hay que enviar al ministerio de asuntos Frankenstein para que nos dejen hacer el cuerpo.

Veamos cómo se pide:
```java
/** En declaración de variables **/
BodyDef solicitud;
/** en el constructor de la pantalla **/
solicitud = new BodyDef(); //empiezo la carta al señor ministro feo
solicitud.type = BodyType.DynamicBody; //aviso a las autoridades de que quiero que se mueva
solicitud.position.set(1,2); //apunto en la carta dónde voy a querer poner la chincheta
```

Y una vez tenemos la solicitud preparada, la enviamos al ministerio y nos dan el permiso para hacer el cuerpo:
```java
//crea un cuerpo que voy a llamar frankie, acorde con la solicitud que he escrito:
frankie = mundo.createBody(solicitud);
```
> Nota: Sí, hay que declararlo antes arriba. Lo dejo para vosotros. :stuck_out_tongue: 

#### Qué moldes voy a necesitar?
Ahora que ya tenemos el cuerpo registrado en la oficina de patentes :joy:, vamos a elegir unos cuantos moldes (`Shape`) para poder recortar de la masa las formas que nos apetezcan.

##### Círculos
Un círculo es un molde para hacer una pelota. Qué listo soy. :grin:

Los círculos se hacen así:
```java
molde_redondo = new CircleShape(); //hago un nuevo molde redondo.
molde_redondo.setRadius(0.3f); //elijo la medida del molde redondo.
```
Lo que sea. Box2D trabaja con las medidas en metros, creo, así que 0.3f debería equivaler a 30cm.

> Como puedo cambiar el radio sobre la marcha, si quiero hacer varias galletas de medidas distintas puedo recortar la primera, hacer `setRadius()`, recortar la segunda, hacer `setRadius()`, ...

##### Cajas
WIP
##### Cadenas
WIP

#### Galletas para frankie