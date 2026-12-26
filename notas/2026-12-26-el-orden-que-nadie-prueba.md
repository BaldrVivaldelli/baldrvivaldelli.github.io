# El orden que nadie prueba

*Probé Blood, un lenguaje que tiene días de publicado, para ver si me convenía reescribir en él alguna herramienta. No me convenía. Pero trae adentro un revisor de modelos, y terminó revisando cuatro piezas de tres proyectos: una cola de cuadros entre dos hilos, una caída de 120 a 60 cuadros, una cola de trabajos y la lectura de un prompt en una placa de video. No encontró ningún error que no hubiéramos visto antes leyendo. Igual me sirvió más de lo que esperaba, y esta nota es para contar por qué.*

[Blood](https://blood-lang.org) es un lenguaje de sistemas nuevo: compila a código nativo, no tiene recolector de basura y su primera versión pública es del 22 de diciembre. El proyecto mismo avisa que es un pre-alfa temprano y que antes de la 1.0 va a cambiar sin compatibilidad hacia atrás. Yo usé la 0.0.20, del día siguiente.

Le pedí a Claude que lo evaluara corriéndolo, no leyendo la página. La pregunta era concreta: si alguna de mis herramientas ganaba algo pasándose a Blood. La respuesta fue que no, ninguna. Dos días después insistí con otra versión de la misma idea, rehacer en Blood las piezas más delicadas del motor de [la nota anterior](2026-11-11-el-modelo-que-no-entra.md), y la respuesta volvió a ser que no.

Lo que sí propuso fue usar una sola cosa del lenguaje: la biblioteca `verify`, que revisa modelos. Uno describe una pieza como un estado y una lista de acciones, dice qué tiene que valer siempre, y el revisor recorre todos los estados a los que se puede llegar. Si algo se rompe, muestra el camino más corto hasta ahí.

Como siempre: los modelos y casi todo el código los escribió Claude. Las preguntas, qué piezas mirar y qué no dar por bueno fueron míos.

La pregunta que ordenó todo fue:

**¿Qué me puede decir un revisor de modelos que no me diga una prueba?**

Y la respuesta, después de cuatro modelos:

**todos los órdenes en vez de algunos. Pero sólo de lo que le conté, y sólo si antes le planté un error para ver que lo encuentra.**

## Una prueba corre un orden

Una prueba común arma una situación, corre el código y mira el resultado. Si hay dos hilos, corre el orden en que esa vez se cruzaron. Se puede repetir mil veces y van a ser mil órdenes parecidos, los que la máquina elige cuando no está apurada.

Los errores de orden viven en los otros. El hilo que se duerme justo antes del aviso. El aviso que llega cuando nadie escucha. Pasan una vez por semana, en la máquina de otro.

Un revisor de modelos no corre el código. Corre una descripción chica del código, y de esa descripción recorre todo: cada acción posible desde cada estado posible. Si son dieciséis estados, los dieciséis. Si son nueve mil, los nueve mil.

El modelo más chico que tengo entra casi entero acá. Es el de una protección de [telon](2026-10-26-el-fondo-que-nadie-mira.md), mi fondo animado: cuando la pantalla no llega a 120 cuadros por segundo, baja solo a 60, y vuelve cuando puede. Que está abajo se anota en dos lugares del programa, y los dos tienen que decir lo mismo.

```
struct Rhythm { preview: bool, low: bool, pace_low: bool, late: bool }

enum Act { LoadFull, LoadPreview, Decide, Screen, Idle }

fn step(m: Self, s: Rhythm, a: Act) -> Option<Rhythm> {
    let n = s
    match a {
        .LoadFull => n.preview = false,
        // un video sin mitad a la que caer deja de estar abajo
        .LoadPreview => { n.preview = true; n.low = false },
        // cae si se atrasa, vuelve si no
        .Decide => {
            if s.preview { return .None }
            if s.late != s.pace_low { n.pace_low = s.late; n.low = s.late }
        },
        .Screen => n.late = !s.late,
        .Idle => {},
    }
    if m.resets && (a is .LoadFull | .LoadPreview) { n.pace_low = n.low }
    .Some(n)
}
```

Cuatro booleanos: dieciséis estados como mucho. Cinco acciones: cargar un video de 120, cargar una vista previa de 30, decidir, que la pantalla empiece o deje de llegar, y que no pase nada.

Lo que tiene que valer se dice aparte, y no es una cuenta sobre un estado sino sobre lo que viene después:

```
[.LeadsTo { trigger: .Stutters, response: .NoStutter },
 .LeadsTo { trigger: .Halved, response: .NotHalved }]
```

Si hay tirones, en algún momento dejan de haberlos. Si está a la mitad y la pantalla ya llega, en algún momento vuelve. En todos los caminos, no en el que se me ocurrió probar.

## Los dos errores los encontró la lectura

Acá tengo que ser preciso, porque es la parte que más fácil se cuenta mal.

Cuando el primer modelo ya andaba le pregunté a Claude si otro de mis programas también se podía mejorar con Blood. Para contestar tuvo que buscar qué piezas valía la pena modelar, y para eso leyó el código con una pregunta rara en la cabeza: qué estados tiene esto, y quién los cambia.

Leyendo así encontró dos errores reales. Los dos antes de escribir una línea de modelo.

**El primero** es el de arriba. Cargar una vista previa de 30 cuadros, que no tiene mitad a la que caer, volvía a subir el ritmo. Pero el que decide seguía creyendo que estaba abajo. Al volver a un fondo de 120 ya no caía nunca más, y los tirones quedaban hasta reiniciar. Dos lugares que anotan lo mismo y uno solo se enteraba. El arreglo fue una línea: llamar a una función que estaba hecha para eso y que nadie llamaba.

**El segundo** estaba en una cola de trabajos de otro proyecto, en Python. Si un trabajo hacía caer al que los procesa, al levantarse volvía a tomar el más viejo, que era el mismo. Con un trabajo que lo hiciera caer siempre, eso no terminaba más y los demás no salían nunca. No me había pasado: los 39 trabajos reales que tenía la base se habían tomado una sola vez. El arreglo fue darlo por fallado a la tercera y seguir.

Después vino Blood. Claude le describió las dos piezas como eran y el revisor encontró los dos errores. Le describió los arreglos y los dio por buenos, en todos los órdenes.

Entonces, ¿qué puso el revisor? Tres cosas, y ninguna es haberlos descubierto.

La primera es la pregunta. Buscar qué modelar obliga a leer buscando estados repetidos y avisos que se pierden, y así aparecieron.

La segunda es el alcance del arreglo. Que con un tope todo trabajo pedido termina contestado, hecho o fallado, lo probó con topes de uno a cuatro y con el que los procesa cayéndose en cualquier momento, cualquier cantidad de veces. Eso no lo sé escribir como prueba común.

La tercera es que el error quedó guardado. Cada modelo tiene al lado la versión vieja, y tiene que fallar:

```
test "el ritmo: si cargar no reinicia lo medido, la caída puede no volver" {
    let sp = verify.spec<Model, Rhythm, Act>(Model { resets: false })
    let space = sp.explore(.{ name: "ritmo sin reinicio" })
    assert sp.try_liveness_of(space, follows(), deciding(), ...) is .Violated { .. }
}
```

## Atar el modelo al código

Esos dos modelos revisan la idea, no el código. Si mañana alguien cambia el programa y no el modelo, el modelo sigue pasando y no avisa nada. Para eso están las pruebas comunes, que se agregaron con cada arreglo.

El primer modelo que hicimos es distinto, y es el que más me gusta.

En telon hay una cola de cuadros entre el hilo que decodifica y el que dibuja. Se llena en ráfagas y el decodificador duerme largo: se duerme cuando la cola está llena y no se despierta hasta que baja a un umbral. Dos hilos, un candado, una condición. El lugar clásico para que los dos se queden esperándose.

El modelo dice qué tiene que valer: nunca entra un cuadro de más, los dos hilos nunca se esperan uno al otro, mientras alguien siga sacando cuadros el decodificador dormido se despierta, y cerrar alcanza para que termine aunque nadie saque nada. Lo revisa en las 136 combinaciones de capacidad y umbral que la cola acepta.

Y después hace algo más. Blood puede llamar a C, así que el mismo recorrido maneja el `ring.c` de verdad. Desde cada estado del modelo prueba cada acción en el C, valga o no valga, y compara en qué quedó. Si el C pierde un cuadro, lo suelta dos veces, lo da fuera de orden o no avisa, falla. El mensaje es la receta:

```
ring.c 1/0 no hace lo que dice el modelo: Act.Push Act.Push [Act.TakeNext]
```

Capacidad 1, umbral 0: entra un cuadro, el segundo no entra y el decodificador se duerme, sale uno, y ahí el C y el modelo no coinciden.

No encontró ningún error. La cola estaba bien.

Para saber si eso valía algo, Claude rompió `ring.c` a mano de diez maneras. Saltaron nueve. La décima era sacar una línea que limpia una bandera al reiniciar, y no saltó porque no cambia nada: otra función ya la limpia antes de que importe. Una línea de más, encontrada por una revisión que no la pudo hacer fallar.

Hay un caso que me gusta todavía más. Una de las propiedades tiene que **fallar**: con telon en pausa nadie saca cuadros, y el decodificador dormido no se despierta nunca. Es lo que quiero, por eso en pausa no gasta. El modelo lo afirma como una violación esperada.

## Un no también es un resultado

El cuarto modelo es de otra escala y lo pedí por una espina.

El motor de las notas anteriores lee los prompts largos por capas: todos los tokens pasan por una capa antes de ir a la siguiente. Ocho hilos traen del disco los expertos de cada capa a dos zonas de memoria que se alternan, la placa los copia cuando quiere, y mientras tanto la placa le presta su memoria a la lectura y después la recupera. Así un prompt de 4.689 tokens se lee en 18 segundos en vez de 171.

Una vez, en 82 corridas, el mismo prompt tomó otro camino por los expertos. Una sola. Después la busqué con 102 corridas más y una firma de cada paso, y no volvió.

La sospecha natural era una carrera: un hilo lector que todavía no terminó cuando la placa copia, o una lectura sobre memoria que tiene una copia pendiente.

El modelo tiene tres actores, el hilo principal, los lectores y la placa, y cada uno hace lo suyo cuando quiere. De dos a cinco capas, con dos trozos de prompt, con cualquier reparto de los tokens entre expertos, con la memoria alcanzando a la primera, a la segunda o nunca. Son entre 1.754 y 9.106 estados según el tamaño.

Siete cosas tienen que valer siempre. Que cada capa se calcule con los expertos de esa capa. Que la placa nunca copie un experto a medio leer. Que la memoria prestada vuelva antes de generar. Que toda lectura que empieza termine.

Valen las siete, en todos los órdenes.

Entonces plantamos seis errores, uno por vez, y miramos cuánto tarda en encontrarlos:

| error plantado | lo que ve el revisor | pasos |
|---|---|---:|
| subir sin esperar a los lectores | copia a la placa un experto a medio leer | 9 |
| marcar sólo los expertos del último trozo | calcula una capa con un experto que no es de esa capa | 13 |
| devolverle la memoria a la placa antes de soltar la de la lectura | la placa pide memoria que la lectura todavía tiene | 40 |
| rehacer la placa sin tirar los grafos guardados | usa un grafo de una placa que ya no existe | 42 |

Los otros dos saltan igual. Cada uno por su motivo, que es lo que hay que mirar: un error plantado que salta por otra razón es un control falso.

El resultado es un no. Tal como está ordenado, no hay cruce entre los lectores, la copia y la memoria prestada que rompa algo. La corrida rara no fue eso.

No la explica. Me dice dónde no seguir buscando, que después de 102 corridas sin verla de nuevo es lo único que alguien me pudo decir con certeza. Lo que queda está afuera del modelo: el driver, y la memoria de la placa que nadie escribió todavía y que alguna cuenta podría estar leyendo.

## Cómo miente un modelo

Un modelo que pasa no dice nada hasta saber que podía no pasar. En estos cuatro nos engañamos de dos maneras, y nos cubrimos de una tercera.

**Sin «no pasa nada», todo termina.** Las propiedades del tipo «en algún momento» se cumplen solas si el modelo supone que siempre alguien se mueve. Hace falta una acción que no haga nada. Al primer modelo le faltaba, y lo que tenía que despertarse se despertaba gratis.

**Quién avanza va con cada propiedad.** «Cerrar alcanza para que el decodificador termine» tiene que valer cuando nadie saca cuadros, porque el que cierra se queda esperando al hilo. Revisada con los dos hilos avanzando pasa, y no dice lo que yo necesito.

**Un modelo vacío cumple todo.** Si por un error de la descripción ninguna acción vale, hay un estado solo y todas las propiedades se cumplen. No nos pasó, y por las dudas el de la lectura afirma también cuántos estados recorrió.

Las dos primeras las encontraron los errores plantados: uno que tenía que saltar no saltaba.

Y queda la que no tiene arreglo dentro del modelo. Tres de los cuatro revisan lo que yo entendí del código, no el código. Están escritos leyendo, y nada los ata. El de la cola de cuadros es el único que maneja la pieza de verdad, y para el del motor haría falta la placa.

## Un lenguaje recién salido

Blood es demasiado nuevo para depender de él. Lo traté como a cualquier cosa que no conozco y que baja código de internet.

La versión está fijada por hash. Se baja sola a una carpeta al lado de los modelos y corre encerrada: sin red, sin ver mi carpeta personal, con los modelos en sólo lectura. La primera vez son 120 MB y unos 19 segundos. Después, los cuatro modelos juntos tardan unos pocos segundos.

Nada de mis programas depende de eso. Se compilan y se prueban sin Blood. Si un día deja de servir, pierdo una carpeta.

Tropecé con cosas de lenguaje joven. Un comentario de documentación separado de lo que documenta por una línea en blanco no deja cargar el archivo. El mensaje de una prueba que falla se corta cerca de los 250 caracteres, así que para explorar conviene preguntar una cosa por prueba. Un programa que saluda deja 147 MB de caché.

Y el revisor en sí es bueno. El camino más corto hasta el error es lo que hace que uno le crea: nueve pasos que se pueden seguir con el dedo sobre el código.

## En números

| modelo | líneas | qué recorre | atado al código | qué dio |
|---|---:|---|---|---|
| la cola de cuadros | 248 más 205 de C | 136 combinaciones de capacidad y umbral | sí, maneja el C paso a paso | ningún error; 9 de 10 roturas a mano saltan; una línea de más |
| el ritmo | 88 | cualquier orden de cargas y atrasos | no | el error que ya habíamos leído, y el arreglo dado por bueno |
| la cola de trabajos | 126 | topes de 1 a 4, caídas en cualquier momento | no | lo mismo |
| la lectura por capas | 576 | de 2 a 5 capas, 1.754 a 9.106 estados | no | ningún cruce rompe nada: descarta una sospecha |

## Lo que me llevo

Seis reglas.

**Una prueba corre un orden. Un modelo, todos.**  
Y los errores de dos hilos viven en los órdenes que la máquina no elige cuando la estoy mirando.

**Los errores los encontró la lectura.**  
El revisor puso la pregunta que hizo leer así, probó el arreglo en todos los casos y dejó el error guardado para que no vuelva.

**Un modelo que no puede fallar no revisa nada.**  
Primero el error plantado. Tiene que saltar, y por su motivo.

**Sin «no pasa nada», todo termina.**  
La acción vacía y quién avanza se dicen a propósito, propiedad por propiedad.

**El modelo es de la idea. Si se puede, atalo al código.**  
Uno de cuatro maneja la pieza de verdad. Los otros tres dicen lo que yo entendí.

**Un no también es un resultado.**  
No sé qué pasó en esa corrida. Sé una cosa que no fue.

## Dónde está

Los cuatro modelos, con el `Makefile` que baja Blood y lo encierra, están en [modelos-blood](https://github.com/BaldrVivaldelli/modelos-blood). Cada uno trae su error plantado. Se corren con `make` en Linux y piden `clang`, `bwrap` y los headers de FFmpeg.

*Como siempre: los modelos y casi todo el código los escribió Claude, que también encontró los dos errores, leyendo. Las preguntas, qué piezas mirar y qué no dar por bueno fueron míos.*
