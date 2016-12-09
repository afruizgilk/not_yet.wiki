 
# Plantilla del documento de diseño.
 
Se pretende hacer una descripción de las características que contendrá el juego, como parte del desarrollo (planeación) de dicho software.
 
 
## Concepto
 
 
### Título :
 
Not yet.
 
### Estudio/Diseñadores :
 
Andres Felipe Ruiz Gil

Juan Jose Jimenez
 
### Género :
 
Plataforma, aventura, disparos, lucha.
 
### Plataforma :
 
Computadora personal.
 
### Versión :
 
v1.0
 
### Sinopsis de jugabilidad y contenido :
 
**Not Yet** es un juego de plataforma, aventura y disparos, donde el objetivo es atravesar un lugar con diferentes obstáculos, aliens con diversas difucultades y caracteristicas que pueden ser disparar y ataques secretos para que el zombie no logre su cometido.
A medida que se avanza en el juego se observan diversos modificadores que se verán a medida del progreso del juego
 
**Historia del juego:**
Un soldado ha descubierto que los aliens lo han convertido en un zombie su objetivo es asesinar al lider de los aliens y sacarle la informacion de como volver a su forma original
 
### Categoría :
 
Existen muchos juegos de zombies, por ejemplo [Plants VS Zombies](http://www.popcap.com/es/plants-vs-zombies-2), donde se debe cuidar de la casa , para ello se emplean plantas con diferentes poderes y caracteristicas. Nuestro juego difiere de este, inicialmente por ser plataforma, también el objetivo del juego cambia; pueden ser similares en el hecho de que existen diferentes tipos de zombies, cada uno con una "personalidad" diferente, donde cada tipo de zombie ataca a su modo.
 
 
### Mecánica :
 
El jugador se mueve con los botones que configure a la hora de jugar por defecto flecha arriba, flecha abajo, flecha izquierda, flecha derecha; para lograr sus objetivos, el jugador tiene diferentes ayudas que va adquiriendo a medida que va avanzando en el juego, además de que puede disparar (con un límite de energia), saltar y moverse en todas las direcciones.
 
### Tecnología :
 
Para la producción del juego se utiliza:
 
* Computador
 
* Manejador de versiones (git)
 
* Plataforma de desarrollo colaborativo [github](https://github.com/)
 
* Para modificar las imágenes: [Gimp](https://www.gimp.org/),[Pinta](https://pinta-project.com/pintaproject/pinta/), entre otros.
 
* Se utiliza el buscador [Google](www.google.com) para todo tipo de consultas.
 
* Para la descarga de sonidos: [OpenGameArt](http://opengameart.org/)
 
* El lenguaje de programación utilizado es [Python](https://www.python.org/) con la librería [Pygame](http://www.pygame.org/hifi.html)
 
 
### Público :
 
El juego va dirigido para toda clase de personas, niños, adolescentes, adultos.
 
## Historial de versiones :
 
Se lleva un control de las diferentes versiones del juego con git y github. Cada cambio en escencia se puede admirar en los diferentes commits.
 
 
## Visión general del juego :
 
**Not Yet** es un juego que abarca los diferentes tipos de jugadores no se proyecta especificamente a ningun publico en especial, por el contrario su historia con diversos personaje y una jugabilidad estupenda.
 
## Mecánica del juego
 
### Cámara :
 
La perspectiva que tiene el jugador frente al juego es una vista en 2D.
 
### Periféricos :
 
Los periféricos que utiliza el jugador para el juego, son los generales del computador, el monitor para la visualización, el teclado para el movimiento del jugador y los disparos, y el mouse para interactuar con los menús.
 
### Controles :
 
Los controles utilizados en el juego son las teclas que el usuario desee configurar, tiene 5 opcines: para el movimiento a la izquierda, a la derecha, hacia arriba, hacia abajo y el botón con el que debe disparar.
 
Controles por defecto:
 
**Movimientos:**
     
-flecha arriba
     
-flecha abajo
     
-flecha izquierda
     
-flecha derecha
   
**Disparo:**
     
-Tecla espacio
 
*Menu de pausa:**
 
 -Tecla P
     
**Saltar:**
 
-flecha arriba
 
 
### Puntaje :
 
Se mide por medio de la victoria o la derrota
### Guardar/Cargar :
 
No se tendrá en cuenta almacenamiento de los niveles ni del jugador.
## Estados del juego
 
Los estados del juego son:
1. Pantalla principal.
2. Pantalla de pausa.
3. Historia del juego.
4. Juego.
5. Gameover.
6. Ganador.
 
Se describen las diferentes pantallas a continuación
 
1. **Pantalla de inicio:**
En esta pantalla se dispone de las configuraciones básicas del juego, se puede elegir los botones para  el juego.
Se cuenta con un tutorial de cómo jugar, donde se describe los objetivos del juego.
Existe un botón "Jugar", que envía al jugador directo al campo de juego.
Existe un botón "Salir", que termina la ejecución del proceso y cierra todas las ventanas.
Existe un boton "Creditos" que permite ver los creditos de los creadores
 
2. **Pantalla de pausa:**
       
Esta pantalla se ejecuta en cualquier momento en el que se está jugando, está configurado con la tecla "P".
Cuando se acceda a esta pantalla, el jugador podrá continuar en cualquier momento.
 
3. **Historia del juego:**
 
En esta pantalla se muestra al jugador una introduccion a la historia del juego y el por qué de las situaciones a las cuales se debe enfrentar.
 
4. **Juego:**
       
Donde el jugador puede jugar.
 
5. **Gameover:**
       
Esta pantalla se activa si el jugador pierde toda su vida.
 
6. **Ganador:**
       
Esta pantalla se activa si el jugador cumple con los objetivos del juego.
 
## Interfaces
 
### Nombre de la pantalla :
 
El nombre de todas las pantallas tendrán el siguiente estilo:
 
Not Yet - Game
 
### Descripción de la pantalla :
 
Estas interfaces sirven de intermediarios para la interacción con los usuarios.
 
### Estados del juego :
 
* La pantalla principal puede ser alcanzada por el usuario en el primer momento en que ejecute el juego, o desde el menú de pausa, o cuando gane o pierda, se vuelve al menú principal.
   
* El alcance de las otras pantallas se describieron anteriormente en **Estados del juego**
 
                           
 
 
* Juego:
 
La pantalla del juego puede ser de esta forma:
 
[Ver enlace](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=zombies+game+plataforma&imgrc=zwCQzMilVNfCvM%3A)
 
 
* Pantalla de Gameover:
 
Puede tener el siguiente estilo:
 
[Ver enlace](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=game+over+zombies&imgrc=1XThDqmNBdSZIM%3A)
 
 
* Pantalla de Ganador:
 
Puede tener el siguiente estilo:
 
[Ver enlace](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=winner++zombies&imgrc=UVv2VbOtT8BaYM%3A)
 
 
## Niveles
 
Esta versión del juego contiene un solo nivel con dos subniveles, donde, el primer subnivel consiste en esquivar y matar todos los enemigos y obstáculos que se presenten; el segundo subnivel consiste en superar pruebas mas dificiles y un encuentro a muerte con el Boss del juego y secretos por ser revelados.
 
### Título del nivel :
 
* Subnivel1: Not Yet
* Subnivel2: Casi yet
 
### Encuentro :
 
Al primer subnivel se accede con el simple hecho de comenzar el juego.
El segundo subnivel se accede cuando se atraviesa por todo el subnivel1 sin morir.
 
### Descripción :
 
* **Subnivel1:**
       
En este subnivel aparecen aliens de diversas caracteristicas que hacen que la dificultad para pasar por algunos lugares se torne compleja.
 
* **Subnivel2:**
       
En este subnivel aparecen secuaces con mayor velocidad, alcance y persistencia para evitar que su lider sea alcanzado por el zombie, finalmente al derrotar a toda la fuerza, él lider se presenta y dan una lucha a muerte.
 
### Objetivos :
 
El juego se gana si el jugador logra vencer al lider enemigo y encontrar el secreto para volver a ser normal.
 
### Progreso :
 
La transición del subnivel1 al subnivel2 se nota por el cambio de escenario, por el cambio de sonido, y por el cambio de enemigos en relacion a sus caracteristicas (imagen, movimientos).
 
 
## Miembros del equipo
 
* Andres Felipe Ruiz Gil
* Juan Jose Jimenez
 
## Detalles de producción
 
### Fecha de inicio :
 
Diciembre del 2016
 
### Fecha de terminación :
 
Diciembre del 2016
 
### Presupuesto :
 
Ninguno