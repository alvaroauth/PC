# Patrones de solución — Rendezvous (ADA)

Patrones que se repiten en los parciales de Memoria Distribuida (MD) y en la Práctica 5, ordenados **de más a menos frecuente, con mucho más peso para lo que se tomó en 2024–2026**.

Fuentes: parciales y recuperatorios 2014–2026 (soluciones oficiales de la cátedra + resoluciones de [MatiasGuaymas/PC](https://github.com/MatiasGuaymas/PC) y [fededobal/pc](https://github.com/fededobal/pc)), Práctica 5 y Explicación Práctica 5.

---

## Resumen de frecuencia

| #   | Patrón                                                                      | 2024–2026 | Total en parciales     | Últimas apariciones                                  |
| --- | --------------------------------------------------------------------------- | --------- | ---------------------- | ---------------------------------------------------- |
| 1   | Prioridades con un entry por tipo + `'count`                                | 4         | ~10                    | 10/11/2025 (los 2 temas), 15/12/2025, 09/12/2024     |
| 2   | Coordinador que reparte y junta resultados (`2*N` select)                   | 4         | ~6                     | 01/12/2025, 18/06/2025, 04/11/2024, 26/06/2024       |
| 3   | Cliente que se cansa / reintenta (`or delay`, `else`, contador de intentos) | 1         | ~7                     | 25/11/2024, 2023, 2022, 2021                         |
| 4   | Administrador de recurso con capacidad (entrar / salir con `when`)          | 1         | 3 + Práctica 5 ej. 1   | 15/12/2025, 13/12/2022                               |
| 5   | Intermediario entre clientes y varios servidores (accept anidado + ids)     | 1         | 2 + Explicación        | 10/06/2026, 01/07/2021                               |
| 6   | Timer ("durante X minutos")                                                 | 0         | Práctica 5 ej. 3 + tips | Pocas veces en parciales, pero es "el caso especial" |

**Tendencia 2024–2026:** prioridades y coordinador reparte/junta son los que más se toman (4 veces cada uno). Los patrones 3, 4 y 5 salieron una vez cada uno, y el último parcial (10/06/2026) tomó el intermediario. Varios enunciados recientes agregan **"todas las tareas deben finalizar"**, así que hay que contar con `for` en vez de `loop` infinito.

---

## 0. Patrón base: cliente–servidor en un solo rendezvous

Todos los demás patrones se construyen sobre este (Explicación ej. 1). **Si el cliente no hace nada entre pedir y recibir, se resuelve todo en el cuerpo del accept** y se devuelve en un parámetro `OUT`.

```ada
Procedure Base is
   Task Servidor is
      Entry Pedido (dato: IN texto; res: OUT texto);
   End Servidor;

   Task Type Cliente;
   clientes: array (1..N) of Cliente;

   Task Body Servidor is
   Begin
      loop                                   -- o "for i in 1..N loop" si deben terminar
         accept Pedido (dato: IN texto; res: OUT texto) do
            res := Resolver(dato);
         end Pedido;
      end loop;
   End Servidor;

   Task Body Cliente is
      res: texto;
   Begin
      Servidor.Pedido("datos", res);
   End Cliente;
Begin
   null;
End Base;
```

- El **orden de llegada** sale gratis: la cola del entry es FIFO.
- Si el trabajo es largo y el servidor puede seguir con otros: copiar los parámetros a variables locales, **salir del accept** y trabajar afuera.

---
## 1. Prioridades con un entry por tipo + `'count`

**Cuándo:** "atiende por orden de llegada **pero con prioridad**" (embarazadas > ancianos > resto, urgencia > internación > ambulatorio, premium > regular, etc.).

**Ejemplos:** Hospital y Aeropuerto (10/11/2025), Maratón (09/12/2024), Cajero con boletas (04/12/2023), Banco premium/regular (2022 y 2021), Negocio (15/07/2021), Venta de entradas (08/11/2021), Explicación ej. 3.

**Un entry por cada nivel de prioridad**. El cliente elige a cuál llamar con un `if`. El servidor usa `when (MasPrioritario'count = 0)` para habilitar los de menor prioridad.

```ada
Task Empleado is
   Entry AtencionAlta  (dato: IN texto; res: OUT texto);
   Entry AtencionMedia (dato: IN texto; res: OUT texto);
   Entry AtencionBaja  (dato: IN texto; res: OUT texto);
End Empleado;

Task Body Cliente is
   prioridad: integer := obtenerPrioridad();
   dato: texto := ...;
   res: texto;
Begin
   if (prioridad = 0) then
      Empleado.AtencionAlta(dato, res);
   elsif (prioridad = 1) then
      Empleado.AtencionMedia(dato, res);
   else
      Empleado.AtencionBaja(dato, res);
   end if;
End Cliente;

Task Body Empleado is
Begin
   for i in 1..P loop                          -- P clientes, cada uno pide 1 vez → termina
      select
         accept AtencionAlta (dato: IN texto; res: OUT texto) do
            res := Resolver(dato);
         end AtencionAlta;
      or
         when (AtencionAlta'count = 0) =>
            accept AtencionMedia (dato: IN texto; res: OUT texto) do
               res := Resolver(dato);
            end AtencionMedia;
      or
         when (AtencionAlta'count = 0) and (AtencionMedia'count = 0) =>
            accept AtencionBaja (dato: IN texto; res: OUT texto) do
               res := Resolver(dato);
            end AtencionBaja;
      end select;
   end loop;
End Empleado;
```

**Claves:**
- <mark style="background: #FF5582A6;">Un solo Entry Pedido(tipo, ...) NO sirve: en el when no se pueden usar los parámetros, y 'count no distingue tipos dentro de una misma cola.</mark>
- <mark style="background: #FF5582A6;">El orden de las alternativas del select no da prioridad: hace falta el when con 'count.</mark>
- La alternativa más prioritaria **no lleva `when`**.
- Si los clientes pueden irse (`or delay` / `else`), igual usar `for i in 1..P` es riesgoso: el `for` contaría atenciones que nunca llegan. En ese caso usar `loop`.

**Variante: recurso limitado (stock de entradas).** Se devuelve un `ok: OUT boolean` desde el cuerpo del accept:

```ada
accept ComprarEspecial (ok: OUT boolean; comp: OUT texto) do
   if (cantEntradas > 0) then
      cantEntradas := cantEntradas - 1;
      ok := true;  comp := GenerarComprobante();
   else
      ok := false;
   end if;
end ComprarEspecial;
```

---
## 2. Coordinador que reparte un dato y junta resultados

**Cuándo:** "un vector / base de datos **distribuido entre N** tareas", "el coordinador envía X a los N y calcula el total / máximo / promedio", "maximizar la concurrencia".

**Ejemplos:** Recomendaciones con 10 motores (01/12/2025), Competencia (18/06/2025), WordCount (04/11/2024), Promedio con 10 workers (26/06/2024), Artículos en 100 sucursales (18/12/2023), Práctica 5 ej. 7 y 8, Explicación ej. 5.

**Idea:** **los workers piden el dato** (no el coordinador lo reparte en orden) y el coordinador atiende `Dato` y `Resultado` **en un mismo select, `2*N` veces**.

```ada
Task Coordinador is
   Entry PedirDato (d: OUT texto);
   Entry Resultado (r: IN integer);
End Coordinador;

Task Type Worker;
workers: array (1..N) of Worker;

Task Body Worker is
   d: texto;
   r: integer;
Begin
   Coordinador.PedirDato(d);
   r := Procesar(d);                  -- afuera del rendezvous: en paralelo
   Coordinador.Resultado(r);
End Worker;

Task Body Coordinador is
   dato: texto := generarDato();
   total: integer := 0;
Begin
   for i in 1..2*N loop
      select
         accept PedirDato (d: OUT texto) do
            d := dato;
         end PedirDato;
      or
         accept Resultado (r: IN integer) do
            total := total + r;               -- o quedarse con el máximo
         end Resultado;
      end select;
   end loop;
End Coordinador;
```

**¿Por qué no "for i: ArrW(i).Dato(x)" y después recibir?** Es aceptable, pero si un worker está demorado frena el reparto a los demás. La cátedra muestra las dos versiones y prefiere la del select.

### Variante repetitiva (el coordinador procesa infinitas consultas)

Se agrega un entry **`Siguiente`** como **barrera**. Sin él, un worker rápido podría pedir el dato de la ronda siguiente antes de que termine la actual.

```ada
Task Body Worker is
Begin
   loop
      Coordinador.PedirDato(d);
      r := Procesar(d);
      Coordinador.Resultado(r);
      Coordinador.Siguiente;            -- espera a que termine la ronda
   end loop;
End Worker;

Task Body Coordinador is
Begin
   loop
      dato := generarDato();
      max := -1;
      for i in 1..2*N loop
         select
            accept PedirDato (d: OUT texto) do d := dato; end PedirDato;
         or
            when (PedirDato'count = 0) =>
               accept Resultado (r: IN integer) do
                  if (r > max) then max := r; end if;
               end Resultado;
         end select;
      end loop;
      for i in 1..N loop
         accept Siguiente;
      end loop;
   end loop;
End Coordinador;
```

---

## 3. Cliente que se cansa o reintenta (`or delay` / `else`)

**Cuándo:** "espera a lo sumo X minutos", "si no es atendido inmediatamente se retira", "vuelve a intentar", "después de K intentos se va".

**Ejemplos:** UP16 pacientes/ansiosos (25/11/2024), Lectores/escritores (13/12/2022), Banco (2022 y 2021), Entradas (08/11/2021), Negocio (15/07/2021), Cotizaciones a 20 APIs (13/11/2023), Práctica 5 ej. 2, 3, 4, 5 y 9, Explicación ej. 2.

El **servidor no cambia**: la lógica está toda en el cliente.

| Enunciado                     | Código                                                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------ |
| Espera a lo sumo X            | `select S.E(...); or delay X; null; end select;`                                           |
| Si no lo atienden ya, se va   | `select S.E(...); else null; end select;`                                                  |
| Reintenta hasta lograrlo      | `while (not ok) loop select S.E(...); ok := true; or delay X; null; end select; end loop;` |
| Reintenta como máximo K veces | ver abajo                                                                                  |

```ada
Task Body Cliente is
   intentos: integer := 0;
   atendido: boolean := false;
Begin
   while (not atendido) and (intentos < 3) loop
      select
         Empleado.Atencion(dato, res);
         atendido := true;
      or delay 600.0                  -- o "else" si es "inmediatamente"
         intentos := intentos + 1;
         caminata();                  -- lo que haga antes de reintentar
      end select;
   end loop;
End Cliente;
```

**Claves:**
- El tiempo va en segundos y como real: `600.0` = 10 minutos.
- En un `select` de entry call va **un solo** llamado y **o** `else` **o** `or delay` (no los dos).
- **Esperar X y después reintentar con el mismo dato**: el `delay` va **adentro** del `else` / `or delay` (Práctica 5 ej. 3 y 5).
- **Reintentar "una vez más"**: se anida otro `select` dentro del `or delay` (Práctica 5 ej. 2d).

---

## 4. Administrador de un recurso con capacidad (entrar / salir)

**Cuándo:** "soporta hasta X unidades", "hay K núcleos", "lectores y escritores", "máquinas compartidas"; los usuarios **usan el recurso afuera del rendezvous**.

**Ejemplos:** Servidor de 128 núcleos (15/12/2025, ¡es el puente de la Práctica 5 ej. 1!), Acceso a BD lectores/escritores (13/12/2022), Práctica 5 ej. 1.

**Idea:** una tarea guarda el estado (peso, núcleos, lectores). Hay **un entry de entrada por tipo**, con `when (hay lugar)`, y uno de **salida** sin `when`. Los accept de entrada **no tienen cuerpo**: solo sincronizan.

```ada
Task Admin is
   Entry EntrarChico;
   Entry EntrarGrande;
   Entry Salir (cant: IN integer);
End Admin;

Task Body Admin is
   ocupado: integer := 0;
Begin
   loop
      select
         when (ocupado + 1 <= MAX) => accept EntrarChico;
                                     ocupado := ocupado + 1;
      or
         when (ocupado + 3 <= MAX) => accept EntrarGrande;
                                     ocupado := ocupado + 3;
      or
         accept Salir (cant: IN integer) do
            ocupado := ocupado - cant;
         end Salir;
      end select;
   end loop;
End Admin;

Task Body UsuarioChico is
Begin
   Admin.EntrarChico;
   -- usa el recurso (afuera del rendezvous: varios a la vez)
   Admin.Salir(1);
End UsuarioChico;
```

- **Con prioridad:** se suma `and (EntrarPrioritario'count = 0)` al `when` de los no prioritarios (se combina con el patrón 1).
- **Lectores/escritores:** el escritor entra con `when (cantLectores = 0)` y los lectores con `when (EntrarEscritor'count = 0)` si el escritor tiene prioridad.
- `Salir` **nunca lleva `when`**, para evitar deadlock.

---

## 5. Intermediario entre clientes y varios servidores (accept anidado + ids)

**Cuándo:** "**varios** empleados / servidores / docentes atienden por orden de llegada; cada pedido lo atiende uno solo". El cliente **no puede llamar a "cualquier servidor libre"**: un entry call va a una tarea concreta.

**Ejemplos:** Consultas con 3 docentes (10/06/2026), Sitio web con 5 servidores (01/07/2021), Explicación ej. 4 (banco con 2 empleados).

**Idea:** un **Coordinador** une a un servidor libre con el siguiente cliente usando **accepts anidados** (no hace falta una cola explícita). El servidor le responde al cliente **por id**, así que el main tiene que repartir los ids.

```ada
Task Coordinador is
   Entry Pedido (dato: IN texto; idC: IN integer);
   Entry Siguiente (dato: OUT texto; idC: OUT integer);
End Coordinador;

Task Type Cliente is
   Entry Identificar (id: IN integer);
   Entry Respuesta (res: IN texto);
End Cliente;
clientes: array (1..N) of Cliente;

Task Type Servidor;
servidores: array (1..S) of Servidor;

Task Body Coordinador is
Begin
   loop
      accept Siguiente (dato: OUT texto; idC: OUT integer) do      -- espera un servidor libre
         accept Pedido (d: IN texto; id: IN integer) do            -- ... y el siguiente cliente
            dato := d;
            idC := id;
         end Pedido;
      end Siguiente;
   end loop;
End Coordinador;

Task Body Servidor is
   d, res: texto;
   idC: integer;
Begin
   loop
      Coordinador.Siguiente(d, idC);
      res := Resolver(d);
      clientes(idC).Respuesta(res);
   end loop;
End Servidor;

Task Body Cliente is
   miId: integer;
   res: texto;
Begin
   accept Identificar (id: IN integer) do
      miId := id;
   end Identificar;
   Coordinador.Pedido("datos", miId);
   accept Respuesta (r: IN texto) do
      res := r;
   end Respuesta;
End Cliente;

Begin                                    -- main: reparte los ids
   for i in 1..N loop
      clientes(i).Identificar(i);
   end loop;
End;
```

**Técnica de ids (sirve en cualquier patrón):** una tarea de un arreglo **no conoce su posición**. Si alguien tiene que llamarla después (`clientes(id).Respuesta`), el main le pasa el id con un entry `Identificar` y la tarea lo guarda en una variable.

---

## 6. Timer: "durante X minutos" (caso especial)

**Cuándo:** "durante 3 minutos solo atiende a…", "por un período fijo". Aparece en la Práctica 5 ej. 3 y los tips de parcial lo marcan como el "caso especial". En los parciales recientes casi no se tomó, pero conviene saberlo.

**Por qué no `or delay`:** el `or delay` mide "a lo sumo X **hasta que llegue algo**" y **se reinicia** cada vez que entrás al select. Para medir un período fijo hace falta otra tarea.

```ada
Task Timer is
   Entry Iniciar;
End Timer;

Task Body Timer is
Begin
   loop
      accept Iniciar;
      delay 180.0;
      Central.FinTiempo;        -- entry de la tarea que quería medir el tiempo
   end loop;
End Timer;

-- en la tarea que mide:
Timer.Iniciar;
fin := false;
while (not fin) loop
   select
      accept RecibirEspecial (...) do ... end RecibirEspecial;
   or
      accept FinTiempo;
      fin := true;
   end select;
end loop;
```

⚠️ **Nunca llamar `Timer.Iniciar` mientras el Timer está contando**: el Timer después llama a `Central.FinTiempo` y las dos tareas quedan esperándose (deadlock).

---

## Checklist para el parcial

1. **No hay variables compartidas.** Todo estado vive en una tarea y se comunica por rendezvous.
2. **¿La decisión de atender depende de quién pide?** Entonces van entries distintos, no un parámetro.
3. **¿El que llama solo espera la respuesta?** Resolvé en el cuerpo del accept con `OUT` (1 sola comunicación).
4. **¿Trabajo largo?** Copiá los parámetros a variables y trabajá **afuera** del accept.
5. **Prioridad:** usá `when (Otro'count = 0)`, porque el orden del select no importa.
6. **"Todas las tareas deben terminar":** usá `for` con la cantidad exacta de atenciones (`P`, `2*N`), no `loop`.
7. **Varios servidores:** usá un coordinador con accept anidado, más ids repartidos por el main.
8. **Maximizar concurrencia:** que **el trabajador pida** el dato (y no que el jefe reparta en orden).
9. Sintaxis: el `end` del accept lleva el nombre del entry, `:=` para asignar, `end select;`, delays en segundos reales (`600.0`), comentarios con `--`.
10. ❌ `when (E'count > 0) => accept E;` no aporta nada (y puede generar busy waiting).
