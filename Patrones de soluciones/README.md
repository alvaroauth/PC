# Patrones de soluciones

Resumen de los patrones más comunes por tema, ordenados de más a menos frecuente en parciales y prácticas, con más peso para lo que se tomó en 2024–2026. Cada tema tiene su archivo con la explicación, las plantillas de código y un checklist para el parcial. Todos los ejercicios de las explicaciones prácticas están cubiertos por algún patrón.

# Memoria compartida (MC)

## Semáforos — [Semaforos.md](Semaforos.md)

0. **Base: sección crítica mínima**: en el `mutex` va solo lo que toca lo compartido (los caramelos de la Explicación).
1. **Workers colaborativos**: "W workers procesan colaborativamente": bolsa de tareas (cola compartida, `empty` + `pop` en la misma SC) o vector repartido por id, y al final "el último informa" o "todos imprimen" (barrera).
2. **Cliente–servidor con cola compartida**: mutex de la cola, contador `pedidos = 0` y semáforos privados `espera[N]` con `resultados[N]`. Variantes: varios servidores, Timer, servidores que se turnan con un reloj.
3. **Recurso de a uno por orden de llegada sin coordinador (passing the baton)**: `libre` + cola + privados, pasando el turno sin liberar. Variantes: prioridad, repositor, T recursos, orden por ID.
4. **Barrera**: contador + mutex + un `V` por proceso; con un proceso que espera a todos; por grupos.
5. **Un proceso que habilita de a uno (la abuela)**: privados + `listo` para sincronizar el inicio y el fin de cada turno.
6. **Productor / consumidor con buffer limitado**: `vacio = P`, `lleno = 0` y un mutex por lado.

**Tendencia:** desde 2025 cada tema trae workers colaborativos junto con passing the baton ("sólo los procesos X") o un cliente–servidor de un solo servidor.

## Monitores — [Monitores.md](Monitores.md)

Primero hay que decidir si el monitor **es** el recurso (sin orden) o **administra** el acceso (con orden, prioridad o ID).

1. **Recurso de a uno: orden de llegada y prioridad (passing the condition)**: `libre` + contador `esperando`; con prioridad, cola ordenada + `cond espera[N]` privadas.
2. **Cliente–servidor con un monitor Admin**: cola, `res[N]`, `cond` privadas y el servidor como proceso que resuelve afuera. Variantes: un monitor por servidor, darle paso al cliente, hacer otra cosa si no hay pedidos.
3. **Barrera**: contador + `signal_all`; la actividad conjunta en un solo lugar; grupos por orden de llegada o conocidos.
4. **Varios empleados con una sola fila**: monitor Banco + un monitor Escritorio por empleado, con `listo` para no perder el `signal`.

**Tendencia:** prioridad por edad o antigüedad con solo procesos persona (misma solución oficial en 2025 y 2026) o cliente–servidor con Admin; en 05/10/2026 volvió la barrera por grupos.

# Memoria distribuida (MD)

## PMA (Pasaje de Mensajes Asincrónicos) — [PMA.md](PMA.md)

0. **Base: canal compartido + canal privado de respuesta**: "N clientes atendidos por orden de llegada por el primer empleado libre". El canal ya es la cola, y con varios empleados no hace falta coordinador.
1. **"Si no hay pedidos, hace otra cosa"**: con un empleado, `if (not empty) ... else delay`; con varios, un coordinador que responde "VACIO".
2. **Prioridades**: un canal por tipo, `if` no determinístico con guardas excluyentes sobre `empty` (con `if`/`else` común, preguntando desde la prioridad más baja) y un canal de aviso (que se manda después del pedido) para no hacer busy waiting.
3. **"Todos los procesos deben terminar"**: `for` con la cantidad exacta; con varios empleados, un coordinador cuenta y manda "fin".
4. **Barrera "cuando llegaron todos"**: el examen; recibir E avisos, mandar E enunciados y corregir por orden de entrega.
5. **Coordinador con estado**: "va a la caja con menos gente"; el coordinador lleva un contador por caja (no se toma desde 2021).

**Tendencia:** en 2025 se tomó cuatro veces la misma boletería cambiando una condición (infinito, deben terminar, tareas administrativas con 1 y con 5 empleados).

## PMS (Pasaje de Mensajes Sincrónicos) — [PMS.md](PMS.md)

Primero hay que decidir el orden: sin orden → `[*]`; por ID → `for i`; por orden de llegada → cola en un proceso intermedio.

0. **Base: comunicación directa**: `Servidor!pedido(id, dato)` y `Cliente[*]?pedido(...)`; no respeta el orden de llegada.
1. **Orden de llegada con coordinador y cola**: los servidores piden trabajo (`listo`) y la guarda `not empty(cola)` los hace esperar.
2. **Recurso de a uno por orden de llegada**: pedir, usar, liberar; un admin con `libre` y una cola.
3. **Orden por ID**: `for i: Proc[i]?...`; no hace falta cola.
4. **Barrera**: recibir a todos con `[*]` y después avisarle a cada uno por índice.
5. **Buffer**: el que manda no tiene que esperar; un proceso en el medio siempre listo para recibir (Explicación y Práctica).

**Tendencia:** la cátedra alterna la misma historia por orden de llegada y por ID (el médico en 2024–2025, la bicicleta en 10/11/2025).

## Rendezvous (ADA) — [Rendezvous.md](Rendezvous.md)

1. **Prioridades con un entry por tipo + `'count`**: "atiende por orden de llegada pero con prioridad" (embarazadas > ancianos > resto, premium > regular).
2. **Coordinador que reparte un dato y junta resultados**: datos distribuidos entre N tareas; los workers piden el dato y el coordinador atiende `2*N` veces en un select (con barrera `Siguiente` si se repite).
3. **Cliente que se cansa o reintenta**: "espera a lo sumo X" (`or delay`), "si no lo atienden inmediatamente se va" (`else`), "reintenta K veces".
4. **Administrador de recurso con capacidad**: "soporta hasta X unidades / K núcleos", entries de entrada con `when (hay lugar)` y un `Salir` siempre abierto.
5. **Intermediario entre clientes y varios servidores**: varios empleados atienden por orden de llegada; coordinador con accept anidado + ids repartidos por el main.
6. **Timer**: "durante X minutos solo atiende a…"; tarea aparte que avisa cuando pasó el tiempo.
