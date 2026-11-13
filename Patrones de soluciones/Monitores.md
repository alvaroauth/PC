# Patrones de solución — Monitores

Patrones que se repiten en los parciales de Memoria Compartida (MC) y en la Práctica 3, ordenados **de más a menos frecuente, con mucho más peso para lo que se tomó en 2024–2026**. Todos los ejercicios de la Explicación Práctica 3 (y de su apunte) están en algún patrón, con sus variantes.

Fuentes: parciales y recuperatorios de MC 2020–2026 (soluciones oficiales de la cátedra 2024, 2025 y 2026 + resoluciones de [MatiasGuaymas/PC](https://github.com/MatiasGuaymas/PC) y [fededobal/pc](https://github.com/fededobal/pc)), Práctica 3, Práctica de repaso MC y Explicación Práctica 3.

---

## Reglas de monitores que usan todos los patrones

```c
Monitor Nombre {
    bool libre = true;                 // variables permanentes (solo se usan adentro)
    cond cola;                         // variables condición
    Procedure Pedir(id: in int; res: out text) { ... }
}
Process P[id: 0..N-1] { Nombre.Pedir(id, r); }
```

- **La exclusión mutua es implícita**: se ejecuta un procedure a la vez. El monitor se libera cuando el procedure termina o cuando el proceso hace `wait`.
- **La sincronización por condición es explícita**, con `cond`:
  - `wait(c)`: se duerme **al final** de la cola de `c` y libera el monitor.
  - `signal(c)`: despierta **al primero** de la cola. Si no hay nadie, **no tiene efecto** (no queda guardado).
  - `signal_all(c)`: despierta a todos.
- **Signal and continue**: el que hace `signal` sigue adentro. El despertado vuelve a **competir** por entrar, así que cuando entra la condición puede haber cambiado → `while` en vez de `if`, salvo en *passing the condition*.
- **No existe `empty(cond)`** ni nada que cuente los dormidos: se lleva un contador (`esperando`).
- **No hay `wait` con prioridad.** Para prioridades: cola ordenada + `cond` privadas.
- **Al entrar al monitor no hay orden de llegada**: cuando se libera, compiten todos los que están llamando.
- **No hay variables globales.** Los datos pasan por los parámetros de los procedures.
- Llamar a un procedure de otro monitor desde adentro **mantiene ocupado** al primero hasta que el segundo termine.

### ¿El monitor es el recurso o el administrador del recurso? (Explicación ej. 1 y 2)

| Enunciado                                                         | Monitor                                                                                         |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Usarlo **de a uno, sin importar el orden** (cajero, ej. 1)        | El monitor **es** el recurso: `Procedure Usar() { UsarCajero(); }`                              |
| **Por orden de llegada**, por prioridad o por ID (cajero, ej. 2)  | El monitor **administra el acceso**: `Pasar()`, el proceso usa el recurso **afuera**, `Salir()` |

En el ej. 1, mientras uno usa el cajero ocupa el monitor. Cuando sale, entra cualquiera de los que esperaban, así que no se respeta el orden.

---

## Resumen de frecuencia

| #   | Patrón                                                                               | 2024–2026 | Total en parciales     | Últimas apariciones                                                        |
| --- | ------------------------------------------------------------------------------------ | --------- | ---------------------- | -------------------------------------------------------------------------- |
| 1   | Recurso de a uno: orden de llegada y **prioridad** (passing the condition)           | 6         | ~15                    | 05/10/2026 T1, 06/05/2026, 06/10/2025 (los 2 temas), 07/10/2024 (a y b)    |
| 2   | Cliente–servidor con un monitor Admin (cola + resultados + `cond` privadas)          | 6         | ~9                     | 14/05/2025 (los 3 temas), 09/12/2024, 25/11/2024, 26/06/2024               |
| 3   | Barrera (`signal_all`), también por grupos                                           | 1         | ~6                     | 05/10/2026 T2, 04/12/2023, 25/11/2021, 01/07/2021                          |
| 4   | Varios empleados con una sola fila (monitor Banco + un monitor Escritorio por empleado) | 0       | ~1 + Explicación       | 24/06/2020 (parecido), Práctica 3 ej. 5b                                   |

**Tendencia 2024–2026:** el de monitores es casi siempre uno de dos. El primero es **prioridad con solo procesos persona** ("cuando está libre lo usa el de mayor edad / antigüedad"): la solución oficial es **idéntica** en la cabina de fotos, el puente (06/10/2025) y la sala de ensayo (05/10/2026), con cola ordenada y `cond` privadas. El segundo es **cliente–servidor con un Admin**, muchas veces con **un monitor por servidor** (profesor y auxiliar, maíz y girasol, 4 puestos). En 05/10/2026 T2 volvió la **barrera por grupos** (viaje compartido de a 4).

---

## 1. Recurso de a uno: orden de llegada y prioridad (passing the condition)

**Cuándo:** "N personas usan X **de a una a la vez**, por orden de llegada" y, en la versión más tomada, "**dando prioridad** a los de mayor edad / antigüedad / F1 sobre F2". Muchas veces con "**sólo se pueden usar los procesos** que representen a…".

**Ejemplos:** Sala de ensayo por antigüedad (05/10/2026 T1), 3 circuitos con F1 antes que F2 (06/05/2026), Cabina de fotos y Puente por edad (06/10/2025), Mirador por orden y con prioridad a mayores de 60 (07/10/2024 a y b), Escaladores (18/12/2023 y Práctica de repaso ej. 3), Voto electrónico con prioridad (10/10/2023 y Práctica de repaso ej. 1), Puente y Boletería (03/05/2023), Microondas (13/12/2022), Subsistema de E/S por prioridad (11/10/2022), Práctica 3 ej. 3, Explicación ej. 2 y 3.

### Por orden de llegada (Explicación ej. 2)

```c
Monitor Recurso {
    bool libre = true;
    int esperando = 0;
    cond cola;

    Procedure Pasar() {
        if (not libre) { esperando++; wait(cola); }
        else libre = false;
    }

    Procedure Salir() {
        if (esperando > 0) { esperando--; signal(cola); }    // le pasa el recurso
        else libre = true;
    }
}

Process Persona[id: 0..N-1] {
    Recurso.Pasar();
    UsarRecurso();                 // afuera del monitor
    Recurso.Salir();
}
```

**Claves (la Explicación ej. 2 lo arma paso a paso):**
- ❌ `libre = true; signal(cola);`: entre el `signal` y el momento en que el despertado vuelve a entrar, **otro que recién llega puede ver `libre` y pasar**. Se pierde el orden y hasta la exclusión mutua.
- ✅ **Passing the condition**: si hay alguien esperando, se le pasa el recurso **sin** poner `libre = true`. Por eso alcanza con `if` y no hace falta `while`.
- ❌ `if (empty(cola))`: no existe `empty` sobre una `cond` → contador `esperando`.

### Con prioridad: cola ordenada + `cond` privadas (Explicación ej. 3, oficial 2025 y 2026)

```c
Monitor Recurso {
    bool libre = true;
    int esperando = 0;
    cond espera[N];                 // una por persona
    ColaOrdenada fila;              // ordenada por prioridad (edad, antigüedad, ...)

    Procedure Pasar(id, prioridad: in int) {
        if (not libre) {
            insertar(fila, id, prioridad);
            esperando++;
            wait(espera[id]);
        }
        else libre = false;
    }

    Procedure Salir() {
        int aux;
        if (esperando > 0) {
            esperando--;
            sacar(fila, aux);       // el de mayor prioridad
            signal(espera[aux]);    // despierta justo a ESE
        }
        else libre = true;
    }
}

Process Persona[id: 0..N-1] {
    int edad = obtenerEdad();
    Recurso.Pasar(id, edad);
    UsarRecurso();
    Recurso.Salir();
}
```

- <mark style="background: #FF5582A6;">Con una sola `cond cola`, el `signal` despierta al primero que se durmió, que no es el de mayor prioridad: "el orden en FILA no coincide con el orden en COLA" (Explicación ej. 3). Hacen falta `cond` privadas.</mark>
- Para pasar el id, el proceso lo manda como parámetro (`Pasar(id, edad)`).

### Variante: dos tipos con prioridad (06/05/2026: F1 antes que F2)

No hace falta cola ordenada: **una `cond` y un contador por tipo**.

```c
Procedure Salir() {
    if (esperandoF1 > 0) { esperandoF1--; signal(colaF1); }
    else if (esperandoF2 > 0) { esperandoF2--; signal(colaF2); }
    else libre = true;
}
```

Si hay varios recursos iguales con su propia fila (3 circuitos), se usa **un arreglo de monitores** `Monitor Circuito[c: 0..2]` y cada auto llama al suyo.

### Variante: un proceso da el acceso (Autoridad de mesa, 10/10/2023; Práctica 3 ej. 3e)

Si el enunciado tiene un empleado o autoridad que "le indica a cada persona cuándo usar", la persona se encola y espera, y el empleado la despierta y espera a que termine. Es el mismo código que la variante "el servidor le da paso al cliente" del patrón 2, con `ColaOrdenada` si hay prioridad.

### Otras variantes de la Práctica 3

- **Orden por ID** (ej. 3d): `int sig = 0; cond espera[N];` → `Pasar(id) { if (id != sig) wait(espera[id]); }` y `Salir() { sig++; if (sig < N) signal(espera[sig]); }`. Si el `signal` llega antes de que el siguiente se duerma no pasa nada: cuando llega, `id == sig` y no espera.
- **Hasta K a la vez sin orden** (ej. 2, 5 consultas): `Pasar() { while (cant == 5) wait(cola); cant++; }`, `Salir() { cant--; signal(cola); }`. Acá **sí** va `while`: no se pasa la condición, así que otro puede ganar el lugar.
- **Con stock** (boletería de E entradas, 03/05/2023): dentro de la atención se chequea `if (entradas > 0) { entradas--; nro = vender(); } else nro = -1;`.

---

## 2. Cliente–servidor con un monitor Admin

**Cuándo:** "**un empleado / servidor** atiende los pedidos de N clientes **por orden de llegada**, el cliente manda X y **espera el resultado**", "maximizar la concurrencia". El servidor es un **proceso** y el monitor guarda los pedidos.

**Ejemplos:** Consultas al profesor y al auxiliar, Camiones de maíz y girasol, Consultas y trámites a supervisor y empleado (14/05/2025, los 3 temas), 4 puestos del Registro de la Propiedad (09/12/2024), Tarjetas digitales (25/11/2024), Oficina con empleado que lee si no hay nadie (26/06/2024), 5 estaciones de verificación (2022), Práctica 3 ej. 5, Explicación ej. 6 y 7.

```c
Monitor Admin {
    Queue C;
    cond hayPedido;
    cond espera[N];                 // privadas: con varios servidores son obligatorias
    Resultado res[N];

    Procedure Pedido(idC: in int; p: in Pedido; r: out Resultado) {
        push(C, (idC, p));
        signal(hayPedido);
        wait(espera[idC]);
        r = res[idC];
    }

    Procedure Siguiente(idC: out int; p: out Pedido) {
        while (empty(C)) wait(hayPedido);       // con 1 solo servidor alcanza "if"
        pop(C, (idC, p));
    }

    Procedure Resultado(idC: in int; r: in Resultado) {
        res[idC] = r;
        signal(espera[idC]);
    }
}

Process Cliente[id: 0..N-1] {
    Pedido p = generar(); Resultado r;
    Admin.Pedido(id, p, r);
}

Process Servidor {
    int idC; Pedido p; Resultado r;
    for i = 1 to N {                            // "todos deben terminar"; si no, while (true)
        Admin.Siguiente(idC, p);
        r = Resolver(p);                        // AFUERA del monitor
        Admin.Resultado(idC, r);
    }
}
```

**Claves (la Explicación ej. 6 y 7 lo arma paso a paso):**
- ❌ `Procedure Pedido(S, R) { R = Analizar(S); }`: el trabajo se haría **adentro** del monitor y nadie más podría encolar mientras tanto. **El servidor es un proceso** y resuelve afuera.
- ❌ Un solo `text res`: el servidor podría pisarlo antes de que el cliente lo lea. Va **`res[N]`**, una posición por cliente, así el servidor no espera a que el cliente lo tome.
- ❌ `pop` sin chequear: si la cola está vacía, el servidor se duerme en `hayPedido`.
- **Con 2 o más servidores** (Explicación ej. 7):
  - `if` pasa a `while`, porque cuando el servidor despierta, otro puede haber vaciado la cola (signal and continue);
  - `cond espera` pasa a ser `espera[N]` privadas, porque un pedido que llegó antes puede terminarse después y el `signal` despertaría al cliente equivocado.
- Con **un solo** servidor, la oficial (25/11/2024) usa una sola `cond espera`, porque los resultados salen en el mismo orden en que se encolaron.
- El cliente hace `push`, `signal` y `wait` **dentro del mismo procedure**, así que ya está dormido cuando el servidor llega a `Resultado`: el `signal` no se pierde.

### Variante: un monitor por servidor o por tipo (14/05/2025, 09/12/2024)

"El profesor sólo atiende teóricas y el auxiliar sólo prácticas", "hay un puesto para cada trámite". Se usa **un arreglo de monitores**, `Monitor Puesto[id: 0..3]`, cada uno con el código de arriba, y el cliente llama a `Puesto[miPuesto].Pedido(...)`. Así maximizás la concurrencia: los puestos atienden a la vez sin compartir el monitor.

### Variante: el servidor le da paso al cliente (sin resultado, 14/05/2025 T2)

"El camión espera hasta que el empleado le avise que puede descargar". El empleado no calcula nada: despierta al siguiente y espera a que termine.

```c
Monitor Puesto[e: 0..1] {
    Queue fila;
    cond hayCamion, turno, termino;

    Procedure Llegar(id: in int) { push(fila, id); signal(hayCamion); wait(turno); }
    Procedure Termine() { signal(termino); }
    Procedure Siguiente() {
        int aux;
        if (empty(fila)) wait(hayCamion);
        pop(fila, aux);
        signal(turno);
        wait(termino);              // espera a que el camión descargue
    }
}

Process Camion[id: 0..29] { int t = tipo(); Puesto[t].Llegar(id); DESCARGAR(); Puesto[t].Termine(); }
Process Empleado[e: 0..1] { for i = 1 to 15 Puesto[e].Siguiente(); }
```

El `signal(turno)` y el `wait(termino)` van en el mismo procedure, así que el empleado ya está esperando cuando el camión llama a `Termine()`.

### Variante: el servidor hace otra cosa si no hay pedidos (26/06/2024)

`Siguiente` **no se duerme**: devuelve si había o no, y lo otro se hace **afuera** del monitor.

```c
Procedure Siguiente(idC: out int; p: out Pedido; hay: out bool) {
    if (empty(C)) hay = false;
    else { pop(C, (idC, p)); hay = true; }
}

// Servidor (deben terminar):
while (atendidos < N) {
    Admin.Siguiente(idC, p, hay);
    if (hay) { r = Resolver(p); Admin.Resultado(idC, r); atendidos++; }
    else delay(10 minutos);        // lee un libro, afuera del monitor
}
```

### Variante: varios servidores que deben terminar (Práctica 3 ej. 5c)

El Admin cuenta los pedidos que entregó. Cuando ya entregó los N, `Siguiente` devuelve "fin" (por ejemplo `idC = -1`) y despierta a los servidores dormidos con `signal_all(hayPedido)` para que vean que terminó.

---

## 3. Barrera

**Cuándo:** "cuando **todos** llegaron, comienza…", "se juntan de a 4 / de a 5", "cada equipo espera a sus integrantes", "al terminar cada uno debe conocer el total del grupo".

**Ejemplos:** Viaje compartido de a 4 (05/10/2026 T2), 5 equipos de vendedores que suman lo vendido (04/12/2023 y Práctica de repaso ej. 2), Canchas de paddle de a 4 (25/11/2021), Examen con preceptor y profesora (01/07/2021 y Práctica 3 ej. 9), Lanchas del crucero, Práctica 3 ej. 6 y 8, Explicación ej. 5 y el "ejercicio de la práctica".

```c
Monitor Barrera {
    int cant = 0;
    cond espera;
    Procedure Llegar() {
        cant++;
        if (cant < N) wait(espera);
        else signal_all(espera);       // el último despierta a todos
    }
}
```

### Variante: hacen algo juntos durante un tiempo (Explicación ej. 5, partido de 90 minutos)

❌ Si cada jugador hace `delay(90)` después de la barrera, **cada uno juega su propio partido**. El `delay` va **en un único lugar**: en un proceso `Partido` que espera a que lleguen todos, juega y después los despierta.

```c
Monitor Cancha {
    int cant = 0;
    cond espera, inicio;
    Procedure Llegada() {
        cant++;
        if (cant == 22) signal(inicio);
        wait(espera);                 // el último también se duerme
    }
    Procedure Iniciar()  { if (cant < 22) wait(inicio); }   // solo si no llegaron todos
    Procedure Terminar() { signal_all(espera); }
}

Process Jugador[id: 0..21] { Cancha.Llegada(); }
Process Partido { Cancha.Iniciar(); delay(90 minutos); Cancha.Terminar(); }
```

- ❌ `if (cant < 22) wait(espera) else signal(inicio)`: **el último se iría sin jugar**.
- El `if` de `Iniciar` evita que el Partido se duerma si los 22 llegaron antes (el `signal(inicio)` no queda guardado).
- También vale que el último jugador haga el `delay` adentro del monitor antes del `signal_all` (lo menciona la Explicación). Así lo hace la oficial 2026 en el monitor `Viaje` (variante siguiente).

### Variante: grupos por orden de llegada (05/10/2026 T2, oficial)

Un monitor arma los grupos y le dice a cada uno el número. Después, **un monitor por grupo** hace la barrera de la actividad.

```c
Monitor ArmadoDeGrupo {
    int cant = 0, grupoActual = 0;
    cond pasajeros[P/4];
    Procedure Anotarse(miGrupo: out int) {
        miGrupo = grupoActual;
        cant++;
        if (cant < 4) wait(pasajeros[miGrupo]);
        else { cant = 0; grupoActual++; signal_all(pasajeros[miGrupo]); }
    }
}

Monitor Viaje[g: 0..P/4-1] {
    int cant = 0;
    cond pasajeros;
    Procedure Viajar() {
        cant++;
        if (cant < 4) wait(pasajeros);
        else { delay(30 minutos); signal_all(pasajeros); }
    }
}

Process Pasajero[id: 0..P-1] {
    int g;
    ArmadoDeGrupo.Anotarse(g);
    Viaje[g].Viajar();
}
```

### Variante: grupos conocidos + resultado del grupo (04/12/2023)

Cada uno sabe su equipo → `Monitor Equipo[e]`. Para que todos conozcan el total, se hace una **segunda barrera** en el mismo monitor (con otro contador, así no hay que reiniciar el primero).

```c
Monitor Equipo[e: 0..4] {
    int llegaron = 0, terminaron = 0, total = 0;
    cond espera;
    Procedure Llegar() {
        llegaron++;
        if (llegaron < 4) wait(espera); else signal_all(espera);
    }
    Procedure Terminar(vendidos: in int; totalGrupo: out int) {
        total = total + vendidos;
        terminaron++;
        if (terminaron < 4) wait(espera); else signal_all(espera);
        totalGrupo = total;
    }
}
```

### Variante: equipos que después se reparten canchas (Explicación, "ejercicio de la práctica" = Práctica 3 ej. 8)

1. **Un monitor por equipo** para juntarse, así cada equipo se arma sin esperar a los demás (maximiza la concurrencia).
2. El **último** del equipo le pide la cancha a un **monitor Admin** compartido (`DarCancha`: los 2 primeros equipos van a la 1 y los otros a la 2) y la guarda en una variable del equipo **antes** del `signal_all`, para que todos la lean.
3. **Un monitor por cancha** con la barrera de 10 jugadores y el proceso `Partido` de la variante anterior.

```c
Monitor Equipo[e: 0..3] {
    int cant = 0, numCancha;
    cond espera;
    Procedure Llegada(cancha: out int) {
        cant++;
        if (cant < 5) wait(espera);
        else { Admin.DarCancha(numCancha); signal_all(espera); }
        cancha = numCancha;              // todos la leen, no solo el último
    }
}
```

---

## 4. Varios empleados con una sola fila (Explicación ej. 4)

**Cuándo:** "hay **3 empleados** y N clientes que deben ser atendidos por **cualquiera** de ellos por orden de llegada; el cliente entrega los papeles y espera el resultado".

**Ejemplos:** Banco con 3 empleados (Explicación ej. 4), Corralón con E empleados (Práctica 3 ej. 5b), Enfermera que asigna médico (24/06/2020, parecido), Práctica 3 ej. 3f (10 fotocopiadoras).

**Idea:** dos partes. Un monitor **Banco** ordena a los clientes y le asigna a cada uno el empleado libre. Después, **un monitor `Escritorio` por empleado** hace el intercambio entre ese cliente y ese empleado.

```c
Monitor Banco {
    Queue orden;
    cond esperaC, esperaE;
    int oficina[N] = ([N] -1);

    Procedure Llegada(id: in int; idE: out int) {
        push(orden, id);
        signal(esperaE);
        wait(esperaC);
        idE = oficina[id];
    }

    Procedure Proximo(idE: in int) {
        int aux;
        while (empty(orden)) wait(esperaE);   // otro empleado pudo llevarse al cliente
        pop(orden, aux);
        oficina[aux] = idE;
        signal(esperaC);
    }
}

Monitor Escritorio[e: 0..2] {
    cond vcCliente, vcEmpleado;
    text datos, resultados;
    bool listo = false;

    Procedure Atencion(D: in text; R: out text) {
        datos = D;
        listo = true;                 // marca que el cliente ya llegó
        signal(vcEmpleado);
        wait(vcCliente);
        R = resultados;
        signal(vcEmpleado);           // "ya tomé el resultado"
    }

    Procedure EsperarDatos(D: out text) {
        if (not listo) wait(vcEmpleado);       // solo si el cliente no llegó
        D = datos;
    }

    Procedure EnviarResultado(R: in text) {
        resultados = R;
        signal(vcCliente);
        wait(vcEmpleado);             // espera a que el cliente lo tome
        listo = false;                // listo para el próximo
    }
}

Process Cliente[id: 0..N-1] {
    int idE; text papeles, res;
    Banco.Llegada(id, idE);
    Escritorio[idE].Atencion(papeles, res);
}

Process Empleado[id: 0..2] {
    text datos, res;
    while (true) {
        Banco.Proximo(id);
        Escritorio[id].EsperarDatos(datos);
        res = Resolver(datos);
        Escritorio[id].EnviarResultado(res);
    }
}
```

**Claves (la Explicación ej. 4 las va descubriendo):**
- ❌ `if (empty(orden)) wait(esperaE) else { pop... }`: si el empleado se durmió, cuando lo despiertan no saca a nadie. El `pop` va **siempre** después de esperar.
- `if` pasa a `while`: mientras el empleado despertado vuelve a entrar, **otro empleado puede llamar al único cliente** de la cola.
- <mark style="background: #FF5582A6;">Signal perdido: si el cliente llega al escritorio antes que el empleado, su `signal(vcEmpleado)` no tiene efecto y el empleado se duerme para siempre (deadlock). Por eso existe `listo`: el empleado solo espera si el cliente todavía no llegó.</mark>
- Un `Escritorio` por empleado → los 3 atienden a la vez.

---

## Checklist para el parcial

1. **¿Importa el orden?** Si no importa, el monitor puede **ser** el recurso. Si importa, el monitor **administra** y el proceso usa el recurso **afuera**.
2. **Nada largo adentro del monitor**: usar, resolver, `delay`… afuera, salvo que el enunciado pida que todos esperen (el último jugador del partido).
3. **Passing the condition** (`if` + no poner `libre = true` si hay alguien esperando) para no perder el orden.
4. **`while` en vez de `if`** cuando no pasás la condición o hay **varios** procesos que pueden consumir lo mismo (varios servidores o empleados).
5. **No hay `empty(cond)`**: llevá un contador `esperando`.
6. **Prioridad** → cola ordenada + `cond espera[N]` privadas. Si son solo 2 tipos, una `cond` y un contador por tipo.
7. **Resultados** → vector `res[N]` indexado por id, para que el servidor no espere.
8. **Signal perdido**: si el `signal` puede llegar antes que el `wait`, guardá el estado en una variable (`listo`, `cant`) y dormite solo si hace falta.
9. **Barrera**: un contador + `signal_all`. La actividad conjunta (el `delay`) va en **un solo lugar**.
10. **Maximizar la concurrencia** → un monitor por grupo, puesto o servidor en vez de uno solo para todo.
11. **"Todos deben terminar"** → `for` con la cantidad exacta en el servidor. Con varios servidores, el Admin cuenta y devuelve "fin".
