# Patrones de solución — PMS (Pasaje de Mensajes Sincrónicos)

Patrones que se repiten en los parciales de Memoria Distribuida (MD), en la Práctica 4 y en la Explicación Práctica 4 (PMS), ordenados **de más a menos frecuente, con mucho más peso para lo que se tomó en 2024–2026**. Los que solo aparecen en la explicación o en la práctica van al final.

Fuentes: parciales y recuperatorios 2014–2026 (soluciones oficiales de la cátedra 2023–2025 + resoluciones de [MatiasGuaymas/PC](https://github.com/MatiasGuaymas/PC) y [fededobal/pc](https://github.com/fededobal/pc)), Práctica 4 y Explicación Práctica 4 (PMS).

---

## Qué cambia respecto de PMA

|                       | PMA                                     | PMS                                                                                      |
| --------------------- | --------------------------------------- | ---------------------------------------------------------------------------------------- |
| Canales               | Se declaran con `chan` y los usa cualquiera | No se declaran: se nombra al proceso, `Destino!puerto(datos)` y `Origen?puerto(variables)` |
| Envío                 | No bloquea                              | **Bloquea** hasta que el otro recibe                                                     |
| Orden de llegada      | Gratis: el canal es una cola            | **No hay cola implícita**: si importa el orden, hace falta una cola en un proceso        |
| `empty`               | Sobre canales                           | No existe para canales (sí para colas locales)                                           |
| Recibir de cualquiera | Todos hacen `receive` del mismo canal   | `Origen[*]?puerto(...)`: elige uno cualquiera, **sin orden**                             |
| No determinismo       | `if` / `do` con condiciones             | Comunicación guardada: `condición; Origen?puerto(...) -> acciones`                       |

**Comunicación guardada:** cada guarda tiene la forma `B; C -> S`, donde `B` es una condición sobre variables locales (puede no estar) y `C` es una **recepción** (en la práctica no se permite un envío en la guarda).
- **Éxito:** `B` es verdadera y el emisor ya está esperando, así que se puede elegir.
- **Fallo:** `B` es falsa.
- **Bloqueo:** `B` es verdadera, pero el emisor todavía no llegó.

El `if` elige al azar una guarda exitosa, espera si solo hay bloqueadas y sale sin hacer nada si fallan todas. El `do` repite eso **hasta que fallan todas**.

---

## La primera decisión: ¿en qué orden se atiende?

La cátedra toma la misma historia cambiando el orden: el médico por orden de llegada (18/06/2025) y por ID (09/12/2024), y la bicicleta por orden de llegada (10/11/2025 T1) y por ID (10/11/2025 T2).

| El enunciado dice                                   | Cómo se resuelve                                          | Patrón |
| --------------------------------------------------- | --------------------------------------------------------- | ------ |
| No importa el orden                                 | El servidor recibe directo con `Cliente[*]?pedido(id, ...)` | 0      |
| Por orden de llegada                                | Un proceso intermedio con una cola                        | 1 y 2  |
| Por ID ("hasta que el i no termine, el i+1 espera") | `for i: Cliente[i]?pedido(...)`                           | 3      |

---

## Resumen de frecuencia

| #   | Patrón                                                                | 2024–2026     | Total en parciales         | Últimas apariciones                           |
| --- | --------------------------------------------------------------------- | ------------- | -------------------------- | --------------------------------------------- |
| 0   | Base: comunicación directa, sin orden                                 | Está en todos | 0 en estado puro           | Explicación ej. 1 y 3, Práctica 4 ej. 1b y 4a |
| 1   | Orden de llegada: coordinador con cola + servidores que piden trabajo | 3             | 7                          | 15/12/2025, 18/06/2025, 04/11/2024            |
| 2   | Recurso de a uno por orden de llegada (pedir, usar, liberar)          | 1             | 6                          | 10/11/2025 (T1), 04/12/2023, 13/12/2022       |
| 3   | Orden por ID                                                          | 2             | 2 + Práctica               | 10/11/2025 (T2), 09/12/2024                   |
| 4   | Barrera: esperar a que lleguen todos                                  | 0             | 1 + Práctica               | 15/07/2021                                    |
| 5   | Buffer: el que manda no tiene que esperar                             | 0             | 0 (Explicación y Práctica) | Explicación ej. 2, Práctica 4 ej. 1d y 2      |

**Tendencia 2024–2026:** PMS casi siempre es "uno o varios servidores y N clientes" con una condición de orden. El de varios empleados con coordinador (patrón 1) es el que más salió, y la bicicleta y el médico alternan entre orden de llegada y por ID. Prioridades no salió en PMS en estos años, pero es lo que más se toma en PMA y ADA (ver la variante del patrón 1).

---

## 0. Patrón base: comunicación directa

**Cuándo:** uno o varios clientes, **un** servidor, y **no importa el orden** de atención.

**Ejemplos:** Explicación ej. 1 y ej. 3 (sin orden), Práctica 4 ej. 1b y 4a.

```c
Process Cliente[id: 0..N-1] {
    texto dato, res;
    Servidor!pedido(id, dato);           // el id va en el mensaje: el servidor tiene que saber a quién responder
    Servidor?respuesta(res);
}

Process Servidor {
    int idC; texto dato;
    while (true) {
        Cliente[*]?pedido(idC, dato);     // recibe de cualquiera de los que esperan, SIN orden
        Cliente[idC]!respuesta(resolver(dato));
    }
}
```

**Claves:**
- `[*]` se usa **solo al recibir**. Para mandar hay que nombrar a uno (`Cliente[idC]!...`), por eso el id tiene que venir en el mensaje.
- Con un solo emisor (un proceso, no un arreglo) no hace falta el id: `Testeo?reporte(r)` (Explicación ej. 1).
- `[*]` **no respeta el orden de llegada**: si hay varios esperando, elige uno cualquiera.
- **Con varios servidores** el cliente no puede mandarle "al primero libre", porque el `!` va a un proceso concreto. Hace falta un coordinador (patrón 1).

---

## 1. Orden de llegada: coordinador con cola

**Cuándo:** "atiende de acuerdo con el orden de llegada", "cuando un empleado está libre atiende al primero que espera", "los supervisores corrigen respetando el orden de entrega".

**Ejemplos:** 5 boleterías (15/12/2025), Médico con 15 pacientes (18/06/2025), UP16 con 3 empleados (04/11/2024), 5 impresoras (13/11/2023), Torneo con S supervisores (recuperatorio 2022), Práctica 4 ej. 1c y 3, Explicación ej. 3 (orden de llegada) y ej. 4.

**Idea:** como no hay cola implícita, un **Coordinador** (o "Admin", o "Buffer") guarda los pedidos en una **cola local**. Los servidores le **piden** trabajo, y la guarda `not empty(c)` hace que el coordinador acepte ese pedido solo cuando tiene algo para darle.

```c
Process Cliente[id: 0..N-1] {
    texto dato, res;
    Coordinador!pedido(id, dato);
    Servidor[*]?respuesta(res);               // solo le contesta el servidor que lo atendió
}

Process Coordinador {
    cola c; int idC, idS; texto dato;
    do Cliente[*]?pedido(idC, dato) ->
           push(c, (idC, dato));
    [] not empty(c); Servidor[*]?listo(idS) ->
           pop(c, (idC, dato));
           Servidor[idS]!siguiente(idC, dato);
    od
}

Process Servidor[id: 0..K-1] {
    int idC; texto dato;
    while (true) {
        Coordinador!listo(id);
        Coordinador?siguiente(idC, dato);
        Cliente[idC]!respuesta(resolver(dato));
    }
}
```

**Claves:**
- La guarda `not empty(c)` deja al servidor bloqueado en su `!listo` hasta que haya algo para darle. Ese bloqueo funciona como "cola de servidores libres": no hace falta otra cola.
- En la guarda solo puede ir una **recepción**. El coordinador no puede "mandar si alguien está esperando"; por eso el servidor **pide** primero (`listo`) y recién después recibe.
- **Con un solo servidor** es lo mismo sin índices: `Servidor?listo()` y `Servidor!siguiente(...)` (el médico, 18/06/2025).
- El cliente recibe con `Servidor[*]?respuesta(res)`, porque solo el servidor que tiene su id le va a mandar algo. Otra forma: el coordinador le dice al cliente qué servidor le tocó y hablan directo (solución oficial del 15/12/2025).
- ❌ Error típico: `Servidor!siguiente(...)` sin índice, o con el id propio en lugar del `idS` recibido.

### Variante: todos deben terminar

Con un servidor (el médico, 18/06/2025): el coordinador cuenta los pedidos y el servidor atiende exactamente N.

```c
Process Coordinador {
    cola c; int cant = 0; int idC; texto dato;
    do (cant < N); Cliente[*]?pedido(idC, dato) ->
           push(c, (idC, dato));
           cant++;
    [] not empty(c); Servidor?listo() ->
           pop(c, (idC, dato));
           Servidor!siguiente(idC, dato);
    od                                         // termina cuando llegaron los N y la cola quedó vacía
}

Process Servidor {
    int idC; texto dato;
    for i = 1 to N {
        Coordinador!listo();
        Coordinador?siguiente(idC, dato);
        Cliente[idC]!respuesta(resolver(dato));
    }
}
```

- Otra forma (solución oficial del 10/11/2025): `for i = 1 to 2*N { if ... [] ... fi }`. Cada vuelta atiende un mensaje: N pedidos + N asignaciones.
- **Con varios servidores**, después del `od` el coordinador le contesta a cada uno con una marca de fin (`for i = 1 to K { Servidor[*]?listo(idS); Servidor[idS]!siguiente(-1, ""); }`), y cada servidor sale cuando recibe `-1`.

### Variante: con prioridad

Una cola por tipo. La prioridad la dan las condiciones de las guardas, igual que el `when` de ADA.

```c
do Cliente[*]?pedidoAlta(idC, dato) -> push(colaAlta, (idC, dato));
[] Cliente[*]?pedidoBaja(idC, dato) -> push(colaBaja, (idC, dato));
[] not empty(colaAlta); Servidor[*]?listo(idS) ->
       pop(colaAlta, (idC, dato));
       Servidor[idS]!siguiente(idC, dato);
[] empty(colaAlta) and not empty(colaBaja); Servidor[*]?listo(idS) ->
       pop(colaBaja, (idC, dato));
       Servidor[idS]!siguiente(idC, dato);
od
```

---

## 2. Recurso de a uno por orden de llegada (pedir, usar, liberar)

**Cuándo:** "hay una terminal / un microondas / una bicicleta / un simulador que se usa de a uno, por orden de llegada". El cliente no recibe un resultado: **usa** el recurso y avisa cuando termina.

**Ejemplos:** Bicicleta del gimnasio (10/11/2025 T1), Terminal SUBE (04/12/2023), Microondas (13/12/2022), Tirolesa (15/07/2021), Simulador de vuelo y teléfono público (parciales viejos), Práctica 4 ej. 4c y 5.

```c
Process Persona[id: 0..P-1] {
    Admin!pedido(id);
    Admin?pasar();
    usarRecurso();
    Admin!liberar();
}

Process Admin {
    cola c; boolean libre = true; int idP;
    for i = 1 to 2*P {                          // P pedidos + P liberaciones → termina
        if Persona[*]?pedido(idP) ->
               if (libre) { libre = false; Persona[idP]!pasar(); }
               else push(c, idP);
        [] Persona[*]?liberar() ->
               if (empty(c)) libre = true;
               else { pop(c, idP); Persona[idP]!pasar(); }
        fi
    }
}
```

**Claves:**
- Es el mismo `libre` + cola del "passing the baton" de semáforos y monitores, pero dentro de un proceso.
- La persona manda su id porque después el admin tiene que llamarla a ella en particular (`Persona[idP]!pasar()`).
- `for i = 1 to 2*P`: cada vuelta atiende exactamente un mensaje, así el admin termina. Si el recurso se usa indefinidamente, va `while (true)`.
- La solución oficial del 10/11/2025 (T1) separa un **Buffer** con la cola y un **Entrenador** que le pide el siguiente y le da paso. La cátedra aclara que juntarlos en un único proceso también está bien.

### Variante: hasta K a la vez (sin orden)

Aparece en los tips de parcial: "un servidor con a lo sumo 10 usuarios". El usuario que no puede entrar queda bloqueado en su `!entrar` hasta que la guarda se habilita.

```c
Process Usuario[id: 0..N-1] {
    Admin!entrar();
    trabajarEnServidor();
    Admin!salir();
}

Process Admin {
    int libres = 10;
    do (libres > 0); Usuario[*]?entrar() -> libres--;
    [] Usuario[*]?salir() -> libres++;
    od
}
```

---

## 3. Orden por ID

**Cuándo:** "el orden de atención lo define su ID", "hasta que el deportista i no lo haya usado, el i+1 debe esperar".

**Ejemplos:** Médico que audita estudios (09/12/2024), Bicicleta por ID (10/11/2025 T2), Práctica 4 ej. 4b, Explicación ej. 3 (por ID).

Atención por ID (el médico, 09/12/2024):

```c
Process Paciente[id: 1..15] {
    texto est, res;
    est = obtenerEstudio();
    Medico!estudio(est);
    Medico?resultado(res);
}

Process Medico {
    texto est;
    for i = 1 to 15 {
        Paciente[i]?estudio(est);                 // espera justo al paciente i
        Paciente[i]!resultado(revisarEstudio(est));
    }
}
```

Recurso por ID (la bicicleta, 10/11/2025 T2):

```c
Process Deportista[id: 0..P-1] {
    Entrenador!pedir();
    usarBicicleta();
    Entrenador!liberar();
}

Process Entrenador {
    for i = 0 to P-1 {
        Deportista[i]?pedir();
        Deportista[i]?liberar();
    }
}
```

**Claves:**
- No hace falta cola ni mandar el id: el servidor sabe a quién le toca.
- El deportista i+1 queda bloqueado en su `!pedir()` hasta que el entrenador lo recibe, y eso pasa después del `liberar` del i. Como el envío bloquea, no hace falta un mensaje de "pasá".
- **Cíclico** (cada uno pide varias veces, siempre en orden de ID): `siguiente = (siguiente + 1) mod N` (Explicación ej. 3, "estricto").
- Ojo con los índices: si los procesos son `[1..15]`, el `for` también va de 1 a 15.

---

## 4. Barrera: esperar a que lleguen todos

**Cuándo:** "el empleado espera a que todos los turistas hayan llegado para…", "los alumnos no comienzan el examen hasta que todos hayan llegado".

**Ejemplos:** Tirolesa (15/07/2021), Práctica 4 ej. 3c. Es la misma idea del examen en PMA (18/06/2025).

```c
Process Turista[id: 0..T-1] {
    Empleado!llegue();
    Empleado?empezar();                          // se bloquea hasta que llegaron todos
    ...
}

Process Empleado {
    for i = 1 to T { Turista[*]?llegue(); }      // en cualquier orden
    darCharla();
    for i = 0 to T-1 { Turista[i]!empezar(); }   // a cada uno, por índice
}
```

**Claves:**
- En PMS no hay "broadcast": hay que avisarle a cada uno.
- Primero se reciben los T avisos con `[*]` y después se le manda a cada uno por índice.
- En la tirolesa, después de la barrera el recurso se usa de a uno por orden de llegada: se combina con el patrón 2.

---

## 5. Buffer: el que manda no tiene que esperar

**Cuándo:** "le envía la muestra y vuelve a su trabajo", "no requiere una respuesta para seguir trabajando", "si los examinadores no deben esperar la respuesta, ¿cambia algo?".

**Ejemplos:** Explicación ej. 2 y el buffer limitado de la teoría, Práctica 4 ej. 1d y 2. No apareció en parciales, pero es el único caso de la explicación que no entra en los patrones anteriores.

**Idea:** como el `!` bloquea hasta que el otro recibe, si el receptor está ocupado el emisor se queda esperando y eso **limita la concurrencia**. Se pone en el medio un proceso **Buffer** que siempre está listo para recibir.

```c
Process Productor {
    texto r;
    while (true) {
        r = generarReporte();
        Buffer!reporte(r);                 // el Buffer lo recibe enseguida: sigue trabajando
    }
}

Process Buffer {
    cola c; texto r;
    do Productor?reporte(r) -> push(c, r);
    [] not empty(c); Consumidor?pedido() ->
           pop(c, r);
           Consumidor!reporte(r);
    od
}

Process Consumidor {
    texto r;
    while (true) {
        Buffer!pedido();
        Buffer?reporte(r);
        resolver(r);
    }
}
```

**Claves:**
- Es la misma estructura del patrón 1, con otro objetivo: allá la cola **ordena** los pedidos de varios clientes; acá **desacopla** al emisor para que no espere. La explicación remarca esa diferencia.
- ❌ En la práctica **no se permite un envío en la guarda** (`Consumidor!reporte(...)` como guarda). Por eso el consumidor pide primero.
- **Buffer limitado** (teoría): se agrega la capacidad como condición de la guarda que recibe, `(cant < 80); Productor?reporte(r) -> ...`, y un contador que sube al recibir y baja al entregar.

---

## Checklist para el parcial

1. **Los canales no se declaran:** se envía con `Destino!puerto(datos)` y se recibe con `Origen?puerto(variables)`. El nombre del puerto tiene que coincidir en los dos lados.
2. **Al mandarle a un proceso de un arreglo, siempre con índice:** `Empleado[idE]!...`. El `[*]` solo se usa al recibir.
3. **Para responder hay que saber a quién:** el id va en el mensaje. Respondé con el id recibido, no con el propio.
4. **No hay `empty` de canales.** Sí de colas locales, por ejemplo `not empty(c)` en una guarda.
5. **En la guarda solo va una recepción.** Si el coordinador tiene que mandar algo, el otro le pide primero (`listo`).
6. **Orden:** por orden de llegada, una cola en un proceso intermedio; por ID, `for i`; sin orden, `[*]` directo.
7. **El envío bloquea:** si el que manda no tiene que esperar, va un buffer en el medio.
8. **Terminación:** un `do` termina cuando fallan todas las guardas. Poné contadores en las condiciones (`cant < N`) o usá `for i = 1 to 2*N` con un `if`.
9. **Deadlock:** si dos procesos se hacen `!` el uno al otro al mismo tiempo, quedan bloqueados. En cada comunicación uno manda y el otro recibe.
10. **Las colas son locales** de un proceso: no hay variables compartidas.
