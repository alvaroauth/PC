# Patrones de solución — Semáforos

Patrones que se repiten en los parciales de Memoria Compartida (MC) y en la Práctica 2, ordenados **de más a menos frecuente, con mucho más peso para lo que se tomó en 2024–2026**. Todos los ejercicios de la Explicación Práctica 2 (y de su apunte) están en algún patrón, con sus variantes.

Fuentes: parciales y recuperatorios de MC 2020–2026 (soluciones oficiales de la cátedra 2024, 2025 y 2026 + resoluciones de [MatiasGuaymas/PC](https://github.com/MatiasGuaymas/PC) y [fededobal/pc](https://github.com/fededobal/pc)), Práctica 2, Práctica de repaso MC y Explicación Práctica 2.

---

## Reglas de semáforos que usan todos los patrones

```c
sem mutex = 1;                 // siempre se inicializan al declararlos ("sem s;" está mal)
sem espera[N] = ([N] 0);       // arreglo de semáforos
P(s);                          // <await (s > 0) s = s - 1;>
V(s);                          // <s = s + 1;>
```

- **No se puede consultar ni asignar el valor de un semáforo**: solo `P` y `V`.
- **Hay variables compartidas** (a diferencia de pasaje de mensajes): colas, contadores y vectores globales, protegidos con un `mutex`.
- **Nada de busy waiting**: si un proceso tiene que esperar, se duerme en un `P`.
- El tiempo se modela con `delay(...)`.

Un semáforo se usa de una de estas tres formas, según el valor inicial:

| Inicializado en | Uso                                                       | Ejemplos                                             |
| --------------- | --------------------------------------------------------- | ---------------------------------------------------- |
| 1               | **Exclusión mutua** (`mutex`)                             | proteger un contador o una cola                      |
| 0               | **Señalización de eventos**: uno espera (`P`) a que otro avise (`V`) | barrera, avisarle al servidor, semáforo privado |
| K               | **Contador de recursos**                                  | K detectores, pedidos pendientes, lugares de un buffer |

---

## Resumen de frecuencia

| #   | Patrón                                                                           | 2024–2026     | Total en parciales       | Últimas apariciones                                                           |
| --- | -------------------------------------------------------------------------------- | ------------- | ------------------------ | ----------------------------------------------------------------------------- |
| 1   | Workers colaborativos (bolsa de tareas o vector repartido) + "el último informa" | 7             | ~10                      | 05/10/2026 T1, 06/10/2025 (los 2 temas), 14/05/2025 (los 3 temas), 25/11/2024 |
| 2   | Cliente–servidor con cola compartida (contador de pedidos + semáforos privados)  | 5             | ~10                      | 06/05/2026, 06/10/2025 (los 2 temas), 07/10/2024, 26/06/2024                  |
| 3   | Recurso de a uno por orden de llegada sin coordinador (passing the baton)        | 5             | ~8                       | 05/10/2026 T2, 14/05/2025 (los 3 temas), 09/12/2024                           |
| 4   | Barrera                                                                          | 2 (combinada) | ~6                       | 06/05/2026, 05/10/2026 T1 (al final), 13/12/2022, 2021, 2020                  |
| 5   | Un proceso que habilita de a uno (la abuela)                                     | 0             | 1 + Explicación          | 25/11/2021                                                                    |
| 6   | Productor / consumidor con buffer limitado                                       | 0             | 1 + Práctica 2 ej. 5 y 9 | 2022                                                                          |

**Tendencia 2024–2026:** en todas las fechas el ejercicio de semáforos fue uno de los tres primeros patrones. Desde 2025 cada tema trae **workers colaborativos** ("W workers trabajan colaborativamente…", con una cola o un vector) junto con **de a uno por orden de llegada con "sólo los procesos X"** (passing the baton) o con un **cliente–servidor de un solo servidor**. La novedad de 2026 fue la **prioridad por antigüedad** en el passing the baton (cola ordenada). La barrera casi nunca sale sola: aparece al principio ("cuando llegaron todos") o al final ("todos imprimen").

---

## 0. Base: sección crítica mínima (Explicación ej. 1)

Hay C chicos y una bolsa de caramelos; sacan de a uno y cuentan cuántos se tomaron. La Explicación muestra tres versiones:

```c
int cant = 0;
sem mutex = 1;

Process Chico[id: 0..C-1] {
    while (true) {
        P(mutex);
        // tomar caramelo
        cant = cant + 1;
        V(mutex);
        // comer caramelo                 ← afuera: varios comen a la vez
    }
}
```

1. **Sin `mutex`**: hay interferencia en `cant = cant + 1`.
2. **`mutex` solo en el `cant++`**: dos chicos pueden **tomar** el caramelo a la vez, porque "tomar" quedó afuera.
3. **`mutex` hasta después de comer**: es correcto, pero **no maximiza la concurrencia**.

**Regla:** en la sección crítica va **solo** lo que usa el recurso compartido. Lo largo (comer, procesar, usar) va afuera.

---

## 1. Workers colaborativos (bolsa de tareas o vector repartido)

**Cuándo:** "W workers trabajan **colaborativamente** procesando de a uno por vez", "una cola / lista / estructura con X elementos ya cargada", "un vector de 1.000.000 de números", "al finalizar, el último worker informa" o "todos deben imprimir el resultado".

**Ejemplos:** Paquetes de red por protocolo (05/10/2026 T1), Datasets meteorológicos e Imágenes médicas (06/10/2025), Vector de 1.000.000: promedio, letras F y C, suma (14/05/2025 T1, T2 y T3), CUITs por dígito verificador (25/11/2024), Transacciones (04/12/2023 y Práctica de repaso ej. 2), Fábrica de muebles (13/12/2022), Práctica 2 ej. 2 y 8, Explicación ej. 2.

### Variante A: bolsa de tareas (cola compartida)

Cada worker saca el siguiente elemento cuando termina el anterior. Es la solución oficial de 2024, 2025 y 2026.

```c
Queue tareas;                        // ya cargada
sem mutexCola = 1;
sem mutexCont[10] = ([10] 1);        // un mutex por posición del contador
sem mutexFin = 1;
int contador[10] = ([10] 0);
int terminaron = 0;

Process Worker[id: 0..W-1] {
    Tarea t; int r;
    P(mutexCola);
    while (not empty(tareas)) {
        pop(tareas, t);
        V(mutexCola);
        r = Procesar(t);             // afuera de toda SC
        P(mutexCont[r]);
        contador[r]++;
        V(mutexCont[r]);
        P(mutexCola);                // vuelve a entrar antes de chequear el while
    }
    V(mutexCola);                    // sale del while con el mutex tomado: liberarlo
    P(mutexFin);
    terminaron++;
    if (terminaron == W) informar(contador);      // el último informa
    V(mutexFin);
}
```

**Claves:**
- <mark style="background: #FF5582A6;">El `empty` y el `pop` van en la misma SC. Si se chequea afuera, dos workers ven "queda uno" y los dos sacan (Explicación ej. 2).</mark>
- Se sale del `while` **con el mutex tomado**, así que hace falta el `V(mutexCola)` de después. Si falta, los demás se bloquean para siempre (Explicación ej. 2).
- **Un mutex por posición** (`mutexCont[r]`): dos workers que suman en posiciones distintas no se esperan. También vale contar en un vector local y sumar todo al final (lo aclara la solución oficial 2026).
- Si cada resultado va a una cola distinta ("tropicales" y "no tropicales"), cada cola tiene **su propio** mutex (06/10/2025).
- "**Qué worker procesó más**": cada uno suma en `porWorker[id]`, que es su posición propia y no necesita mutex (05/10/2026).

**Con un contador en vez de una cola** (los caramelos limitados de la Explicación ej. 2, las piezas de la Práctica 2 ej. 8):

```c
P(mutex);
while (cant < N) {
    cant = cant + 1;          // "tomo" la tarea número cant
    V(mutex);
    // hacer la tarea
    P(mutex);
}
V(mutex);
```

### Variante B: vector repartido por id

Cuando el enunciado da un vector y la cantidad de workers, cada uno recorre **su parte** según el id (14/05/2025).

```c
int A[1000000];
int total = 0, terminaron = 0;
sem mutex = 1, barrera = 0;

Process Worker[id: 0..9] {
    int i, suma = 0;
    int tam = 1000000 / 10;
    for i = id * tam to (id + 1) * tam - 1
        suma = suma + A[i];                 // trabajo local, sin SC
    P(mutex);
    total = total + suma;                   // una sola SC por worker
    terminaron++;
    if (terminaron == 10)
        for i = 1 to 10 V(barrera);
    V(mutex);
    P(barrera);
    print(total / 1000000);                 // "todos deben imprimir el resultado"
}
```

### ¿Quién informa al final?

| El enunciado dice                       | Solución                                                                         |
| --------------------------------------- | -------------------------------------------------------------------------------- |
| "el último en terminar informa"         | contador con mutex e `if (terminaron == W) informar`, **sin barrera**            |
| "todos deben imprimir el resultado"     | **barrera**: el último hace W veces `V(barrera)` y todos hacen `P(barrera)` (patrón 4) |
| "uno de los workers informa"            | cualquiera de las dos; la oficial 2026 usa la barrera                            |

---

## 2. Cliente–servidor con cola compartida

**Cuándo:** "N clientes envían pedidos y **esperan el resultado**", "un empleado / técnico / impresora / servidor los atiende **por orden de llegada**". Hay un proceso que hace el trabajo.

**Ejemplos:** Impresora 3D y Servicio técnico de celulares (06/10/2025), Planta verificadora con 1 empleado (26/06/2024), Venta de entradas con C cajeros y un Timer (07/10/2024), Comisario que revisa los 22 autos (06/05/2026), Controladores de temperatura con 2 centrales (03/05/2023 y 2022), Presidente de mesa (25/11/2021), Explicación ej. 4 y 5.

**Idea:** tres piezas. Una **cola compartida** con su mutex mantiene el orden. Un **contador de pedidos** (`pedidos = 0`) hace dormir al servidor si no hay nada. Un **semáforo privado por cliente** (`espera[N]`) y un **vector de resultados** le avisan a cada cliente que su respuesta está lista.

```c
Queue C;
sem mutex = 1, pedidos = 0, espera[N] = ([N] 0);
Resultado resultados[N];

Process Cliente[id: 0..N-1] {
    Pedido p = generarPedido();
    P(mutex);
    push(C, (id, p));
    V(mutex);
    V(pedidos);                      // avisa que hay un pedido más
    P(espera[id]);                   // espera SU resultado
    usar(resultados[id]);
}

Process Servidor {
    int aux; Pedido p;
    for i = 1 to N {                 // "todos deben terminar": cada cliente pide 1 vez
        P(pedidos);                  // duerme si no hay pedidos
        P(mutex);
        pop(C, (aux, p));
        V(mutex);
        resultados[aux] = Resolver(p);       // afuera del mutex
        V(espera[aux]);
    }
}
```

**Claves (la Explicación ej. 4 lo arma paso a paso):**
- `pop` sin saber si hay algo → error.
- `if (not empty(C)) pop` → si está vacía, el servidor da vueltas: **busy waiting**.
- **Solución:** `P(pedidos)`, un contador de recursos que el cliente incrementa **después** del `push`.
- El resultado se deja en `resultados[id]` y se avisa con el **privado** `espera[id]`. Con un solo semáforo `espera` se despertaría cualquier cliente.

### Variante: varios servidores

El **mismo código** con `Process Servidor[s: 0..S-1]` (las 2 centrales de 03/05/2023, los C cajeros de 07/10/2024). `pedidos` cuenta para todos, y cada pedido lo saca un solo servidor porque el `pop` está protegido.

### Variante: el servidor espera a que el cliente se vaya (26/06/2024)

"Le entrega el comprobante y espera que el vehículo abandone el puesto" → un semáforo más para sincronizar el final:

```c
// Servidor                                   // Cliente
resultados[aux] = Verificar(aux);             P(espera[id]);
V(espera[aux]);                               tomar(resultados[id]);
P(seFue);                                     V(seFue);
```

### Variante: arrancan recién con un aviso (Timer, 07/10/2024)

```c
sem inicio = 0;
Process Timer { delay(hasta la hora); for i = 1 to C V(inicio); }
Process Cajero[id: 0..C-1] { P(inicio); while (true) { P(pedidos); ... } }
```

### Variante: dos servidores que se turnan con un reloj (Explicación ej. 5, apunte)

"Trabaja uno por vez y cada 5 horas cambian; si está atendiendo, termina el pedido y después cambian". Los clientes no cambian. El truco es que el servidor espera **dos eventos distintos en un mismo semáforo**: un pedido nuevo o el fin del tiempo. Por eso el reloj también hace `V(pedidos)`.

```c
sem inicio = 0, turno[2] = (1, 0);       // empieza trabajando el servidor 0
bool finTiempo = false;

Process Servidor[id: 0..1] {
    bool ok; int aux; Pedido p;
    while (true) {
        P(turno[id]);                    // espera su turno
        finTiempo = false;
        V(inicio);                       // arranca el reloj
        ok = true;
        while (ok) {
            P(pedidos);                  // un pedido... o el aviso del reloj
            if (finTiempo) { ok = false; V(turno[1 - id]); }
            else {
                P(mutex); pop(C, (aux, p)); V(mutex);
                resultados[aux] = Resolver(p);
                V(espera[aux]);
            }
        }
    }
}

Process Reloj {
    while (true) { P(inicio); delay(5 horas); finTiempo = true; V(pedidos); }
}
```

### Variante: un coordinador asigna el puesto con menos gente (11/10/2022, Práctica 2 ej. 12)

Un recepcionista recibe a cada cliente igual que el servidor de arriba. Lleva un contador por puesto, elige el mínimo y le devuelve el número por `resultados[id]`. Después, cada puesto es un cliente–servidor propio, con su cola, su `pedidos[p]` y su mutex.

---

## 3. Recurso de a uno por orden de llegada sin coordinador (passing the baton)

**Cuándo:** "N personas deben usar X **de a una a la vez y por orden de llegada**" y "**sólo se pueden usar los procesos** que representen a…". No hay proceso servidor: los mismos procesos se pasan el turno.

**Ejemplos:** Sala de ensayo con prioridad por antigüedad (05/10/2026 T2), Camiones en la acopiadora, Barcos areneros y Pirosecuenciador (14/05/2025), Máquina de anteojos 3D con repositor (09/12/2024), Máquina de latas con repositor (18/12/2023 y Práctica de repaso ej. 3), Terminal SUBE con 1 y con T terminales (10/10/2023 y Práctica de repaso ej. 1), Práctica 2 ej. 1 y 6, Explicación ej. 6.

```c
Queue C;
sem mutex = 1, espera[N] = ([N] 0);
bool libre = true;

Process Persona[id: 0..N-1] {
    int aux;
    P(mutex);                                  // ── pedir ──
    if (libre) { libre = false; V(mutex); }
    else { push(C, id); V(mutex); P(espera[id]); }

    UsarRecurso();                             // afuera de la SC

    P(mutex);                                  // ── liberar ──
    if (empty(C)) libre = true;
    else { pop(C, aux); V(espera[aux]); }      // le pasa el turno, NO pone libre = true
    V(mutex);
}
```

**Claves (la Explicación ej. 6 lo arma paso a paso):**
- **Cola vacía no significa recurso libre**: significa que nadie espera. Por eso hace falta `libre`.
- `libre` y la cola están relacionadas, así que van protegidas por **el mismo** mutex.
- <mark style="background: #FF5582A6;">`V(mutex)` antes de `P(espera[id])`. Si te dormís con el mutex tomado, nadie puede liberar y se bloquean todos.</mark>
- **Al liberar, si hay alguien esperando, se le pasa el turno directamente** sin marcar `libre = true`. Si no, otro que llega podría "robarlo".
- Semáforo **privado** por proceso para despertar justo al primero de la cola.

### Variante: con prioridad (05/10/2026 T2)

Igual, pero `pushOrdenado(C, (id, antiguedad))` y el `pop` saca al de mayor prioridad. La oficial muestra una segunda alternativa que deja `libre = true` al salir y, si hay alguien, no hace `V(mutex)`: el despertado hereda el mutex y vuelve a poner `libre = false`.

### Variante: con repositor (09/12/2024, 18/12/2023)

Como solo una persona usa la máquina a la vez, `cant` no necesita otro mutex. Mientras se repone, la persona no tiene el `mutex`, así que **los demás pueden seguir encolándose** (lo pide la nota del enunciado).

```c
sem reponer = 0, repuesto = 0;
int cant = A;

// en la Persona, en el lugar de UsarRecurso():
if (cant == 0) { V(reponer); P(repuesto); }
cant--;                                   // saca un par de anteojos / una lata

Process Repositor {
    while (true) { P(reponer); cant = A; V(repuesto); }
}
```

### Variante: T recursos por orden de llegada (10/10/2023 b)

Una cola de recursos libres. El que libera se lo pasa al primero que espera y le dice **cuál** es.

```c
Queue libres = (0..T-1), C;
sem mutex = 1, espera[P] = ([P] 0);
int asignado[P];

Process Persona[id: 0..P-1] {
    int t, aux;
    P(mutex);
    if (not empty(libres)) { pop(libres, t); V(mutex); }
    else { push(C, id); V(mutex); P(espera[id]); t = asignado[id]; }
    UsarTerminal(t);
    P(mutex);
    if (empty(C)) push(libres, t);
    else { pop(C, aux); asignado[aux] = t; V(espera[aux]); }
    V(mutex);
}
```

### Variante: K recursos sin importar el orden (Práctica 2 ej. 1c, 3 y 4)

Alcanza con un **contador de recursos**: `sem libres = K;` → `P(libres); usar; V(libres);`. Si los recursos están en una cola (5 instancias, Práctica 2 ej. 3), el `pop` y el `push` llevan además un mutex.

### Variante: orden por ID (Práctica 2 ej. 6c)

"La persona X no puede usarla hasta que terminó la X−1":

```c
sem turno[N] = (1, 0, 0, ..., 0);
P(turno[id]);  Imprimir(doc);  if (id < N - 1) V(turno[id + 1]);
```

**Sin orden** (Práctica 2 ej. 6a): solo `P(mutex); usar; V(mutex);`.

---

## 4. Barrera

**Cuándo:** "cuando **todos** han llegado…", "espera a que estén los N", "se forman grupos de 5 por orden de llegada", "al terminar, todos imprimen".

**Ejemplos:** 22 autos esperan antes de largar (06/05/2026), Barrera final de los workers (05/10/2026 T1, 14/05/2025), Fábrica de muebles en grupos de 5 (13/12/2022), Examen nodocente con 4 concursos (2021), 30 empleados en 3 grupos (24/06/2020), Práctica 2 ej. 7 y 8, Explicación ej. 1 modificado y ej. 3.

### Sin coordinador (Explicación ej. 1 modificado)

```c
int llegaron = 0;
sem mutex = 1, barrera = 0;

Process Chico[id: 0..C-1] {
    P(mutex);
    llegaron++;
    if (llegaron == C)
        for i = 1 to C V(barrera);         // un V por cada proceso que se demora
    V(mutex);                              // liberar ANTES de demorarse
    P(barrera);
    // ... todos siguen juntos
}
```

### Con un proceso que espera a todos (Explicación ej. 3, 06/05/2026)

Si ya existe otro proceso (la abuela, el comisario, el coordinador), cada uno le avisa con un `V` y ese proceso hace **tantos `P` como procesos haya**. No hace falta contador ni mutex.

```c
sem aviso = 0, largar = 0;
Process Auto[id: 0..21] { V(aviso); P(largar); ... }
Process Comisario { for i = 1 to 22 P(aviso); for i = 1 to 22 V(largar); ... }
```

### Por grupos

**Grupo según el orden de llegada** (13/12/2022: "los 5 primeros forman el grupo 1…"): el número de grupo se calcula dentro del mutex.

```c
int cant = 0, enGrupo[10] = ([10] 0);
sem mutex = 1, barrera[10] = ([10] 0);

Process Empleado[id: 0..49] {
    int g;
    P(mutex);
    g = cant / 5;
    cant++;
    enGrupo[g]++;
    if (enGrupo[g] == 5) for i = 1 to 5 V(barrera[g]);
    V(mutex);
    P(barrera[g]);
    // trabaja con su grupo
}
```

**Grupo conocido de antemano** (el concurso o equipo de cada uno): un mutex, un contador y una barrera **por grupo**, así los grupos no se esperan entre sí.

---

## 5. Un proceso que habilita de a uno (la abuela, Explicación ej. 3)

**Cuándo:** "un proceso **elige / habilita** a quién le toca": la abuela que deja pasar a un chico al azar, el presidente de mesa que habilita a pasar al cuarto oscuro (25/11/2021), el coordinador que le indica a cada persona que es su turno (Práctica 2 ej. 6d y 6e).

```c
bool seguir = true;
sem aviso = 0, listo = 0, espera_chico[C] = ([C] 0);

Process Chico[id: 0..C-1] {
    V(aviso);                            // barrera con la abuela: "llegué"
    P(espera_chico[id]);
    while (seguir) {
        // tomar caramelo
        V(listo);                        // "ya tomé, podés llamar a otro"
        // comer caramelo
        P(espera_chico[id]);
    }
}

Process Abuela {
    int i, aux;
    for i = 1 to C P(aviso);             // espera a que lleguen todos
    for i = 1 to N {
        aux = rand mod C;
        V(espera_chico[aux]);            // despierta a ESE chico
        P(listo);                        // espera a que termine de tomar
    }
    seguir = false;
    for aux = 0 to C-1 V(espera_chico[aux]);   // los despierta para que vean seguir = false
}
```

**Claves (la Explicación las va descubriendo):**
- Para despertar a uno en particular: **semáforos privados**.
- Sin `listo`, la abuela puede despertar a otro chico cuando el anterior todavía no tomó: hay que **sincronizar el inicio y el fin** de cada turno.
- Los que están dormidos no ven `seguir = false`: hay que **despertarlos a todos** al final.

**Por orden de llegada** (Práctica 2 ej. 6d, presidente de mesa): las personas hacen `push(C, id)` con mutex y `V(hayGente)`. El coordinador hace `P(hayGente)`, `pop`, `V(turno[id])` y `P(termino)`, y la persona, cuando termina de usar el recurso, hace `V(termino)`. Es el cliente–servidor del patrón 2, pero el servidor no hace el trabajo: solo da el paso.

---

## 6. Productor / consumidor con buffer limitado

**Cuándo:** "unos **dejan** cosas en un depósito / bandeja / contenedores con capacidad P y otros las **sacan**".

**Ejemplos:** Restorán con C cocineros, M mozos y una bandeja de P platos (2022), Práctica 2 ej. 5 (preparadores y entregadores) y ej. 9 (marcos y vidrios con dos depósitos).

```c
Plato buf[P];
int libre = 0, ocupado = 0;
sem vacio = P, lleno = 0;                 // contadores de recursos
sem mutexD = 1, mutexR = 1;               // uno para depositar y otro para retirar

Process Cocinero[i: 0..C-1] {
    while (true) {
        Plato pl = cocinar();
        P(vacio);                         // espera un lugar libre
        P(mutexD); buf[libre] = pl; libre = (libre + 1) mod P; V(mutexD);
        V(lleno);                         // avisa que hay un plato más
    }
}

Process Mozo[i: 0..M-1] {
    while (true) {
        P(lleno);
        P(mutexR); Plato pl = buf[ocupado]; ocupado = (ocupado + 1) mod P; V(mutexR);
        V(vacio);
        repartir(pl);
    }
}
```

- Con **un solo** productor no hace falta `mutexD`, y con un solo consumidor no hace falta `mutexR` (Práctica 2 ej. 5a).
- Con dos depósitos (Práctica 2 ej. 9), cada uno tiene su `vacio`, su `lleno` y sus mutex. El armador toma **en orden**: primero un marco y después un vidrio.

---

## Checklist para el parcial

1. **Todos los semáforos declarados e inicializados.** Nunca se lee ni se asigna su valor.
2. **Sin busy waiting**: nada de `while (empty(C))` ni `if (not empty) ... else` dando vueltas. Si hay que esperar, se espera en un `P`.
3. **SC mínima**: procesar, usar, comer y resolver van **afuera** del mutex.
4. **Chequear y modificar la condición en la misma SC** (`empty` + `pop`, `cant < N` + `cant++`).
5. **`V(mutex)` antes de dormirse** en otro semáforo.
6. **Despertar a uno en particular** → semáforos privados `espera[N]`.
7. **Un `V` por cada proceso demorado** (barrera: `for i = 1 to N V(barrera)`).
8. **Passing the baton:** "cola vacía" no es "recurso libre". Al pasar el turno no se pone `libre = true`.
9. **"Sólo se pueden usar los procesos X"** → passing the baton o barrera sin coordinador. **"Hay un empleado / servidor"** → cliente–servidor con `pedidos` y privados.
10. **"Todos los procesos deben terminar"** → el servidor usa `for` con la cantidad exacta, y hay que despertar a los que esperan un aviso de fin (`seguir = false` + un `V` a cada uno).
11. **Maximizar la concurrencia** → un mutex por cola o por posición del contador, no uno solo para todo.
