# Patrones de soluciones

Resumen de los patrones más comunes por tema, ordenados de más a menos frecuente en parciales y prácticas. Cada tema tiene su archivo con la explicación y las plantillas de código.

## Rendezvous (ADA) — [Rendezvous.md](Rendezvous.md)

1. **Prioridades con un entry por tipo + `'count`**: "atiende por orden de llegada pero con prioridad" (embarazadas > ancianos > resto, premium > regular).
2. **Coordinador que reparte un dato y junta resultados**: datos distribuidos entre N tareas; los workers piden el dato y el coordinador atiende `2*N` veces en un select (con barrera `Siguiente` si se repite).
3. **Cliente que se cansa o reintenta**: "espera a lo sumo X" (`or delay`), "si no lo atienden inmediatamente se va" (`else`), "reintenta K veces".
4. **Administrador de recurso con capacidad**: "soporta hasta X unidades / K núcleos", entries de entrada con `when (hay lugar)` y un `Salir` siempre abierto.
5. **Intermediario entre clientes y varios servidores**: varios empleados atienden por orden de llegada; coordinador con accept anidado + ids repartidos por el main.
6. **Timer**: "durante X minutos solo atiende a…"; tarea aparte que avisa cuando pasó el tiempo.
