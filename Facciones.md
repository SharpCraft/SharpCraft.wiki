#Introducción
Las facciones son un sistema que incentiva la guerra, el compañerismo, el trabajo en equipo y la estrategia, convirtiendo el PvP de Minecraft en algo emocionante y entretenido. Podrás tener tu propio grupo, una "facción", y aliarte con otras o declararles la guerra. Cada uno de estos grupos tiene una jerarquía interna y diferentes miembros.

#Guía básica
Aunque parezca complejo, el sistema de las facciones es realmente sencillo. Primero, es necesario entender unos cuantos conceptos:

###Pertenencia a una facción
Cuando empiezas en el servidor no perteneces a ninguna facción. En ese caso, tienes dos opciones:
- Crear tu propia facción: haz */f create \<nombre_facción>* y luego */f desc \<descripción_facción>*.
- Unirte a una facción existente: si la facción está abierta, haz */f join \<nombre_de_la_facción>*. Si no lo está, necesitas que te inviten desde dentro con */f invite \<jugador>*.  

###Rangos de facción
Las facciones tienen una jerarquía de rangos interna. Los rangos son los siguientes:

- **Recluta:** es el rango con el que se empieza en una facción. Puede hablar por chat de facción y realizar ciertas tareas menores, pero no puede romper ni alterar nada de las zonas protegidas, ni tampoco abrir cofres.
- **Miembro:** rango habitual dentro de una facción. Puede altrar el terreno y abrir los cofres, así como realizar otras tareas.
- **Oficial:** puede ascender y degradar miembros en su facción e invitar a nuevos miembros si la facción es cerrada. Reservado a los miembros de confianza.
- **Líder:** es el creador de la facción, que tiene permisos totales sobre ella. Solo lo puede ostentar una persona a la vez.  

Para ascender a un miembro se usa el comando */f promote \<jugador>*, y para degradarlo */f demote \<jugador>*. Si el líder quiere traspasar su tarea a otro miembro de confianza (¡ATENCIÓN, PROCESO IRREVERSIBLE!) puede hacerlo con */f leader \<jugador>*.

###Sistema de poder
- **Cada uno de los jugadores de SharpCraft tiene un poder que varía entre el 0 y el 10. Cuando se crea una facción, su poder es la suma del poder de los miembros:**  
![Fórmula poder de facción](http://www.sciweavers.org/upload/Tex2Img_1426933507/render.png)  
donde Pf es el poder de la facción y Pm el poder de cada uno de los miembros.

- Por lo tanto, como el límite de poder de cada miembro es 10 y el mínimo 0, el mínimo y el máximo de poder de una facción son:  
![Poder mínimo y máximo de una facción](http://www.sciweavers.org/upload/Tex2Img_1426933859/render.png)  
donde N es el número de miembros de la facción.  
Es decir, **el poder de una facción siempre oscila entre 0 y 10 veces el número de miembros**.

- El poder se va ganando en el tiempo. Cada hora se ganan dos puntos de poder, hasta alcanzar el límite de 10, pero se pierden 2 por cada vez que se muere. Es decir, **el poder se gana jugando sin morir**.

- **Una facción no pierde poder cuando se invita a alguien que muere mucho**, porque todos los miembros anteriores siguen conservando su poder, y el nuevo miembro solo puede sumar. Si el nuevo miembro muere hasta llegar a 0, el poder de la facción será el mismo de antes, y si es diferente de cero, la facción tendrá más poder.

Por ejemplo, si hay una facción llamada LosMejores formada por los miembros A, B y C, el poder mínimo será 0 y el máximo 30 (10 x 3). Si el miembro A tiene 5 puntos de poder, B tiene 3 y C tiene 6, el poder de la facción será la suma, 14, de un máximo de 30 (14/30). Si en ese momento invitan a un miembro D que tiene 2 de poder y éste acepta, la facción pasará a tener 16 de poder. Si este nuevo miembro muere, su poder bajará a 0, y el de la facción a 14 otra vez. Si D vuelve a morir no pasará nada, porque ese miembro ya tiene 0, y el poder de la facción seguirá en 14.

###Chunks y protección
<img src="http://vignette4.wikia.nocookie.net/minecraft/images/e/ec/Chunk.png/revision/latest?cb=20111215173429" height="850" width="160" align="left" hspace=5px>
####Protección de *chunks*
El mundo de Minecraft se divide en columnas de 16x16 bloques, que abarcan desde la roca madre hasta la altura máxima de construcción (256). Estos *chunks*, uno al lado de otro, forman todo el mundo. En total, están formados por 32.768 bloques.  
  
La protección en las facciones funciona por *chunks*, por lo que tienes que tenerlos en cuenta mientras construyes. Para ver un mapa de *chunks*, haz */f map*. Cada uno de los puntos de ese mapa es un *chunk*, y los símbolos te mostrarán quién es su dueño, mirando en la leyenda.

Para proteger un *chunk*, debes estar dentro de él y hacer */f claim*. En caso de que esa zona pertenezca a otra facción, entra en juego el sistema de poder y además deberás pagar, por lo que empieza construyendo en las zonas conquistadas por tu facción y extiéndete por *chunks* sin dueño. Los *chunks* no tienen por que ser adyacentes.

####Relación entre poder y *chunks*
Para conquistar *chunks* de otras facciones se usa la relación entre poder y *chunks* conquistados:

  ***Por cada punto de poder que tenga la facción, se podrá conquistar un*** **chunk**.

Por lo tanto, si un miembro de la facción muere y el poder baja hasta que es inferior al número de *chunks* conquistados, **se podrán conquistar *chunks* de una facción hasta que su número sea igual o inferior al poder.**

La relación se expresa de la siguiente forma: ***Chunks conquistados/Poder actual/Poder máximo***. Puedes visualizar la información de tu facción con */f faction*.

Por ejemplo, hay una facción llamada LosMejores, que tiene 3 miembros y su poder es 14/30, que está siendo atacada por una segunda facción llamada Caballeros que tiene 5 miembros y su poder es 42/50. La facción LosMejores tiene solo 10 *chunks* conquistados, por lo que Caballeros, aunque tenga más poder, no puede conquistarlos, ya que LosMejores no es vulnerable (10/14/30). Pero, entonces, Caballeros empieza a matar a miembros de LosMejores hasta que éstos tienen solamente 10/30 de poder. Como la relación de LosMejores es 10/10/30, aún no son vulnerables, pero al morir un miembro otra vez, el poder cae a 8/30 y entonces LosMejores pasa a tener más *chunks* conquistados que poder, y ya es vulnerable (10/8/30). Caballeros puede conquistar en ese momento 2 *chunks* de LosMejores para él, hasta que la relación volvería a ser positiva (8/8/30).

[<< Volver](https://github.com/SharpCraft/SharpCraft/wiki)