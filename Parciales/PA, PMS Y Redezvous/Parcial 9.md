**Segunda Fecha – 26/06/2024 ATIC**

**Programación Concurrente ATIC/Redictado - Segunda fecha de MD - 26/06/2024**

**1. Resolver con PASAJE DE MENSAJES ASINCRÓNICOS (PMA) el siguiente problema. En una oficina hay _un empleado_ para atender a _N personas_ que vienen a realizar un trámite. Cada persona espera a que el empleado atienda su trámite y le dé el resultado. Cuando el empleado está libre atiende el siguiente pedido pendiente, y si no hay ninguno lee un libro por 5 minutos. _Nota:_ existe la función _resolverTramite(solicitud)_ que simula que el empleado está resolviendo el trámite de una persona; todos los procesos deben terminar.**

**2. Resolver con ADA el siguiente problema. Se debe calcular el valor promedio de un vector de 1.000.000 números enteros distribuido entre _10 procesos Worker_ (cada Worker tiene un vector de 100.000 números). Además, hay un _Coordinador_ que realiza el cálculo de este promedio. _Nota:_ maximizar la concurrencia; este cálculo se hace una sola vez.**

1.
```
chan solicitudes(int, text);
chan resultados[N](text);

Process Empleado {
	text s, t;
	int idP;
	int cant;
	cant = 0;
	while (cant < N) {
		if (not empty(solicitudes)){
			receive solicitudes(idP, s);
			t = resolverTramite(s);
			send resultados[idP](t);
			cant++;
		}
		else {
			delay(300);
		}
	}
}

Process Persona[id:0..N-1]{
	text s, t;
	s = generarSolicitud();
	send solicitudes(id, s);
	receive resultados[id](t);
}
```

2.
```
Procedure Promedio is

	Task Coordinador is
		Entry RecibirSuma (s: IN integer);
	end Coordinador;

	Task Type Worker;

	vWorker: array (1..10) of Worker;

	Task Body Coordinador is
		aux: integer;
		total: integer := 0;
		prom: Float;
	begin
		for i in 1..10 loop
			accept RecibirSuma (s: IN integer) do
				aux := s;
			end RecibirSuma;
			total := total + aux;
		end loop;
		prom := total / 1000000.0;
	end Coordinador;

	Task Body Worker is
		vec: array (1..100000) of integer;
		suma: integer := 0;
	begin
		vec := getVector();
		for i in 1..100000 loop
			suma := suma + vec(i);
		end loop;
		Coordinador.RecibirSuma(suma);
	end Worker;

Begin
		null;
End Promedio;
```