# Plan de estudio: teórico de promoción (lunes 14/12)

Plan para **sábado 12, domingo 13 y lunes 14 a la mañana**, usando el [Resumen Teorico](Resumen%20Teorico.md) (las referencias tipo §3 son sus secciones).

Como la práctica ya está aprobada, el plan **no repasa cómo resolver ejercicios con semáforos, monitores, PMA, PMS o ADA**: se concentra en las definiciones, en el análisis de códigos de sección crítica, en métricas y en el heartbeat, que es lo que se toma en el teórico. El orden sigue el peso real en los exámenes: **sección crítica (25–30%) y métricas (25–30%) primero**.

Método para cada bloque: leer la sección, **cerrar el resumen y escribir de memoria** las definiciones y códigos, y recién ahí comparar.

---

## Sábado 12: lo que más pesa (≈ 4 h 30)

- [ ] **Bloque 1 · Sección crítica (1 h 30)**: §3.
  - Escribir de memoria las 4 propiedades con su definición textual, si son de seguridad o de vida, y una idea **con palabras** de cómo se rompe cada una.
  - Aprender el checklist de 4 preguntas para analizar un código.
  - Tapar los veredictos y analizar los 9 códigos de las tablas (2025, 2024 y Guaymas). Comparar. Prestar atención a los 🔧: el `turno` de 2025 y la carrera del Admin de 2024 son los que más se prestan a discusión.
- [ ] **Bloque 2 · Soluciones a la SC (1 h)**: §3 y §4.
  - Tabla de soluciones: qué necesita cada una (TS, FA, nada) y qué fairness exige.
  - Escribir de memoria el **coordinador de grano fino** (se tomó en 2022) y el Tie-Breaker de 2 procesos.
  - Barreras: contador, flags y coordinador, árbol, butterfly (log₂ n etapas, distancia 2^(s−1)). Defectos del busy waiting.
- [ ] **Bloque 3 · Métricas (1 h 30)**: §13.
  - Definiciones: Ts, Tp, speedup, eficiencia, S_óptimo con procesadores distintos, Amdahl, escalabilidad, overhead.
  - Hacer **sin mirar** el ejercicio del 09/11/2025 (a, b y c con código). Después el del 16/12/2024 y el del 03/08/2022. Comparar con las resoluciones del resumen.
  - Inventarte uno: cambiá n, P o los tiempos y rehacelo hasta que la receta te salga sola.
- [ ] **Cierre (15 min)**: leer la hoja de último minuto (§14).

## Domingo 13: el resto del programa y simulacro (≈ 7 h)

- [ ] **Bloque 4 · Conceptos y atomicidad (1 h)**: §1 y §2.
  - Concurrencia vs. paralelismo, sincronización (2 tipos y un ejemplo con palabras que use los dos), comunicación (2 tipos), programación distribuida y sus diferencias con memoria compartida.
  - Deadlock (4 condiciones), interferencia, granularidad.
  - Acción atómica, grano fino/grueso, **ASV** con sus ejemplos, las **3 formas de `await`**, seguridad vs. vida, los 3 tipos de **fairness**.
- [ ] **Bloque 5 · Semáforos y monitores (1 h)**: §5 y §6.
  - Generales vs. binarios **definidos con `await`** (escribirlo).
  - SBS, semáforo privado, passing the baton (qué es y para qué sirve).
  - Monitores: cómo se hacen la comunicación y los dos tipos de sincronización; **S&C vs. S&W** (dibujar las 3 colas del monitor); tabla `wait`/`signal` vs. `P`/`V`.
- [ ] **Bloque 6 · Memoria distribuida (1 h 30)**: §7, §8 y §9.
  - Tipos de canal, primitivas de PMA, dualidad monitores ↔ PM, mensajes en centralizado/simétrico/anillo.
  - **PMA vs. PMS**: al menos 2 diferencias de funcionamiento y la ventaja de PMS. Comunicación guardada (éxito, falla, bloqueo).
  - **RPC vs. Rendezvous**: la característica común principal, las diferencias y **las 2 cosas que le faltan a ADA**.
- [ ] **Bloque 7 · Paradigmas y heartbeat (1 h)**: §10.
  - Los 7 paradigmas en una línea cada uno.
  - Escribir **de memoria** el heartbeat de 4 vecinos (máximo) y el de 8 vecinos (máximo y mínimo). Saber justificar la cantidad de rondas (diámetro).
- [ ] **Bloque 8 · Pthreads y MPI (45 min)**: §11 y §12.
  - Mutex y variables condición, y **por qué** la condición necesita el mutex.
  - Los 4 tipos de send, cuál corresponde a PMS y cuál a PMA (con la justificación), colectivas de MPI.
- [ ] **Bloque 9 · Simulacro (1 h 45)**.
  - Hacer el teórico del **09/11/2025** completo con reloj, en papel, sin el resumen (los enunciados están en [Teóricos.md de Dobal](https://github.com/fededobal/pc/blob/main/2026/Promoci%C3%B3n/Te%C3%B3ricos.md)).
  - Corregir con el resumen. Lo que salió mal va a una lista para el lunes.
  - Si sobra tiempo: preguntas 1, 3, 5, 6 y 7 del teórico del 03/08/2022.

## Lunes 14: antes de entrar (≈ 1 h)

- [ ] Leer la hoja de último minuto (§14).
- [ ] Repasar la lista de errores del simulacro.
- [ ] Escribir una vez más las 4 propiedades y la receta de métricas.
- [ ] Nada nuevo: no abrir temas que no viste.

---

## Si te falta tiempo

1. **No negociable**: §3 (sección crítica), §13 (métricas), §14.
2. **Muy probable**: §1 (conceptos), S&C vs. S&W y semáforos binarios (§5 y §6), RPC vs. Rendezvous y ADA (§9), heartbeat (§10).
3. **Puede caer**: PMA vs. PMS (§8), `await` y fairness (§2), Pthreads y send de MPI (§11 y §12).
4. **En diagonal**: scheduling de disco, red de ordenación, odd/even sort, topología de red, firmas de las funciones de MPI y Pthreads.

## Pendiente

- [ ] **Bajar de IDEAS la Teoría 10** (Introducción a la Programación Paralela): no está en el repo y métricas vale hasta un 30%. Comparar sus definiciones con §13.
