# Patrones de solución — PMA (Pasaje de Mensajes Asincrónicos)

Patrones que se repiten en los parciales de Memoria Distribuida (MD) y en la Práctica 4, ordenados **de más a menos frecuente, con mucho más peso para lo que se tomó en 2024–2026**.

Fuentes: parciales y recuperatorios 2014–2026 (soluciones oficiales de la cátedra 2023–2025 + resoluciones de [MatiasGuaymas/PC](https://github.com/MatiasGuaymas/PC) y [fededobal/pc](https://github.com/fededobal/pc)), Práctica 4 y Explicación Práctica 4 (PMA).

---

## Reglas de PMA que usan todos los patrones

- **Canales compartidos:** cualquier proceso puede mandar o recibir por cualquier canal. Cada canal es una **cola FIFO**.
- **`send` no bloquea:** deja el mensaje y sigue. **`receive` bloquea** hasta que haya un mensaje.
- **`empty(canal)`** dice si el canal está vacío, pero **no cuántos mensajes hay**. Con varios receptores hay que usarlo con cuidado (patrón 1).
- **No hay variables compartidas:** todo se comunica por mensajes.
- Se puede usar `if` / `do` no determinístico con condiciones (incluido `empty`).
- El busy waiting está permitido, pero hay que evitarlo siempre que se pueda.
- El tiempo se modela con `delay(segundos)`: 15 minutos = `delay(900)`.

---

## Resumen de frecuencia

| #   | Patrón                                                              | 2024–2026     | Total en parciales                   | Últimas apariciones                     |
| --- | ------------------------------------------------------------------- | ------------- | ------------------------------------ | --------------------------------------- |
| 0   | Base: canal compartido de pedidos + canal privado de respuesta      | Está en todos | Todos (3 en estado puro)             | 10/11/2025 (T1), 04/11/2024, 13/11/2023 |
| 1   | "Si no hay pedidos, hace otra cosa" (`empty` o coordinador "VACIO") | 3             | 5                                    | 15/12/2025, 01/12/2025, 26/06/2024      |
| 2   | Prioridades: un canal por tipo + canal de aviso                     | 2             | 7                                    | 10/06/2026, 25/11/2024, 18/12/2023      |
| 3   | "Todos los procesos deben terminar"                                 | 3             | 3 + Práctica                         | 10/11/2025 (T2), 18/06/2025, 26/06/2024 |
| 4   | Barrera: "cuando llegaron todos" (el examen)                        | 1             | 1 + el mismo problema en otros temas | 18/06/2025                              |
| 5   | Coordinador con estado: "va a la caja con menos gente"              | 0             | 4 + Práctica                         | 08/11/2021 (no se toma desde entonces)  |

**Tendencia 2024–2026:** la cátedra toma **la misma historia cambiando una condición**. En 2025 la boletería del estadio salió cuatro veces:

| Parcial         | Condición                                                    | Patrón           |
| --------------- | ------------------------------------------------------------ | ---------------- |
| 10/11/2025 (T1) | 3 empleados que atienden infinitamente                       | 0                |
| 10/11/2025 (T2) | 3 empleados que se retiran cuando no hay más personas        | 3                |
| 01/12/2025      | 5 empleados que hacen tareas administrativas si no hay nadie | 1 (coordinador)  |
| 15/12/2025      | 1 empleado que hace tareas administrativas si no hay nadie   | 1 (`empty`)      |

Si sabés el patrón base y cómo cambia con cada condición, tenés resuelto casi cualquier PMA. El último parcial (10/06/2026) volvió a tomar prioridades.

---

## 0. Patrón base: canal compartido + canal privado de respuesta

**Cuándo:** "N clientes son atendidos por orden de llegada por un empleado" o "por el primer empleado que se encuentre libre".

**Ejemplos:** Boletería con 3 empleados (10/11/2025 T1), UP16 con 3 empleados (04/11/2024), 5 impresoras (13/11/2023), Explicación ej. 1, 2 y 3.

```c
chan pedidos(int, texto);          // (idCliente, dato): cola compartida y FIFO
chan respuesta[N](texto);          // un canal privado por cliente

Process Cliente[id: 0..N-1] {
    texto dato, res;
    dato = generarDato();
    send pedidos(id, dato);         // el id viaja en el mensaje
    receive respuesta[id](res);     // espera SOLO en su canal
}

Process Empleado[id: 0..K-1] {      // K = 1 o varios: el código es el mismo
    int idC; texto dato, res;
    while (true) {
        receive pedidos(idC, dato);  // el primer empleado libre se lleva el siguiente pedido
        res = resolver(dato);
        send respuesta[idC](res);    // responde con el id RECIBIDO, no con el propio
    }
}
```

**Claves:**
- **El canal compartido ya es la cola:** el orden de llegada sale gratis. Con varios empleados **no hace falta coordinador**: el que está libre está bloqueado en el `receive` y se lleva el próximo pedido.
- La respuesta va por un canal **privado** (`respuesta[N]`). Si fuera un solo canal, un cliente podría llevarse la respuesta de otro.
- ❌ Error típico: `send respuesta[id]` con el id del empleado en lugar del `idC` que llegó en el mensaje.
- Si el cliente **no espera respuesta** (solo deja el pedido), no hay canal de respuesta: el `send` no lo bloquea y sigue trabajando (Explicación ej. 1, 01/07/2021).
- **Hace falta un coordinador solo si** el empleado tiene que hacer otra cosa cuando no hay pedidos (patrón 1), si varios empleados tienen que terminar (patrón 3) o si hay que elegir a quién mandarle (patrón 5).

---

## 1. "Si no hay pedidos, hace otra cosa"

**Cuándo:** "cuando no hay clientes, realiza tareas administrativas durante 15 minutos", "si no hay reclamos, programa durante una hora", "lee un libro por 5 minutos", "controla el stock".

**Ejemplos:** Boletería con 1 empleado (15/12/2025), Boletería con 5 empleados (01/12/2025), Oficina con 1 empleado que lee (26/06/2024), Repuestos con V vendedores (08/11/2022), 3 programadores (01/07/2021), Práctica 4 ej. 1c y 3, Explicación ej. 4 y 5. La resolución de Dobal del 10/06/2026 también lo combina con prioridades (ver patrón 2).

El empleado no puede quedarse bloqueado en el `receive`: tiene que preguntar con `empty` antes. Cómo se hace depende de **cuántos procesos leen el canal**.

### Un solo empleado: `if empty ... else`

Los clientes son los del patrón 0.

```c
Process Empleado {
    int idC; texto dato;
    while (true) {
        if (not empty(pedidos)) {
            receive pedidos(idC, dato);
            send respuesta[idC](resolver(dato));
        } else {
            delay(900);                     // tareas administrativas durante 15 minutos
        }
    }
}
```

### Varios empleados: un Coordinador que responde "VACIO"

Si varios empleados preguntan `empty` sobre el mismo canal y hay un solo mensaje, todos ven "no vacío": uno se lo lleva y los demás quedan bloqueados en el `receive` cuando deberían estar haciendo su tarea (**demora innecesaria**). La solución de la cátedra: el **Coordinador** es el único que lee `pedidos`, y los empleados le piden trabajo.

```c
chan pedidos(int, texto);
chan respuesta[N](texto);
chan libre(int);                     // idEmpleado
chan siguiente[K](int, texto);       // un canal privado por empleado

Process Coordinador {
    int idE, idC; texto dato;
    while (true) {
        receive libre(idE);                       // un empleado pide trabajo
        if (empty(pedidos)) {
            send siguiente[idE](-1, "VACIO");     // SIEMPRE le responde
        } else {
            receive pedidos(idC, dato);
            send siguiente[idE](idC, dato);
        }
    }
}

Process Empleado[id: 0..K-1] {
    int idC; texto dato;
    while (true) {
        send libre(id);
        receive siguiente[id](idC, dato);
        if (idC == -1) {
            delay(900);                           // tareas administrativas
        } else {
            send respuesta[idC](resolver(dato));
        }
    }
}
```

**Claves:**
- `empty(pedidos)` es seguro acá porque ese canal tiene **un solo receptor**: el coordinador.
- El coordinador **siempre responde**, aunque sea "VACIO". Si el empleado preguntara `empty(siguiente[id])`, el coordinador podría no haber llegado a contestarle y lo vería vacío aunque haya pedidos (Explicación ej. 5).
- Como marca sirve `-1` o un texto especial ("VACIO", "ZZZ").
- **¿Y sin coordinador?** Se puede (cada empleado pregunta `empty` y hace `receive`), pero tiene la demora innecesaria de arriba. Es la pregunta de la Práctica 4 ej. 1c.

---

## 2. Prioridades: un canal por tipo + canal de aviso

**Cuándo:** "atiende por orden de llegada **pero con prioridad**" (discapacidad > ancianos > resto, embarazadas > menos de 5 boletas > resto, ALTA > MEDIA > BAJA, urgentes > normales).

**Ejemplos:** Análisis con prioridad ALTA/MEDIA/BAJA (10/06/2026), Maratón (25/11/2024), Caja de cobros (18/12/2023), Banco con 3 cajas (08/11/2021), Gimnasio (2014), Práctica 4 ej. 5b, Explicación ej. 6.

**Idea:** **un canal por prioridad**, y el cliente elige a cuál mandar con un `if`. El servidor elige el canal con un **`if` no determinístico** (así lo pide la cátedra) cuyas guardas preguntan `empty`: cada guarda exige que los canales de mayor prioridad estén vacíos. Para no hacer busy waiting se agrega un **canal de aviso**: el cliente manda su pedido y **después** el aviso, y el servidor se bloquea esperando avisos.

```c
chan alta(int, texto);
chan media(int, texto);
chan baja(int, texto);
chan aviso();                        // "hay un pedido pendiente"
chan respuesta[N](texto);

Process Cliente[id: 0..N-1] {
    texto dato, res;
    int prioridad = obtenerPrioridad();
    if (prioridad == 0)      send alta(id, dato);
    else if (prioridad == 1) send media(id, dato);
    else                     send baja(id, dato);
    send aviso();                    // DESPUÉS del pedido
    receive respuesta[id](res);
}

Process Servidor {
    int idC; texto dato;
    while (true) {
        receive aviso();             // se bloquea: no hay busy waiting
        if not empty(alta) ->
               receive alta(idC, dato);
        [] empty(alta) and not empty(media) ->
               receive media(idC, dato);
        [] empty(alta) and empty(media) and not empty(baja) ->
               receive baja(idC, dato);
        fi
        send respuesta[idC](resolver(dato));
    }
}
```

**Claves:**
- **Las guardas se excluyen entre sí.** El `if` elige al azar entre las guardas verdaderas, así que cada una repite que las de mayor prioridad están vacías. Si la de `media` no preguntara `empty(alta)`, podría atender un MEDIA habiendo un ALTA.
- **El aviso va después del pedido.** Cuando el servidor recibe un aviso, seguro hay un mensaje en algún canal, así que al menos una guarda es verdadera (si ninguna lo fuera, el `if` terminaría sin efecto y se perdería el aviso) y ningún `receive` se bloquea.
- Hay un aviso por pedido, así que nunca hay más avisos que pedidos.
- **Sin `if` no determinístico** (con `if`/`else` común) se pregunta **empezando por la prioridad más baja**:

  ```c
  receive aviso();
  if (empty(alta) and empty(media)) receive baja(idC, dato);
  else if (empty(alta))             receive media(idC, dato);
  else                              receive alta(idC, dato);
  ```

  Ningún `receive` se bloquea: si se llega a `baja`, alta y media estaban vacías y el pedido del aviso tiene que estar en baja; si se llega a `media`, alta estaba vacía en las dos preguntas y el pedido está en media; si se llega al último `else`, alta no está vacía.
- Truco: si `obtenerPrioridad()` ya devuelve 0, 1 o 2, se puede usar `chan pedidos[3](int, texto)` y mandar a `pedidos[prioridad]` sin el `if` (como Dobal).
- Sin canal de aviso (`while (true)` + `if` con `empty` en cada opción) también es válido, pero hace busy waiting. La cátedra lo acepta y muestra el aviso como mejora (solución oficial del 25/11/2024).
- ❌ Un solo canal con el tipo adentro (`pedidos(id, tipo, dato)`) **no sirve**: distingue el tipo, pero no le da prioridad (Explicación ej. 6).

### Variante: varios servidores con prioridad

Práctica 4 ej. 5b y parciales viejos (venta de pasajes con 3 servidores). Un coordinador junta un servidor libre con el pedido más prioritario:

```c
Process Coordinador {
    int idS, idC; texto dato;
    while (true) {
        receive libre(idS);          // espera un servidor libre...
        receive aviso();             // ...y al menos un pedido
        if not empty(alta) ->
               receive alta(idC, dato);
        [] empty(alta) and not empty(baja) ->
               receive baja(idC, dato);
        fi
        send siguiente[idS](idC, dato);
    }
}
```

### Variante: además hace otra cosa si no hay pedidos

Es lo que hace la resolución del 10/06/2026. No se puede bloquear en el aviso: pregunta `empty` en todos los canales y, si están todos vacíos, hace la otra tarea (una guarda más).

```c
while (true) {
    if not empty(alta) ->
           receive alta(idC, dato);  send respuesta[idC](resolver(dato));
    [] empty(alta) and not empty(media) ->
           receive media(idC, dato); send respuesta[idC](resolver(dato));
    [] empty(alta) and empty(media) and not empty(baja) ->
           receive baja(idC, dato);  send respuesta[idC](resolver(dato));
    [] empty(alta) and empty(media) and empty(baja) ->
           delay(600);
    fi
}
```

---

## 3. "Todos los procesos deben terminar"

**Cuándo:** la nota del enunciado dice "todos los procesos deben terminar" o "los empleados se retiran cuando ya no hay personas por atender". Casi siempre se combina con otro patrón.

**Ejemplos:** Boletería con 3 empleados que se retiran (10/11/2025 T2), Examen (18/06/2025), Oficina con 1 empleado (26/06/2024), Práctica 4 ej. 5c y 5d.

La clave es que el que atiende **sepa cuántos pedidos van a llegar** (si cada cliente pide una vez, son N) y los cuente. Con `while (true)` no termina nunca.

| Situación                                       | Cómo termina                                                                               |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 1 empleado                                      | `for i = 1 to N { receive ...; ... }`                                                      |
| 1 empleado que hace otra cosa si no hay pedidos | `while (atendidos < N) { if (not empty(pedidos)) { ...; atendidos++; } else delay(...); }` |
| Varios empleados                                | Un **coordinador** reparte los N pedidos y después le manda "fin" a cada empleado          |

Con varios empleados (solución oficial del 10/11/2025 T2):

```c
chan pedidos(int, texto);
chan respuesta[N](texto);
chan libre(int);
chan trabajo[K](boolean, int, texto);    // (hayTrabajo, idCliente, dato)

Process Coordinador {
    int idC, idE; texto dato;
    for i = 1 to N {                     // reparte los N pedidos
        receive pedidos(idC, dato);
        receive libre(idE);
        send trabajo[idE](true, idC, dato);
    }
    for i = 1 to K {                     // después le avisa el fin a cada empleado
        receive libre(idE);
        send trabajo[idE](false, -1, "");
    }
}

Process Empleado[id: 0..K-1] {
    boolean hay; int idC; texto dato;
    send libre(id);
    receive trabajo[id](hay, idC, dato);
    while (hay) {
        send respuesta[idC](resolver(dato));
        send libre(id);
        receive trabajo[id](hay, idC, dato);
    }
}
```

**Claves:**
- Los clientes no cambian: piden una vez y esperan su respuesta.
- ¿Por qué no cuenta cada empleado? Porque ninguno sabe cuántos pedidos le van a tocar a él.
- Si la cantidad es conocida, usá `for` en vez de `while (true)` (tip de la cátedra).

---

## 4. Barrera: "cuando llegaron todos" + entregas por orden

**Cuándo:** "cuando todos los estudiantes llegaron les entrega el enunciado", "corrige de acuerdo con el orden en que se van entregando".

**Ejemplos:** Examen con E estudiantes y un profesor (18/06/2025). Es el mismo problema que se tomó con monitores (01/07/2021), semáforos (08/11/2021) y PMS (Práctica 4 ej. 3c), así que puede volver.

```c
chan llegue();
chan enunciado(texto);
chan entrega(int, texto);
chan nota[E](int);

Process Estudiante[id: 0..E-1] {
    texto enun, examen; int n;
    send llegue();
    receive enunciado(enun);          // se bloquea hasta que llegaron todos
    examen = resolver(enun);
    send entrega(id, examen);         // el canal ordena las entregas
    receive nota[id](n);
}

Process Profesor {
    int idE, n; texto enun, examen;
    for i = 1 to E { receive llegue(); }           // barrera: espera a los E
    enun = generarEnunciado();                    // UNA sola vez
    for i = 1 to E { send enunciado(enun); }      // un mensaje para cada uno
    for i = 1 to E {
        receive entrega(idE, examen);             // por orden de entrega
        n = corregir(examen);
        send nota[idE](n);
    }
}
```

**Claves:**
- **No hay "broadcast":** hay que mandar E mensajes, uno para cada estudiante. Como son todos iguales, alcanza con un canal compartido.
- El enunciado se genera **una sola vez**, antes del `for`. Si queda adentro, cada uno podría recibir uno distinto.
- Con los tres `for` todos los procesos terminan.
- Con **varios profesores** corrigiendo, el canal `entrega` lo leen todos (patrón 0). Si además tienen que terminar, se usa un coordinador (patrón 3).

---

## 5. Coordinador con estado: "va a la caja con menos gente"

**Cuándo:** "el cliente se dirige a la caja donde haya menos personas esperando", "el empleado le indica a qué cabina ir", "asigna una máquina libre".

**Ejemplos:** Banco con 3 cajas y prioridad (08/11/2021 y parciales viejos), Supermercado con 7 cajas (2015), Gimnasio con 3 máquinas (2014), Práctica 4 ej. 2 y 4. No se toma en parciales desde 2021, pero sigue en la práctica.

Como no se puede preguntar cuántos mensajes hay en un canal, **alguien tiene que llevar la cuenta**: un coordinador con un contador por caja, que se entera de las llegadas y de las salidas.

```c
chan pedirCaja(int);                 // idCliente
chan liberarCaja(int);               // idCaja
chan aviso();
chan cajaAsignada[N](int);
chan fila[5](int, texto);            // una fila por caja
chan comprobante[N](texto);

Process Cliente[id: 0..N-1] {
    int idCaja; texto pago, comp;
    send pedirCaja(id);
    send aviso();
    receive cajaAsignada[id](idCaja);
    send fila[idCaja](id, pago);
    receive comprobante[id](comp);
    send liberarCaja(idCaja);
    send aviso();
}

Process Coordinador {
    int cant[5] = ([5] 0);
    int idC, idCaja;
    while (true) {
        receive aviso();
        if not empty(liberarCaja) ->             // primero las salidas: así la cuenta está al día
               receive liberarCaja(idCaja);
               cant[idCaja]--;
        [] empty(liberarCaja) and not empty(pedirCaja) ->
               receive pedirCaja(idC);
               idCaja = posicionDelMinimo(cant);
               cant[idCaja]++;
               send cajaAsignada[idC](idCaja);
        fi
    }
}

Process Caja[id: 0..4] {
    int idC; texto pago;
    while (true) {
        receive fila[id](idC, pago);
        send comprobante[idC](cobrar(pago));
    }
}
```

**Claves:**
- Es el mismo truco del aviso del patrón 2: hay un aviso por cada mensaje (`pedirCaja` o `liberarCaja`), así que siempre hay una guarda verdadera y ningún `receive` se bloquea. Darles prioridad a las salidas es otra vez un `if` no determinístico con guardas excluyentes.
- **Con prioridad en cada caja** (08/11/2021): cada caja tiene dos filas (`filaEsp[5]` y `filaReg[5]`) y su propio aviso (`avisoCaja[5]`), y elige como en el patrón 2.
- Las cajas no comparten nada: cada una lee solo su fila.

---

## Checklist para el parcial

1. **Declará todos los canales** con el tipo de sus mensajes. Si lo indexás, declaralo como arreglo: `chan respuesta[N](texto);`.
2. **Pedidos por un canal compartido** (orden de llegada gratis) y **respuestas por un canal privado** por cliente, con el id dentro del mensaje.
3. **Respondé con el id que recibiste**, no con el id propio del proceso.
4. **Varios servidores que solo atienden:** todos hacen `receive` del mismo canal. No hace falta coordinador.
5. **`empty` solo con un receptor.** Si leen varios y tienen que hacer otra cosa cuando no hay pedidos, usá un coordinador que responda "VACIO".
6. **Prioridad:** un canal por tipo, un **`if` no determinístico** con guardas excluyentes (cada una pide que las de mayor prioridad estén vacías) y un canal de aviso que se manda **después** del pedido. Con `if`/`else` común, se pregunta empezando por la prioridad más baja.
7. **No se puede saber cuántos mensajes tiene un canal.** Si hace falta contar, cuenta un proceso.
8. **"Todos deben terminar":** `for` con la cantidad exacta. Con varios servidores, el coordinador cuenta y manda "fin".
9. **`send` no bloquea:** si el que manda tiene que esperar algo, necesita un `receive` después.
10. **No hay variables compartidas:** ni contadores ni colas globales. El tiempo va con `delay(segundos)`.
