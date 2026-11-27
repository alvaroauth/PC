**Parcial – 13/12/2022**

**1. Resolver con Pasaje de Mensajes Sincrónicos (PMS) el siguiente problema. En un comedor estudiantil hay _un horno microondas_ que debe ser usado por _E estudiantes_ de acuerdo con el orden de llegada. Cuando el estudiante accede al horno, lo usa y luego se retira para dejar al siguiente. _Nota:_ cada Estudiante usa sólo una vez el horno.**

**2. Resolver con ADA el siguiente problema. Se debe controlar el acceso a una base de datos. Existen _L procesos Lectores_ y _E procesos Escritores_ que trabajan indefinidamente de la siguiente manera:**
- **_Escritor:_ intenta acceder para escribir, si no lo logra inmediatamente, espera 1 minuto y vuelve a intentarlo de la misma manera.**
- **_Lector:_ intenta acceder para leer, si no lo logra en 2 minutos, espera 5 minutos y vuelve a intentarlo de la misma manera.**

**Un proceso Escritor podrá acceder si no hay ningún otro proceso usando la base de datos; al acceder escribe y sale de la BD. Un proceso Lector podrá acceder si no hay procesos Escritores usando la base de datos; al acceder lee y sale de la BD. Siempre se le debe dar prioridad al pedido de acceso para escribir sobre el pedido de acceso para leer.**

1.
```
Process Estudiante[id:0..E-1]{
	Coordinador!llegue(id);
	Coordinador?pasar();
	usarMicroondas();
	Coordinador!termine();
}

Process Coordinador {
	Cola c; bool libre = true;
	int idPl int cant = 0, fin = 0;
	do cant < P ; Estudiante[*]?llegue(idP) ->
		if (libre) {
			libre = false;
			Estudiante[idP]!pasar();
		}
		else push(c, idP);
		cant ++;
	[] fin < P ; Estudiante[*]?termine() ->
		if (empty(c)) libre = true;
		else {
			pop(c, idP);
			Estudiante[idP]!pasar();
		}
		fin++;
	od
}
```

2.
```
Procedure BaseDeDatos is

	Task Type Lector;
	Task Type Escritor;
	
	Task Coordinador is
		Entry EntrarEscritor;
		Entry EntrarLector;
		Entry Salir(cod: IN integer);
	End Coordinador;

	vLec: array (1..L) of Lector;
	vEsc: array (1..E) of Escritor;
	
	Task Body Escritor is
	begin
		loop
			select
				Coordinador.EntrarEscritor();
				-- Escribir BD
				Coordinador.salir(1);
			else
				delay 60.0;
			end select;
		end loop
	end Escritor;
	
	Task Body Lector is
	begin
		loop
			select
				Coordinador.EntrarLector();
				-- Leer BD
				Coordinador.salir(2);
			or delay 120.0;
				delay 300.0;
			end select;
		end loop;
	end Lector;
	
	Task Body Coordinador is
		r, w: integer;
	begin
		r := 0;
		w := 0;
		loop
			select
				when (r = 0) and (w = 0) =>
					accept EntrarEscritor();
					w := w + 1;
			or
				when (w = 0) and (EntrarEscritor'count = 0) =>
					accept EntrarLector();
					r := r + 1;
			or
				accept Salir (cod: IN integer) do
					if (cod = 1) then w := w - 1;
					else r := r - 1;
					end if;
				end Salir;
			end select;
		end loop;
	end Coordinador;
	
Begin
	null;
End BaseDeDatos;
```
