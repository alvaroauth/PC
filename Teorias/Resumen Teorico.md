# Resumen teórico: examen de promoción

Resumen de las Teorías 1 a 9 (y de lo que se toma de la Teoría 10) armado para el **examen teórico de promoción del 14/12/2026**. Está ordenado como el programa, pero cada tema dice cuánto pesa en los exámenes reales.

Fuentes: las teorías y apuntes de clase de este repo, el libro de Andrews (base de la materia), el libro de Grama (cap. 5, para métricas), los **teóricos de promoción resueltos de [fededobal/pc](https://github.com/fededobal/pc/blob/main/2026/Promoci%C3%B3n/Te%C3%B3ricos.md)** (09/11/2025, 16/12/2024 y 03/08/2022) y la [Práctica 1 resuelta de MatiasGuaymas/PC](https://github.com/MatiasGuaymas/PC/blob/main/Resoluciones/Practica-1.md).

**Leyenda:** ⭐ = ya se tomó en un teórico (⭐⭐⭐ = se tomó en los tres). 🔧 = corrijo o completo una resolución de Dobal o Guaymas.

---

## 0. Cómo es el examen

Los tres teóricos que se conocen tienen siempre la misma estructura. Lo que más pesa es **sección crítica** y **métricas**: entre los dos suman más de la mitad de la nota.

| Tema | 03/08/2022 | 16/12/2024 | 09/11/2025 |
| --- | --- | --- | --- |
| Conceptos (concurrencia, paralelismo, sincronización, comunicación) | 0,5 pt | — | 10% |
| **Sección crítica**: 4 propiedades + analizar códigos | 1,5 pt (+ escribir solución con coordinador) | 30% | 25% |
| `await`, semáforos generales vs binarios | — | 20% (junto con S&W/S&C) | 10% (junto con S&W/S&C) |
| Monitores: S&W vs S&C | 1 pt | ✔ | ✔ |
| PMA vs PMS | 0,5 pt | 20% (junto con RPC) | — |
| RPC y Rendezvous, qué le falta a ADA | 0,5 pt | ✔ | 25% (junto con heartbeat) |
| **Heartbeat** (escribir el código) | 2 pt | — | ✔ |
| Pthreads (sincronización) | 1 pt | — | — |
| Librerías de PM (4 tipos de send) | 1 pt | — | — |
| **Métricas** (speedup y eficiencia con procesadores distintos) | 2 pt | 30% | 25% |

Conclusión práctica: tenés que poder **escribir de memoria** las 4 propiedades con un ejemplo de cómo se rompe cada una, **analizar** códigos de SC en 2 minutos cada uno, **calcular** speedup y eficiencia con procesadores heterogéneos y **escribir** un heartbeat.

---

## 1. Conceptos básicos (Teoría 1)

### Concurrencia vs. paralelismo ⭐⭐

- **Concurrencia**: concepto de **software**, no restringido a una arquitectura de hardware ni a una cantidad de procesadores. Especificar la concurrencia es especificar **los procesos concurrentes, su comunicación y su sincronización**. Puede haber concurrencia con un solo procesador (multiprogramación: time slicing y context switch, ejecución intercalada).
- **Paralelismo**: ejecución concurrente sobre **múltiples procesadores** con el objetivo principal de **reducir el tiempo de ejecución**. Acá sí hay acciones en el mismo instante de tiempo.

Frase para el examen: *toda solución paralela es concurrente, pero no toda solución concurrente es paralela*.

### Programa concurrente, proceso y thread

- **Programa concurrente**: especifica dos o más programas secuenciales que pueden ejecutarse concurrentemente como procesos o tareas. Características: **interacción** y **no determinismo** (misma entrada, distintas salidas, difícil de depurar).
- **Proceso**: tiene su propio espacio de direcciones y recursos.
- **Thread (proceso liviano)**: tiene su propio contador de programa y su pila, pero comparte el espacio de direcciones y los recursos del proceso. No maneja el "contexto pesado" (tablas de página). Por eso hay que evitar interferencias explícitamente.
- Los procesos pueden ser **independientes** (raros), **competir** (por recursos: riesgo de deadlock e inanición) o **cooperar** (resolver una tarea común: necesitan sincronizarse).

### Comunicación ⭐

Es el modo en que se organizan y transmiten datos entre tareas concurrentes; requiere protocolos para controlar el progreso y la corrección.

- **Memoria compartida**: los procesos leen y escriben datos en una memoria común. Comunicación **indirecta**. Como no pueden operar a la vez sobre lo compartido, hay que **bloquear y liberar** el acceso (sincronización explícita: semáforos, monitores…).
- **Pasaje de mensajes**: se establece un **canal** (lógico o físico) y un protocolo. Comunicación **explícita y directa**. Los procesos solo comparten canales, así que la exclusión mutua no requiere un mecanismo especial. Los procesos tienen que "saber" cuándo tienen mensajes para leer y cuándo transmitir.

### Sincronización ⭐⭐⭐

**Sincronización** = posesión de información acerca de otro proceso para coordinar actividades. Dos tipos:

- **Por exclusión mutua**: asegurar que solo un proceso tenga acceso a un recurso compartido en un instante de tiempo (que dos procesos no estén a la vez en la misma sección crítica).
- **Por condición**: demorar la ejecución de un proceso hasta que se cumpla una condición dada.

**Ejemplo con los dos tipos** (pedido en 2022, con palabras): buffer limitado con productores y consumidores. Depositar y retirar del buffer se hace con **exclusión mutua**; el productor espera a que haya lugar y el consumidor a que haya un elemento (**condición**). Otro ejemplo (el de Dobal): N alumnos esperan a que estén todos para empezar el examen (condición, barrera) y después entregan de a uno al profesor (exclusión mutua).

### Programación distribuida ⭐

Programa concurrente comunicado **por mensajes**. Supone ejecución sobre una arquitectura de memoria distribuida (cada procesador con su memoria local, conectados por red), aunque puede correr sobre memoria compartida. Diferencias con memoria compartida:

- Los procesos solo comparten **canales**, no variables (las variables son locales a un proceso "cuidador").
- La comunicación es directa y explícita (send/receive), no indirecta a través de variables.
- La exclusión mutua no necesita mecanismos especiales.
- Los procesos interactúan comunicándose; el patrón de interacción define la sincronización.

### Interferencia

Un proceso toma una acción que **invalida las suposiciones** hechas por otro. Ejemplos de la teoría: `if (y <> 0) z = x/y` mientras otro hace `y = 0`; dos procesos que hacen `Público = Público + 1` y pierden incrementos.

### Deadlock: 4 condiciones necesarias y suficientes

1. **Recursos reusables serialmente**: se usan con exclusión mutua.
2. **Adquisición incremental**: se retienen recursos mientras se esperan otros.
3. **No preemption**: los recursos no se quitan por la fuerza, solo se liberan voluntariamente.
4. **Espera cíclica**: hay un ciclo de procesos donde cada uno tiene un recurso que el siguiente espera.

Otras situaciones no deseadas: **inanición** (un proceso nunca accede al recurso) y **overloading** (la carga asignada supera la capacidad del proceso). Lo deseable: **fairness** (equilibrio en el acceso a recursos).

### Prioridad y granularidad

- Un proceso de mayor prioridad puede causar la suspensión (**preemption**) de otro.
- **Granularidad** = relación entre **cómputo y comunicación**. Grano fino: poco cómputo entre comunicaciones (le sirve a arquitecturas fuertemente acopladas). Grano grueso: mucho cómputo entre comunicaciones (le sirve a clusters y redes).

### Problemas de la programación concurrente

Más complejidad por exclusión mutua y sincronización; procesos que pueden no estar "vivos" (pérdida de liveness: deadlock, mala distribución de recursos); no determinismo (cada ejecución puede ser distinta, difícil de depurar); overhead de context switch, comunicación y sincronización; más tiempo de desarrollo; necesidad de adaptar el software al hardware paralelo para ganar rendimiento real.

### Arquitecturas (para preguntas de "dónde aplica")

- **Memoria compartida**: UMA (bus o crossbar, multiprocesadores simétricos SMP) y NUMA (para más procesadores). Problema: **consistencia** de caches. Ejemplos: multicore, GPU.
- **Memoria distribuida**: procesadores con memoria local conectados por red, interacción solo por mensajes, no hay problema de consistencia. Según el acoplamiento: multicomputadores (fuertemente acoplados), memoria compartida distribuida, clusters, redes (débilmente acoplados).

### Notación de la materia

- `co S1 // ... // Sn oc`: ejecuta las Si concurrentemente y **espera a que terminen todas**. `process`: crea procesos que corren en **background** (el que los declara no espera).
- `if B1 → S1 [] B2 → S2 fi`: guardas evaluadas en orden arbitrario, elección **no determinística**; si ninguna es verdadera, no tiene efecto.
- `do B1 → S1 [] ... od`: se repite hasta que **todas** las guardas sean falsas.
- `fa i := 1 to n st B → S af`: for-all con cláusula such-that.

---

## 2. Atomicidad, `await` y propiedades (Teoría 1)

### Acciones atómicas e historias

- **Acción atómica**: transformación de estado **indivisible** (sus estados intermedios no los ve otro proceso).
- La ejecución de un programa concurrente es un **interleaving** de las acciones atómicas de cada proceso. Una ejecución concreta es una **historia (trace)**. Hay muchísimas historias posibles, pero no todas son válidas: la **sincronización** restringe las historias para quedarse con las correctas.
- **Grano fino**: acción atómica implementada por **hardware** (load, store…). `A = B` no es atómica (load + store), `X = X + X` tampoco (load, add, store).
- **Grano grueso**: secuencia de acciones de grano fino que se hace parecer indivisible con `< >`.
- La corrección **no debe depender del tiempo absoluto**: solo importan las secuencias; el programa tiene que ser correcto para todos los interleavings.

**Ejemplos de la teoría:**

- `x = 0; y = 4; z = 2; co x = y + z // y = 3 // z = 4 oc` → y = 3 y z = 4 siempre, pero x puede ser 5, 6, 7 u 8.
- `co z = x + y // x = 3; y = 4 oc` con x = y = 2 → z puede ser 4, 5, 6 o 7, aunque nunca podrías frenar el programa y ver un estado con x + y = 6.
- **Interleaving extremo**: dos procesos hacen N veces `X = X + 1` → X final puede ir de **2** a **2N**. Moraleja: no se puede confiar en la intuición.
- Guaymas, Práctica 1 ej. 1: con P1 `if (x = 0) {y = 4*2; x = y+2}`, P2 `if (x > 0) x = x+1` y P3 `x = (x*3)+(x*2)+1`, los valores 56, 22 y 23 son posibles con distintos interleavings (los arma bajando cada sentencia a load/add/store).

### Referencia crítica y propiedad "A lo sumo una vez" (ASV)

- **Referencia crítica**: referencia a una variable que **otro proceso modifica**.
- Una asignación `x = e` cumple **ASV** si:
  1. `e` tiene **a lo sumo una** referencia crítica y `x` **no es referenciada** por otro proceso, o
  2. `e` no tiene referencias críticas (y entonces `x` puede ser leída por otros).
- Una expresión que no está en una asignación cumple ASV si tiene a lo sumo una referencia crítica.
- Si cumple ASV, su ejecución **parece atómica** (la variable compartida se lee o escribe una sola vez).

Ejemplos: `co x = x+1 // y = y+1 oc` → siempre x = 1, y = 1. `co x = y+1 // y = y+1 oc` → y = 1, x = 1 o 2 (cumple ASV). `co x = y+1 // y = x+1 oc` → **ninguna cumple ASV**: puede dar x = 1 e y = 1, que no corresponde a ninguna ejecución secuencial.

### Las 3 formas de usar `await` ⭐

`< await (B) S; >`: B es la condición de demora; S es una secuencia que termina; se garantiza que B es verdadera cuando empieza S y nadie ve estados intermedios de S.

| Forma | Qué hace | Ejemplo |
| --- | --- | --- |
| `< S; >` | **Acción atómica incondicional**: exclusión mutua, sin esperar nada | `< total = total + aux; >` |
| `< await (B); >` | **Solo sincronización por condición**: espera a que B sea verdadera | `< await (act == id); >` |
| `< await (B) S; >` | **Condición + exclusión mutua**: espera B y ejecuta S atómicamente | `< await (cant > 0) cant--; >` (es el P de un semáforo) |

Si B cumple ASV, `< await (B); >` se implementa con busy waiting: `while (not B) skip;`. El `await` general es muy expresivo pero **caro de implementar**.

### Seguridad y vida ⭐

Una **propiedad** es un atributo verdadero en **todas** las historias. Toda propiedad es de seguridad o de vida:

- **Seguridad (safety)**: *nada malo pasa*; estados consistentes. Ejemplos: **exclusión mutua**, ausencia de interferencia, corrección parcial.
- **Vida (liveness)**: *eventualmente algo bueno pasa*; el programa progresa. Ejemplos: terminación, que un pedido sea atendido, que un mensaje llegue, que un proceso entre a su SC, **ausencia de deadlock**. Dependen de la **política de scheduling**.

### Fairness y políticas de scheduling

**Fairness**: garantizar que los procesos tengan chance de avanzar, sin importar lo que hagan los demás. Una acción es **elegible** si es la próxima del proceso; la **política de scheduling** elige cuál se ejecuta.

| Tipo | Definición | Ejemplo |
| --- | --- | --- |
| **Incondicional** | Toda acción atómica **incondicional** elegible eventualmente se ejecuta | Round robin en monoprocesador hace terminar `co while (continue); // continue = false; oc` |
| **Débil** | Incondicional + toda acción **condicional** elegible se ejecuta **si su guarda se vuelve verdadera y permanece verdadera** hasta que el proceso la ve | No alcanza si la guarda oscila true/false |
| **Fuerte** | Incondicional + toda acción condicional elegible se ejecuta **si su guarda es verdadera con infinita frecuencia** | Con `try = true; try = false` en loop, solo una política fuertemente fair garantiza que `await (try)` pase |

Una política fuertemente fair práctica es difícil: alternar procesos en cada acción lo es pero es impráctico; round robin es práctico pero no es fuertemente fair.

---

## 3. Problema de la sección crítica (Teoría 2) ⭐⭐⭐

```text
process SC[i = 1 to n] {
  while (true) {
    protocolo de entrada;   # el "<"
    sección crítica;
    protocolo de salida;    # el ">"
    sección no crítica;
  }
}
```

### Las 4 propiedades (definición textual de la cátedra)

| Propiedad | Tipo | Definición | Cómo se rompe (con palabras) |
| --- | --- | --- | --- |
| **Exclusión mutua** | Seguridad | A lo sumo un proceso está en su SC | Consultar un flag `libre` y después ponerlo en false en **dos pasos separados**: dos procesos leen `true` a la vez y entran los dos |
| **Ausencia de deadlock (livelock)** | Vida | Si 2 o más procesos tratan de entrar a sus SC, **al menos uno tendrá éxito** | Cada proceso **avisa primero** que quiere entrar y **después** chequea si el otro avisó: los dos ven al otro interesado y esperan para siempre |
| **Ausencia de demora innecesaria** | Vida | Si un proceso trata de entrar a su SC y los otros están en sus SNC o terminaron, el primero **no está impedido** de entrar | **Turnos estrictos** o un coordinador que atiende **en orden fijo** y se queda esperando a uno que no pidió: el 50 espera que pidan del 0 al 49 con la SC libre |
| **Eventual entrada** | Vida | Un proceso que intenta entrar a su SC **eventualmente lo logra** | Un coordinador que siempre elige **el de menor id** o siempre arranca a buscar **desde 0**: si los de id bajo siguen pidiendo, el de id alto nunca entra (inanición) |

### Cómo analizar un código en el examen (checklist)

1. **Exclusión mutua**: ¿hay un "chequear y después asignar" sin `< >`? (`while (ocupado) skip; ocupado = true;`). ¿Un coordinador da permiso a otro antes de que el anterior salga?
2. **Deadlock**: ¿cada uno levanta su flag y después espera al otro? ¿Hay alguna carrera que deje a todos esperando una señal que ya pasó?
3. **Demora innecesaria**: ¿hay turnos fijos (`turno = turno + 1`, alternancia 1-2) o un coordinador que espera **bloqueado** a un proceso puntual en vez de recorrer?
4. **Eventual entrada**: ¿el recorrido del coordinador siempre empieza desde el mismo lugar o favorece siempre al menor id? Si recorre circularmente **sin reiniciar** (round robin), está bien.

Supuestos que conviene escribir: "SC y SNC terminan", "lectura y escritura de variables simples son atómicas", y si el código usa una cola compartida, si `push`/`pop` son atómicos o no.

### Códigos que ya se tomaron (con veredicto)

**09/11/2025** (los 5 códigos de la foto del examen):

| Código | Veredicto |
| --- | --- |
| 1. `aviso[2]`: `aviso[id] = true; while (aviso[1-id]) skip;` | **Deadlock**: los dos ponen su aviso en true antes del while y quedan iterando para siempre |
| 2. Cola: `push(c, id); while (top(c) <> id) skip; SC; pop(c, aux);` | **Correcto si `push`/`pop` son atómicos** (además respeta orden de llegada). 🔧 Dobal lo da como correcto sin aclarar; si no son atómicos, dos `push` intercalados pueden corromper la cola y perder un id (ese proceso esperaría para siempre). Escribí el supuesto |
| 3. Admin que en cada vuelta hace `act = 0` y busca el primer `aviso` en true; el worker pone `act = -1` al salir | Cumple EM, ausencia de deadlock y de demora innecesaria. **No cumple eventual entrada**: como siempre reinicia en 0, los de id bajo tienen prioridad permanente y los de id alto pueden morirse de hambre |
| 4. `turno = 0`; cada worker hace `SNC; while (turno <> id) skip; SC; turno = turno + 1;` | 🔧 Dobal dice que cumple todo, pero **viola ausencia de demora innecesaria**: si el 1 quiere entrar mientras el 0 sigue en su SNC, la SC está libre y el 1 igual espera. Es el mismo defecto que el Código 3 de 2024 (orden fijo) |
| 5. `while (ocupado) skip; ocupado = true;` | **Viola exclusión mutua**: chequeo y asignación son dos pasos; dos procesos pueden leer `false` a la vez |

**16/12/2024** (100 workers que avisan con `aviso[id] = true; while (aviso[id]) skip; SC; libre = true;` y un Admin):

| Código | Veredicto |
| --- | --- |
| 1. Admin recorre circularmente, hace `aviso[i] = false; libre = false;` y **no espera** | **Viola exclusión mutua**: le da permiso a Y mientras X sigue en su SC; `libre` no sirve para nada |
| 2. Igual que el 1 pero después hace `while (not libre) skip;` | Es la versión "correcta" de las tres. 🔧 Ojo con un detalle: como hace `aviso[i] = false` **antes** de `libre = false`, si el worker hace su SC y pone `libre = true` en el medio, el Admin pisa `libre` con false y queda esperando para siempre (deadlock). Se arregla invirtiendo el orden: `libre = false; aviso[i] = false;`. En 2025 la cátedra usó `act` con el índice, que no tiene esta carrera. Vale la pena mencionarlo |
| 3. El Admin espera en orden fijo: `while (not aviso[i]) skip;` y recién después avanza `i` | **Viola ausencia de demora innecesaria**: si llega el 50, espera que pidan del 0 al 49 en orden |

**Guaymas, Práctica 1 ej. 6** (alternancia estricta entre 2 procesos con `turno`): cumple EM, ausencia de deadlock y eventual entrada; **no cumple demora innecesaria** (el 2 no puede entrar si el 1 se queda en su SNC sin cambiar el turno). 🔧 En la tabla de Guaymas, SC2 dice `while (turno == 2)`; tiene que ser `while (turno == 1)`.

### Implementar `await` con una solución de SC

- `< S; >` → `SCEnter; S; SCExit;`
- `< await (B) S; >` → `SCEnter; while (not B) { SCExit; SCEnter; } S; SCExit;` (correcto pero spinning; para reducir contención de memoria se agrega un `Delay` entre SCExit y SCEnter).
- Si S es skip y B cumple ASV → `while (not B) skip;`.

### Soluciones al problema de la SC

| Solución | Idea | Necesita | Observaciones |
| --- | --- | --- | --- |
| Deshabilitar interrupciones | Entrar = deshabilitar, salir = habilitar | Monoprocesador | **No sirve en multiprocesador**; pierde multiprogramación durante la SC |
| Grano grueso con `in1`, `in2` | `< await (not in2) in1 = true; >` | `await` | Cumple las 4 con scheduling **fuertemente fair**. Para n procesos se cambia por un `lock` |
| **Spin lock con Test & Set** | `while (TS(lock)) skip;` … `lock = false;` | Instrucción TS | Cumple las 4 con scheduling fuertemente fair (débil alcanza en la práctica). No controla el orden de los demorados |
| Test-and-Test-and-Set | `while (lock) skip;` antes de cada TS | TS | Reduce la **contención de memoria** (TS escribe siempre) pero no la elimina |
| **Tie-Breaker** (Peterson) | Un flag por proceso + `ultimo`; se demora al **último** en empezar | Solo variables compartidas; **débilmente fair** | Para n procesos: n−1 etapas de tie-breaker de a dos, complejo y caro |
| **Ticket** | `turno[i] = FA(numero, 1); while (turno[i] <> proximo) skip; ... proximo++` | Fetch & Add | Fair con scheduling débilmente fair. Problema: `numero` y `proximo` crecen sin límite. Sin FA hay que simularlo con otra SC y puede dejar de ser fair |
| **Bakery** | Cada uno toma `max(turno) + 1` y espera a ser el menor `(turno, id)` | Nada especial | Fair y sin instrucciones especiales, pero más compleja. Los procesos se chequean entre sí, no contra un contador global |

Tie-Breaker de grano fino (2 procesos), por si piden escribirlo:

```text
bool in1 = false, in2 = false; int ultimo = 1;
process SC1 { while (true) { in1 = true; ultimo = 1;
                             while (in2 and ultimo == 1) skip;
                             SC; in1 = false; SNC; } }
process SC2 { while (true) { in2 = true; ultimo = 2;
                             while (in1 and ultimo == 2) skip;
                             SC; in2 = false; SNC; } }
```

### Solución de grano fino con coordinador ⭐ (2022, también es la Práctica 1 ej. 7)

"Sin `await`, sin TS, sin semáforos; SC[i] le avisa al coordinador, espera permiso y al salir le avisa":

```text
bool aviso[1:N] = ([N] false), permiso[1:N] = ([N] false), libre[1:N] = ([N] false);

process SC[id: 1..N] {
  while (true) {
    aviso[id] = true;
    while (not permiso[id]) skip;
    SC;
    permiso[id] = false;
    libre[id] = true;
    SNC;
  }
}

process Coordinador {
  while (true)
    for (i = 1 to N)
      if (aviso[i]) {
        aviso[i] = false;
        permiso[i] = true;
        while (not libre[i]) skip;
        libre[i] = false;
      }
}
```

Cumple las 4: EM (da un permiso por vez y espera `libre[i]`), sin deadlock, sin demora innecesaria (recorre con `if`, no se bloquea esperando a uno que no pidió) y eventual entrada (recorre circularmente sin reiniciar). 🔧 La versión de Guaymas usa `actual` y tiene un typo: `while (actual != 1)` debe ser `while (actual != -1)`.

---

## 4. Barreras (Teoría 2)

**Barrera**: punto de demora al que deben llegar **todos** los procesos antes de que cualquiera pueda seguir. Suele reutilizarse (algoritmos iterativos).

- **Contador compartido**: `< cantidad++ >; < await (cantidad == n) >` (con `FA(cantidad, 1); while (cantidad <> n) skip;`). Problema: **¿cuándo se reinicia en 0** para la siguiente iteración? Además todos leen la misma variable (contención).
- **Flags y coordinador**: `arribo[i]` y `continuar[i]`; cada worker espera solo su flag. El coordinador espera todos los arribos y después habilita a todos. Problemas: necesita un **proceso y procesador extra** y su tiempo es **proporcional a n**.
- **Árbol (combining tree barrier)**: cada worker también coordina; los arribos suben por el árbol y los "continuar" bajan. Más eficiente para n grande.
- **Barrera simétrica**: se arma con barreras de a dos (todos hacen lo mismo). **Butterfly barrier** (n potencia de 2): **log₂ n etapas**; en la etapa s cada worker sincroniza con el que está a distancia **2^(s−1)**.

**Defectos del busy waiting** (motivan semáforos): protocolos complejos sin separación clara entre variables de sincronización y de cómputo, difíciles de probar, e **ineficientes en multiprogramación** (el procesador que hace spinning podría usarlo otro proceso).

---

## 5. Semáforos (Teoría 3) ⭐

**Semáforo** (Dijkstra, 1968): TAD con un valor entero **no negativo** y solo dos operaciones **atómicas**: `V` señala un evento (incrementa) y `P` demora hasta que ocurra un evento (decrementa). Siempre se inicializan al declararlos.

### Generales vs. binarios ⭐⭐

| | Semáforo general (counting, el de la práctica) | Semáforo binario |
| --- | --- | --- |
| Valores | Cualquier entero ≥ 0 | Solo 0 o 1 |
| `P` | `P(s): < await (s > 0) s = s - 1; >` | `P(b): < await (b > 0) b = b - 1; >` |
| `V` | `V(s): < s = s + 1; >` | `V(b): < await (b < 1) b = b + 1; >` |
| Diferencia | `V` **nunca se demora**; puede contar recursos de varias unidades (dejar pasar hasta k procesos) | `V` **se demora** si el semáforo ya vale 1; sirve para exclusión mutua y señalización de a un evento |

🔧 Dobal deja incompleta la respuesta de 2024: la clave es que el binario también tiene una guarda en el `V`.

**No se puede suponer** que los procesos demorados en un `P` se despiertan en orden (si la implementación fuera con cola serían fair, pero en la materia **no se asume**).

### Usos según el valor inicial

| Inicial | Uso | Ejemplo |
| --- | --- | --- |
| 1 | Exclusión mutua | `P(mutex); SC; V(mutex);` |
| 0 | **Señalización de eventos** | barrera de 2: `V(llega1); P(llega2);` (si los dos hacen `P` primero → deadlock) |
| n | **Contador de recursos** | `vacio = n` en un buffer limitado |

- **Semáforo binario dividido (SBS)**: semáforos binarios b1…bn con el invariante **0 ≤ b1 + … + bn ≤ 1**. Cada camino empieza con un `P` sobre uno y termina con un `V` sobre otro; lo que queda en el medio ejecuta con exclusión mutua. Ejemplo: `vacio = 1, lleno = 0` en un buffer unitario.
- **Semáforo privado**: solo **un** proceso hace `P` sobre él; sirve para despertar a un proceso puntual (`b[id]`).

### Problemas clásicos

- **Buffer limitado**: `vacio = n`, `lleno = 0`. Con varios productores/consumidores, depositar y retirar son SC → `mutexD` y `mutexR` (si no, se retira dos veces el mismo dato o se pisa uno).
- **Filósofos** (exclusión mutua selectiva): si todos toman primero el izquierdo → **deadlock** (espera cíclica). Solución: uno toma los tenedores en orden inverso (rompe el ciclo).
- **Lectores y escritores**:
  - Como **exclusión mutua**: el primer lector hace `P(rw)` y el último `V(rw)`, con `nr` protegido por `mutexR`. Da **preferencia a los lectores** → no es fair (los escritores pueden morir de hambre).
  - Como **sincronización por condición**: `< await (nw == 0) nr++ >` y `< await (nr == 0 and nw == 0) nw++ >`, implementado con **passing the baton**.

### Passing the baton

Técnica general para implementar `await` arbitrarios **con semáforos**, controlando en qué orden se despiertan los procesos.

- Semáforo `e = 1` para entrar a las acciones atómicas; por cada guarda distinta Bj, un semáforo `bj = 0` y un contador `dj` de demorados. `e` y los `bj` forman un **SBS**.
- Quien está en la SC "tiene el baton". Al salir, **le pasa el baton** a un proceso demorado cuya condición ya es verdadera (`V(bj)`) **sin liberar** `e`; si no hay ninguno, libera `e`.

```text
P(e); if (not Bj) { dj++; V(e); P(bj); }   # DELAY
Sj;
SIGNAL:  if (B1 and d1 > 0) { d1--; V(b1); }
         [] ... [] (Bn and dn > 0) { dn--; V(bn); }
         else V(e);
```

### Alocación de recursos: Shortest Job Next

`request(tiempo, id)`: si está libre, se asigna; si no, se encola (tiempo, id) y se duerme en su `b[id]`. `release()`: si hay pendientes, se le pasa el recurso al de **menor tiempo** con `V(b[id])` (sin liberar); si no, `libre = true`. SJN minimiza el tiempo promedio pero es **unfair** (un trabajo largo puede esperar siempre); se mejora con **aging**. Para orden de llegada: cola FIFO en vez de ordenada.

---

## 6. Monitores (Teoría 4) ⭐

**Monitor**: módulo que **encapsula** la representación de un recurso (variables permanentes) y las operaciones (procedures), que son el único medio para manipularlo. Programa = **procesos activos** + **monitores pasivos**. Ventaja frente a semáforos: el código de sincronización no queda disperso, y quien llama ignora cómo está implementado.

### Comunicación y sincronización en monitores ⭐ (2022)

- **Comunicación**: llamando a los procedures (`Monitor.op(args)`); un proceso deja información en las variables permanentes y otro la obtiene llamando a otro procedure. Es **indirecta**.
- **Exclusión mutua**: **implícita**; los procedures de un mismo monitor no ejecutan concurrentemente (a lo sumo un proceso activo dentro del monitor).
- **Sincronización por condición**: **explícita**, con variables condición (`cond cv`), cuyo valor es una cola de procesos demorados:
  - `wait(cv)`: el proceso se demora **al final** de la cola de `cv` y **libera** el monitor.
  - `signal(cv)`: despierta al **primero** de la cola (si hay); si no hay nadie, **no tiene efecto**.
  - `signal_all(cv)`: despierta a todos.
  - Existen `empty(cv)`, `wait(cv, rank)` y `minrank(cv)`, pero **no se usan en la práctica**.

### Signal and Continue vs. Signal and Wait ⭐⭐⭐

| | **Signal and Continue (S&C)**, el de la materia | **Signal and Wait (S&W)** |
| --- | --- | --- |
| El que hace `signal` | **Sigue** ejecutando en el monitor | **Sale** y vuelve a competir por el monitor |
| El despertado | Pasa a **competir** por el monitor (cola de entrada) y sigue desde la instrucción posterior al `wait` | **Entra directo** y ejecuta desde la instrucción posterior al `wait` |
| Consecuencia | Cuando el despertado vuelve a ejecutar, **la condición puede haber cambiado** → se usa `while (cond) wait(cv)` | Al despertado le garantizan la condición → alcanza con `if` |

El monitor tiene 3 "lugares": la cola de entrada (esperan acceso), las colas de cada variable condición y el proceso que está ejecutando.

### `wait`/`signal` vs. `P`/`V`

| `wait` | `P` |
| --- | --- |
| El proceso **siempre** se duerme | Solo se duerme si el semáforo vale 0 |

| `signal` | `V` |
| --- | --- |
| Si hay dormidos, despierta al **primero**; si no, **no tiene efecto** (no se "acumula") | **Incrementa** el semáforo aunque no haya nadie esperando (queda registrado); no despierta en ningún orden |

### Técnicas

- **Condición básica**: `while (not B) wait(cv)` (ej. buffer limitado con `not_lleno` y `not_vacio`).
- **Passing the condition**: el que libera **no** actualiza el estado y le pasa el recurso directamente al despertado (simular un semáforo FIFO con un contador `espera` en vez de `empty`).
- **Wait con prioridad**: `wait(cv, rank)` para SJN; el `wait` no va en un loop porque decide el que libera.
- **Variables condición privadas**: `cond turno[N]` + cola ordenada; es la forma de hacer SJN o prioridades **sin** `wait` con rank.
- **Broadcast signal / covering condition**: `signal_all` cuando no se sabe a quién despertar (reloj lógico: `tick` despierta a todos y cada uno rechequea). Ineficiente; mejor wait con prioridad o condiciones privadas.
- **Rendezvous** (peluquero dormilón): cliente y peluquero pasan por varias etapas de sincronización, empezando con una barrera de dos.
- **Scheduling de disco**: SST (el cilindro más cercano, **unfair**), SCAN/LOOK (ascensor, fair pero con mucha varianza), CSCAN/CLOOK (una sola dirección, fair y menos varianza). **Monitor separado** (el usuario hace `pedir` → accede → `liberar`; el scheduler es visible y todos deben respetar el protocolo) vs. **monitor intermedio** (un solo llamado; el scheduling es transparente).

---

## 7. Pasaje de mensajes asincrónico, PMA (Teoría 5)

### Canales y primitivas

- Los procesos **solo comparten canales**. Tipos según el uso: **mailbox** (cualquiera envía y recibe), **input port** (un receptor, muchos emisores), **link** (un emisor y un receptor).
- `chan ch(tipos)`: cola de mensajes enviados y no recibidos, **en principio ilimitada**, con acceso **atómico** y orden **FIFO**. Se supone que los mensajes no se pierden ni se modifican.
- `send ch(expr)`: agrega al final y **no bloquea** al emisor.
- `receive ch(vars)`: **bloquea** hasta que haya un mensaje (no hace falta polling).
- `empty(ch)`: usar con cuidado: puede dar false y que otro receptor se lleve el mensaje, o dar true y que llegue uno justo después.

### Relación entre mecanismos

Semáforos mejoran el busy waiting; monitores combinan EM implícita con señalización explícita; **PM extiende los semáforos con datos**; **RPC y rendezvous combinan la interfaz procedural de los monitores con PM implícito**.

### Patrones de interacción

- **Filtros (productor/consumidor)**: proceso cuya salida es función de su estado y de lo que recibe. **Red de ordenación (merge network)**: filtros `Merge` que mezclan dos streams ordenados terminados en EOS; para n valores, **n − 1 procesos** y ancho **log₂ n**. Naming estático (arreglo global de canales) o dinámico (canales como parámetros, necesita coordinador).
- **Cliente/servidor (monitores activos)**: los clientes mandan por un canal de **requerimientos compartido** y reciben por un **canal de respuesta propio** (si fuera compartido, un cliente podría llevarse la respuesta de otro). Con varias operaciones, el servidor hace un `case` por tipo. Si un pedido no se puede atender, el servidor lo **guarda en una cola de pendientes** y responde después.
- **Dualidad monitores ↔ PM**:

| Monitores | Pasaje de mensajes |
| --- | --- |
| Variables permanentes | Variables locales del servidor |
| Identificadores de procedures | Canal `request` y tipos de operación |
| Llamado a un procedure | `send request(); receive respuesta()` |
| Entry del monitor | `receive request()` |
| Retorno del procedure | `send respuesta()` |
| `wait` | Guardar el pedido pendiente |
| `signal` | Recuperar y procesar un pedido pendiente |
| Cuerpos de los procedures | Ramas del `case` según la operación |

  Con memoria compartida conviene monitores; con arquitecturas distribuidas, PM.
- **Continuidad conversacional**: un alumno pide atención por un canal global, un docente libre le contesta su id y desde ahí conversan por canales propios hasta que no quedan dudas.
- **Pares que interactúan** (cada uno tiene un valor y todos deben conocer mínimo y máximo):

| Esquema | Mensajes | Comentario |
| --- | --- | --- |
| Centralizado | 2(n − 1) | Todos le mandan al coordinador, que reenvía mín y máx. Solo el primer receive del coordinador demora mucho |
| Simétrico (todos con todos) | n(n − 1) (n con broadcast) | El más corto de programar (SPMD), pero el que más mensajes usa |
| Anillo | 2n − 1 | Lineal como el centralizado, pero **lento**: los mensajes dan dos vueltas completas y cada uno espera al anterior |

---

## 8. Pasaje de mensajes sincrónico, PMS (Teoría 6)

### PMA vs. PMS ⭐⭐

| | PMA | PMS |
| --- | --- | --- |
| `send` | **No bloqueante**: el emisor deja el mensaje y sigue | **Bloqueante** (`sync_send` o `!`): el emisor espera a que el receptor **reciba** |
| Canales | Mailbox, input port o link | **Link** (punto a punto, un emisor y un receptor) |
| Mensajes encolados | Ilimitados | **A lo sumo 1** por canal |
| Concurrencia | Mayor (el emisor no espera) | Menor (los emisores se bloquean) |
| Deadlock | Menos probable | **Más probable**: todos los send/receive tienen que hacer matching |
| Buffering | Implícito | Hay que programar un **proceso buffer** si se necesita |

- **Principal ventaja de PMS sobre PMA**: usa **menos memoria**, porque cada canal tiene a lo sumo un mensaje pendiente (la teoría lo dice así: "la cola se reduce a 1 mensaje → menos memoria"). Como plus, cuando el `send` termina el emisor **sabe** que el mensaje fue recibido (punto de sincronización).
- **Desventajas**: menos concurrencia (productor/consumidor con velocidades que alternan: con PMS manda siempre el más lento; con PMA la cola absorbe la diferencia; también un cliente que libera un recurso o pide un write se demora sin motivo) y más riesgo de deadlock (dos procesos que hacen `send` primero y `receive` después).
- Resumen de una línea: en PMA **el envío no bloquea y la recepción sí**; en PMS **bloquean los dos**.

### CSP (Hoare, 1978)

- Introduce **PMS** y la **comunicación guardada** (PM con espera selectiva). En CSP se basan OCCAM, ADA y SR.
- `Destino ! port(e1, …, en)` (salida) y `Fuente ? port(x1, …, xn)` (entrada); `Fuente[*]` recibe de cualquiera del arreglo. Cuando hacen matching se ejecutan juntas: efecto de **asignación distribuida**.

### Comunicación guardada

`B; C → S`: B es booleana (si se omite, es true) y C una sentencia de comunicación.

- La guarda **tiene éxito** si B es verdadera y C se puede ejecutar sin demora.
- **Falla** si B es falsa.
- **Se bloquea** si B es verdadera pero C no puede ejecutarse todavía.

En un `if`: si todas fallan, termina sin efecto; si alguna tiene éxito, se elige una **no determinísticamente**; si hay bloqueadas y ninguna exitosa, espera. El `do` repite hasta que **todas fallen**.

Ejemplos de la teoría: `Copiar` con buffer de 80 caracteres (`cantidad < 80; Oeste?(...)` y `cantidad > 0; Este!(...)`), alocador de recursos sin guardar pedidos pendientes (la guarda `disponible > 0` hace esperar el `acquire`), intercambio simétrico **sin deadlock** gracias al no determinismo, criba de Eratóstenes como pipeline de filtros, ordenamiento odd/even exchange.

---

## 9. RPC y Rendezvous (Teoría 7) ⭐⭐

### Característica común (LA principal) ⭐⭐⭐

Suponen un **canal bidireccional**: combinan una interfaz **tipo monitor** (operaciones exportadas que se invocan con `call`) con **mensajes sincrónicos**: **el llamador se demora hasta que la operación termina de ejecutarse y le devuelven los resultados**. No solo espera a que lo reciban, como en PMS. Por eso son ideales para cliente/servidor (con PM hacían falta dos canales y uno de respuesta por cliente).

### Diferencias ⭐

| | **RPC** | **Rendezvous** |
| --- | --- | --- |
| Quién atiende | Se crea un **proceso nuevo** (conceptualmente) por cada llamado | Un **proceso existente** que ejecuta una sentencia de entrada (`in`/`accept`) |
| Servidor | Pasivo (procedures) | **Activo** |
| Concurrencia dentro del módulo | Los llamados se atienden **concurrentemente** | Se atienden **de a uno** |
| Sincronización | **Es solo comunicación**: la EM y la condición dentro del módulo hay que programarlas (semáforos, monitores…) | **Combina comunicación y sincronización** |
| Ejemplos | Java RMI | ADA |

- **RPC**: `module` con `op` (visibles) y `proc` (cuerpos); `call Modulo.op(args)`. El llamador espera mientras el proceso servidor ejecuta el procedure; al terminar devuelve los resultados y muere. RMI tiene 3 componentes: interfaz, clase servidor que la implementa y clientes.
- **Rendezvous**: `in op(formales) → S; ni` demora al servidor hasta que haya un llamado pendiente, toma **el más viejo**, ejecuta S y devuelve los resultados; después siguen los dos.
- **Rendezvous con comunicación guardada**: `in op1(formales) and B1 by e1 → S1 [] … ni`, donde los **Bi** son expresiones de sincronización y los **ei** de scheduling; **ambos pueden referenciar los parámetros formales**. Ejemplo: `in pedir(tiempo) and libre by tiempo → libre = false` es un SJN en una línea.

### ADA

- **Tasks** con **entries** declarados en la especificación; `task type` para arreglos de tareas.
- Llamado: `Tarea.entry(params)` (el llamador espera a que termine el accept). **Entry call condicional**: `select call; else …` (si no lo atienden ya, hace otra cosa). **Entry call temporal**: `select call; or delay t …` (espera a lo sumo t).
- Servidor: `accept entry(formales) do … end;`.
- **Select (wait selectivo)**: `select when B1 => accept E1; … or when Bn => accept En; …` con alternativas `else`, `or delay` u `or terminate`. Atributo `E'count` = cantidad de llamados pendientes al entry.

### Qué le falta al rendezvous de ADA frente al conceptual ⭐⭐⭐

1. **No tiene expresiones de scheduling (`by e`)**: si varias alternativas están habilitadas, no se puede elegir con qué criterio atender (se atiende por orden de llegada dentro de cada entry, y entre entries es no determinístico).
2. **Las guardas `when B` no pueden referenciar los parámetros formales del entry**: se evalúan **antes** del accept, cuando todavía no llegaron los argumentos. En el conceptual, Bi y ei sí pueden usarlos.

Cómo se compensa en la práctica: un entry por tipo de pedido y `'count` para dar prioridades (`when Urgente'count = 0 => accept Normal`), o encolar los pedidos y que el servidor llame después al cliente.

---

## 10. Paradigmas de interacción entre procesos (Teoría 8) ⭐

Los 3 esquemas básicos son productor/consumidor, cliente/servidor y pares que interactúan; combinados dan estos paradigmas:

| Paradigma | En una línea |
| --- | --- |
| **Master/worker** | Implementación distribuida de la **bolsa de tareas**: un manager tiene las tareas y los workers le piden. Virtud: escalabilidad y balance de carga. Ej.: matrices ralas |
| **Heartbeat** | Iterativo: en cada paso cada proceso **manda** sus valores a los vecinos, **recibe** los de ellos y actualiza. Ej.: grillas, imágenes, autómatas celulares, topología de red |
| **Pipeline** | La información recorre una cadena de filtros. Abierto, circular o cerrado (con coordinador). Ej.: matrices por bloques |
| **Probe/echo** | Recorrer grafos o árboles: se manda un probe a todos los sucesores en paralelo y se espera el echo. Análogo concurrente de DFS; útil cuando no se conoce la cantidad de nodos (redes móviles) |
| **Broadcast** | Diseminar información a todos; `broadcast` no es atómico. Ej.: semáforos distribuidos con relojes lógicos |
| **Token passing** | Un mensaje especial (token) da permiso o recoge información global. Ej.: **exclusión mutua distribuida** (token ring: descentralizado y fair), detección de terminación |
| **Servidores replicados** | Varias instancias de un servidor, cada una con una instancia del recurso. Ej.: filósofos centralizado (1 mozo), distribuido (5 mozos, uno por tenedor) y descentralizado (un mozo por filósofo que habla con sus vecinos) |

### Heartbeat: lo que hay que saber escribir ⭐⭐

```text
process worker[i = 1 to numWorkers] {
  inicializaciones;
  while (no terminado) {
    send valores a los vecinos;
    receive valores de los vecinos;
    actualizar valores locales;
  }
}
```

- **Cantidad de rondas = diámetro de la red** (la distancia máxima entre dos nodos): después de r rondas, cada proceso conoce la información a distancia r.
  - Grilla n×n con **8 vecinos**: **n − 1** rondas.
  - Grilla n×n con **4 vecinos** (sin diagonales): **2(n − 1)** rondas.
  - Anillo de n: ⌊n/2⌋. Topología general: D (si no se conoce, hay que detectar terminación).
- **Topología de red**: si se conoce D, D rondas intercambiando la matriz `top` (con `or`). Si no, un nodo terminó cuando cada fila de `top` tiene algún true, y hace una ronda más para avisar; los vecinos que terminaron dejan de estar activos. Problemas: casi nunca se conoce D y hay muchos mensajes inútiles.

**09/11/2025: máximo en una grilla n×n con 4 vecinos** (código de Dobal, verificado):

```text
chan valores[1:n, 1:n](int);

process P[i: 1..n, j: 1..n] {
  int max = v, maxAux, vecinos = 0;

  # cuento vecinos: (di, dj) en {(-1,0), (0,-1), (0,1), (1,0)}
  for (di = -1 to 1)
    for (dj = -1 to 1 st (di != dj) and (di + dj != 0))
      if (1 <= i+di <= n) and (1 <= j+dj <= n) vecinos++;

  for (r = 1 to 2*(n-1)) {                  # diámetro con 4 vecinos
    for (di = -1 to 1)
      for (dj = -1 to 1 st (di != dj) and (di + dj != 0))
        if (1 <= i+di <= n) and (1 <= j+dj <= n)
          send valores[i+di, j+dj](max);
    for (k = 1 to vecinos) {
      receive valores[i, j](maxAux);
      if (maxAux > max) max = maxAux;
    }
  }
}
```

**03/08/2022: máximo y mínimo con 8 vecinos**: igual, pero la condición del `for dj` es `st (di != 0 or dj != 0)`, el canal lleva `(max, min)` y alcanzan **n − 1** rondas.

---

## 11. Pthreads (Teoría 9) ⭐

Biblioteca POSIX en C para multithreading en **memoria compartida** (crear, terminar e identificar threads, con atributos). El `main` tiene que esperar (`pthread_join`) a que terminen los threads.

### Exclusión mutua: mutex

- Variable `pthread_mutex_t` con dos estados, **locked** y **unlocked**; solo **un** thread puede tenerlo bloqueado (el lock es atómico). Todos se inicializan desbloqueados.
- `pthread_mutex_lock(&m); SC; pthread_mutex_unlock(&m);`. `pthread_mutex_trylock` no se bloquea: informa si pudo y evita tiempo ocioso.
- Tipos: **normal** (relock del mismo thread → deadlock), **recursive** (permite relock, lleva una cuenta) y **error check** (el relock devuelve error).
- Los locks son **puntos de serialización**: SC largas degradan la performance.

### Sincronización por condición: variables condición ⭐

- `pthread_cond_wait(&cv, &m)`, `pthread_cond_signal(&cv)`, `pthread_cond_broadcast(&cv)`. El thread espera **sin usar CPU** (no es busy waiting).
- Cada variable condición tiene asociado un **predicado** sobre variables compartidas y **siempre un mutex**.

**¿Por qué la sincronización por condición necesita la de exclusión mutua?** (pregunta de 2022) El predicado se evalúa sobre variables compartidas, así que **testear el predicado y dormirse tiene que ser atómico**. Si no lo fuera, entre el test y el `wait` otro thread podría cambiar el estado y hacer el `signal`; ese signal se pierde (no tiene efecto si nadie espera) y el thread queda dormido para siempre. Por eso `pthread_cond_wait` recibe el mutex: lo **libera atómicamente** al dormirse (si no, nadie podría modificar la condición) y lo **readquiere** al despertar. La semántica es **signal and continue**, así que el test va en un `while`.

### Semáforos y monitores con Pthreads

- `semaphore.h`: `sem_t s; sem_init(&s, alcance, inicial); sem_wait(&s)` (= P) y `sem_post(&s)` (= V). Alcance 0: entre threads de un proceso; ≠ 0: entre procesos.
- **No hay monitores**, pero se simulan: un **mutex por monitor** (lock al empezar cada procedure, unlock al terminar) para la EM implícita, y **variables condición** de Pthreads para la sincronización.

---

## 12. Librerías de pasaje de mensajes y MPI (Teoría 9) ⭐

### Los 4 tipos de `send` ⭐

Semántica que se exige: el receptor tiene que recibir **el valor que tenía el dato al hacer el send**, aunque el emisor lo modifique después.

| | Sin buffering | Con buffering |
| --- | --- | --- |
| **Bloqueante** (no retorna hasta que el dato está seguro) | El emisor espera a que el receptor llegue al receive y se transfiere (**handshake**). Ociosidad | El dato se copia a un buffer y el send retorna; el receptor lo toma de ahí. Overhead de manejo de buffer |
| **No bloqueante** (retorna enseguida; hay que chequear después con Test/Wait) | Retorna sin copiar; el programador no debe tocar el dato hasta que termine | Retorna enseguida y la copia al buffer se hace en paralelo |

- **PMS ↔ bloqueante sin buffering** (`MPI_Ssend`): el emisor espera al receptor.
- **PMA ↔ bloqueante con buffering** (`MPI_Bsend`): el send vuelve apenas el mensaje queda en el buffer (el canal), sin esperar al receptor, y la semántica está garantizada. Si en el examen respondés que PMA es "con buffering" o "no bloqueante con buffering", **justificá**: en PMA "no bloquea" significa que no espera al receptor, pero el valor enviado está asegurado, que es lo que en la taxonomía de las librerías se llama bloqueante con buffer. 🔧 Dobal lo responde de forma ambigua.
- Los **no bloqueantes** (`MPI_Isend`) dejan en manos del programador asegurar la semántica; permiten **solapar cómputo y comunicación**.

### MPI

- Estándar (C/Fortran), modelo **SPMD**, más de 125 rutinas, todas con prefijo `MPI_`. Con 6 alcanza: `MPI_Init`, `MPI_Finalize`, `MPI_Comm_size`, `MPI_Comm_rank`, `MPI_Send`, `MPI_Recv`.
- **Comunicador**: dominio de comunicación (`MPI_COMM_WORLD` incluye a todos). El **rank** es el id del proceso en ese comunicador.
- Punto a punto: `MPI_Send`/`Ssend`/`Bsend`, `MPI_Isend`; `MPI_Recv` (comodines `MPI_ANY_SOURCE`, `MPI_ANY_TAG`) e `MPI_Irecv`; `MPI_Test`, `MPI_Wait`; `MPI_Probe`/`Iprobe` para ver un mensaje antes de recibirlo.
- Intercambio entre 2 procesos: si los dos hacen send y después receive, hay **deadlock si el send actúa como Ssend** → uno hace send-recv y el otro recv-send.
- **Colectivas** (todos los del comunicador las llaman): `MPI_Barrier`, `MPI_Bcast`, `MPI_Scatter(v)`, `MPI_Gather(v)`, `MPI_Reduce`.
- Recomendaciones: maximizar la localidad, minimizar el volumen y la cantidad de comunicaciones, solapar cómputo y comunicación, preferir comunicaciones asincrónicas y colectivas.

---

## 13. Programación paralela y métricas (Teoría 10) ⭐⭐⭐

> El PDF de la Teoría 10 **no está en el repo**: bajalo de IDEAS y chequeá que las definiciones coincidan. Esto sale del cap. 5 de Grama y de cómo resolvieron los exámenes.

### Definiciones

- **Tiempo secuencial Ts**: el del **mejor algoritmo secuencial** en **el procesador más rápido**.
- **Tiempo paralelo Tp**: desde que arranca el primero hasta que **termina el último** → es el máximo entre los procesadores.
- **Speedup**: **S = Ts / Tp**. En general 0 < S ≤ p; S = p es lineal (perfecto). Excepcionalmente S > p (**superlineal**), por efectos de cache o por búsquedas exploratorias.
- **Eficiencia**: **E = S / p**, rango (0, 1]. Mide qué fracción del tiempo los procesadores hacen trabajo útil.
- **Con procesadores distintos**: **E = S / S_óptimo**, donde **S_óptimo = suma de las potencias relativas al más rápido** (el más rápido vale 1; uno que tarda el doble vale 0,5).
- **Costo** = p · Tp. **Overhead** total = p · Tp − Ts. Fuentes de overhead: **comunicación**, **ociosidad** (desbalance de carga, esperas en sincronización) y **cómputo extra**.
- **Ley de Amdahl**: si una fracción f del programa es inherentemente secuencial, **S ≤ 1 / (f + (1 − f)/p)**, y con infinitos procesadores **S ≤ 1/f**. Ejemplo: con 20% secuencial, nunca más de 5x; con p = 4, S ≤ 1/(0,2 + 0,2) = 2,5.
- **Gustafson**: si el tamaño del problema **crece con p**, la parte paralela crece y el speedup escalado puede acercarse a lineal.
- **Escalabilidad**: capacidad de **mantener la eficiencia** al aumentar los procesadores (agrandando el problema).
- **Balance de carga**: repartir el trabajo para que todos terminen a la vez; estático (se decide antes) o dinámico (bolsa de tareas).

### Receta para los ejercicios ⭐

1. **Contar operaciones** solo dentro del `for` que indica la nota, para P = 1 y para **cada** procesador con su porción (n/P filas).
2. **Ts** = operaciones totales × tiempos del procesador **más rápido**.
3. **Tp** = **máximo** entre los procesadores (operaciones de su porción × sus tiempos).
4. **S = Ts / Tp**; **S_óptimo = Σ potencias relativas**; **E = S / S_óptimo**.
5. **Mejora**: repartir **proporcional a la potencia** → `filas_i = n · pot_i / Σ pot`. Todos terminan a la vez, Tp baja y E = 100%. Escribir el código con un arreglo `filas[]` (o `desde`/`hasta` por proceso).

### 09/11/2025 (resuelto acá, Dobal no lo hizo)

`n = 1000`, `P = 5`, el worker `id` procesa las filas `id·(n/P)` a `(id+1)·(n/P) − 1` y llama a `ProcesarDato(i, j, datos[i])` para cada columna. Tiempo de `ProcesarDato`: **2 min** en P0 y P1, **1 min** en P2, **4 min** en P3 y P4.

**a) Tiempos.**
- Secuencial: n·n = 1.000.000 llamadas en el más rápido (P2): **Ts = 1.000.000 min**.
- Paralelo: cada uno tiene 200 filas = 200.000 llamadas. P0 y P1: 400.000 min; P2: 200.000; P3 y P4: 800.000. **Tp = 800.000 min** (P3 y P4).

**b) Speedup y eficiencia.**
- S = 1.000.000 / 800.000 = **1,25**.
- Potencias relativas a P2: P0 = P1 = 0,5; P2 = 1; P3 = P4 = 0,25 → **S_óptimo = 2,5**.
- E = 1,25 / 2,5 = **0,5 (50%)**.

**c) Mejora.** 1000 filas / 2,5 unidades = 400 filas por unidad de potencia → P2: 400, P0 y P1: 200 cada uno, P3 y P4: 100 cada uno (suman 1000). Ahora todos tardan 400.000 min: P2 = 400·1000·1, P0 = 200·1000·2, P3 = 100·1000·4. **Tp = 400.000**, S = 2,5 = S_óptimo, **E = 100%**.

```text
int filas[0:4] = (200, 200, 400, 100, 100);

process worker[id: 0..P-1] {
  int desde = 0;
  for (k = 0 to id-1) desde = desde + filas[k];
  int hasta = desde + filas[id];
  for (int i = desde; i < hasta; i++)
    for (int j = 0; j < n; j++)
      ProcesarDato(i, j, datos[i]);
}
```

### 16/12/2024 (de Dobal, verificado)

`n = 1000`, P = 10, en el `for y` hay 2 asignaciones, 1 suma y 1 producto. P1–P4: tiempos 2/4/8; P5–P8: 4/8/16 (mitad de potentes); P9–P10: 1/2/4 (el doble).

- Secuencial: 2.000.000 asignaciones, 1.000.000 sumas, 1.000.000 productos. Por procesador con P = 10: 200.000, 100.000, 100.000.
- Ts (en P9) = 2.000.000 + 2.000.000 + 4.000.000 = **8.000.000**. Tp = max(1.600.000; 3.200.000; 800.000) = **3.200.000**.
- S = **2,5**; potencias relativas a P9: P1–P4 = 0,5, P5–P8 = 0,25, P9–P10 = 1 → S_óptimo = 2 + 1 + 2 = **5**; E = **50%**.
- Mejora: 100 filas por unidad de potencia → P1–P4: 100, P5–P8: 50, P9–P10: 200. Todos tardan 1.600.000 → S = 5, **E = 100%**.

### 03/08/2022 (de Dobal, con una corrección)

Producto de matrices 640×640, P = 8; en el `for Z` hay 1 asignación, 1 suma y 1 producto. P1–P2: 2/4/8; P3–P6: 4/8/16; P7–P8: 1/2/4.

- Secuencial: 640³ = 262.144.000 de cada operación. Con P = 8, cada uno: 80 · 640² = 32.768.000.
- Ts (en P7) = 7 · 262.144.000 = **1.835.008.000**. Tp = 28 · 32.768.000 = **917.504.000** (los lentos).
- S = **2**; potencias relativas a P7: P1–P2 = 0,5, P3–P6 = 0,25, P7–P8 = 1 → S_óptimo = 1 + 1 + 2 = **4**; E = **50%**.
- Mejora: filas = (80, 80, 40, 40, 40, 40, 160, 160) → Tp = 458.752.000, S = 4, **E = 100%**.
- 🔧 En el código de Dobal, `ultima = primera + (n/P) - 1` tiene que ser `ultima = primera + filas[w] - 1`; si no, todos siguen haciendo 80 filas.

---

## 14. Hoja de último minuto

- **Concurrencia** = software, procesos + comunicación + sincronización. **Paralelismo** = varios procesadores para bajar el tiempo.
- **Sincronización** = información sobre otro proceso para coordinar: **EM** y **condición**.
- **4 propiedades**: EM (seguridad); sin deadlock, sin demora innecesaria, eventual entrada (vida). Rompen: chequear y asignar en dos pasos / avisar antes de chequear / orden fijo / siempre empezar desde 0.
- **ASV**: a lo sumo una referencia crítica, y si la hay, x no la lee nadie más.
- **await**: `<S>` incondicional, `<await B>` condición, `<await B S>` las dos.
- **Fairness**: incondicional / débil (guarda true y se queda true) / fuerte (true infinitas veces).
- **Semáforo binario**: `V(b): <await (b < 1) b = b + 1>`.
- **S&C** (la materia): el que señala sigue, el despertado compite → `while`. **S&W**: el que señala sale a competir, el despertado entra directo → `if`.
- **PMA**: send no bloquea. **PMS**: send bloquea, link, 1 mensaje, **menos memoria**, más deadlock, menos concurrencia.
- **RPC y Rendezvous**: canal bidireccional, el llamador espera **hasta que vuelve la respuesta**. RPC = proceso nuevo y sincronización aparte; Rendezvous = proceso existente con `in`/`accept`, de a uno.
- **ADA no tiene**: `by` (scheduling) ni guardas que usen los parámetros del entry.
- **Heartbeat**: send a vecinos, receive de vecinos, actualizar; rondas = diámetro (8 vecinos: n − 1; 4 vecinos: 2(n − 1)).
- **Pthreads**: mutex para EM; cond + mutex porque testear y dormirse debe ser atómico (si no, se pierde el signal).
- **Send**: bloqueante/no bloqueante × con/sin buffer. PMS = bloqueante sin buffer (Ssend); PMA = con buffer (Bsend).
- **Métricas**: S = Ts/Tp (Ts en el más rápido, Tp = el que más tarda); E = S/S_óptimo; S_óptimo = Σ potencias relativas al más rápido; mejora = repartir proporcional a la potencia → E = 100%. Amdahl: S ≤ 1/f.
