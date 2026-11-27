**1. Se requiere modelar un puente de un único sentido que soporta hasta 5 unidades de peso. El peso de los vehículos depende del tipo: cada auto pesa 1 unidad, cada camioneta pesa 2 unidades y cada camión 3 unidades. Suponga que hay una cantidad innumerable de vehículos (A autos, B camionetas y C camiones). 
Analice el problema y defina qué tareas, recursos y sincronizaciones serán necesarios/convenientes para resolverlo.

**a. Realice la solución suponiendo que todos los vehículos tienen la misma prioridad.**

**b. Modifique la solución para que tengan mayor prioridad los camiones que el resto de los**
**vehículos.**

```ada
Procedure PuenteParaVehiculos is
	
	Task Puente is
		Entry EntrarAuto;
		Entry EntrarCamioneta;
		Entry EntrarCamion;
		Entry Salir (p: IN integer);
	End Puente;
	
	Task Type Auto;
	Task Type Camioneta;
	Task Type Camion;
	
	vAutos: array (1..A) of Auto;
	vCamionetas: array (1..B) of Camioneta;
	vCamiones: array (1..C) of Camion;
	
	Task Body Puente is
		peso: integer;
	begin
		peso := 0;
		loop
			select 
				when (peso + 1 <= 5) => accept EntrarAuto;
					peso := peso + 1;
			or 
				when (peso + 2 <= 5) => accept EntrarCamioneta;
					peso := peso + 2;
			or 
				when (peso + 3 <= 5) => accept EntrarCamion;
					peso := peso + 3;
			or
				accept Salir(p: IN integer) do
					peso := peso - p;
				end Salir;
			end select;
		end loop;
	end Puente;
	
	Task Body Auto is
	begin
		Puente.EntrarAuto;
		-- Pasar
		Puente.Salir(1);
	end Auto;
	
	Task Body Camioneta is
	begin
		Puente.EntrarCamioneta;
		-- Pasar
		Puente.Salir(2);
	end Camioneta;
	
	Task Body Camion is
	begin
		Puente.EntrarCamion;
		-- Pasar
		Puente.Salir(3);
	end Camion;

Begin
	null;
End PuenteParaVehiculos;
```

b)
```ada
Procedure PuenteParaVehiculos is
	
	Task Puente is
		Entry EntrarAuto;
		Entry EntrarCamioneta;
		Entry EntrarCamion;
		Entry Salir (p: IN integer);
	End Puente;
	
	Task Type Auto;
	Task Type Camioneta;
	Task Type Camion;
	
	vAutos: array (1..A) of Auto;
	vCamionetas: array (1..B) of Camioneta;
	vCamiones: array (1..C) of Camion;
	
	Task Body Puente is
		peso: integer;
	begin
		peso := 0;
		loop
			select 
				when ((peso + 1 <= 5) and (EntrarCamion'count = 0)) => accept EntrarAuto;
					peso := peso + 1;
			or 
				when ((peso + 2 <= 5) and (EntrarCamion'count = 0)) => accept EntrarCamioneta;
					peso := peso + 2;
			or 
				when (peso + 3 <= 5) => accept EntrarCamion;
					peso := peso + 3;
			or
				accept Salir(p: IN integer) do
					peso := peso - p;
				end Salir;
			end select;
		end loop;
	end Puente;
	
	Task Body Auto is
	begin
		Puente.EntrarAuto;
		-- Pasar
		Puente.Salir(1);
	end Auto;
	
	Task Body Camioneta is
	begin
		Puente.EntrarCamioneta;
		-- Pasar
		Puente.Salir(2);
	end Camioneta;
	
	Task Body Camion is
	begin
		Puente.EntrarCamion;
		-- Pasar
		Puente.Salir(3);
	end Camion;

Begin
	null;
End PuenteParaVehiculos;
```

---
**2. Se quiere modelar el funcionamiento de un banco, al cual llegan clientes que deben realizar un pago y retirar un comprobante. Existe un único empleado en el banco, el cual atiende de acuerdo con el orden de llegada.**

**a) Implemente una solución donde los clientes llegan y se retiran sólo después de haber sido atendidos.**

**b) Implemente una solución donde los clientes se retiran si esperan más de 10 minutos para realizar el pago.**

**c) Implemente una solución donde los clientes se retiran si no son atendidos inmediatamente.**

**d) Implemente una solución donde los clientes esperan a lo sumo 10 minutos para ser atendidos. Si pasado ese lapso no fueron atendidos, entonces solicitan atención una vez más y se retiran si no son atendidos inmediatamente.**

a)
```ada
Procedure Banco is
	
	Task Empleado is
			Entry AtenderCliente (p: IN texto; c: OUT texto);
	end Empleado;
	
	Task Type Cliente;
	
	vClientes: array (0..N-1) of Cliente;
	
	Task Body Empleado is
	begin
		loop
			accept AtenderCliente (p: IN texto; c: OUT texto) do
				c := generarComprobante(p);
			end AtenderCliente;
		end loop;
	end Empleado;
	
	Task Body Cliente is
		p, c: texto;
	begin
		Empleado.AtenderCliente(p, c);
	end Cliente;

Begin
	null;
End Banco;
```

b)
```ada
Procedure Banco is
	
	Task Empleado is
			Entry AtenderCliente (p: IN texto; c: OUT texto);
	end Empleado;
	
	Task Type Cliente;
	
	vClientes: array (0..N-1) of Cliente;
	
	Task Body Empleado is
	begin
		loop
			accept AtenderCliente (p: IN texto; c: OUT texto) do
				c := generarComprobante(p);
			end AtenderCliente;
		end loop;
	end Empleado;
	
	Task Body Cliente is
		p, c: texto;
	begin
		select
			Empleado.AtenderCliente(p, c);
		or delay 600.0
			null;
		end select;
	end Cliente;

Begin
	null;
End Banco;
```

c)
```ada
Procedure Banco is
	
	Task Empleado is
			Entry AtenderCliente (p: IN texto; c: OUT texto);
	end Empleado;
	
	Task Type Cliente;
	
	vClientes: array (0..N-1) of Cliente;
	
	Task Body Empleado is
	begin
		loop
			accept AtenderCliente (p: IN texto; c: OUT texto) do
				c := generarComprobante(p);
			end AtenderCliente;
		end loop;
	end Empleado;
	
	Task Body Cliente is
		p, c: texto;
	begin
		select
			Empleado.AtenderCliente(p, c);
		else
			null;
		end select;
	end Cliente;

Begin
	null;
End Banco;
```

d)
```ada
Procedure Banco is
	
	Task Empleado is
			Entry AtenderCliente (p: IN texto; c: OUT texto);
	end Empleado;
	
	Task Type Cliente;
	
	vClientes: array (0..N-1) of Cliente;
	
	Task Body Empleado is
	begin
		loop
			accept AtenderCliente (p: IN texto; c: OUT texto) do
				c := generarComprobante(p);
			end AtenderCliente;
		end loop;
	end Empleado;
	
	Task Body Cliente is
		p, c: texto;
	begin
		select
			Empleado.AtenderCliente(p, c);
		or delay 600.0
			select
				Empleado.AtenderCliente(p, c);
			else 
				null;
			end select;
		end select;
	end Cliente;

Begin
	null;
End Banco;
```

---
**3. Se dispone de un sistema compuesto por 1 central y 2 procesos periféricos, que se comunican continuamente. Se requiere modelar su funcionamiento considerando las siguientes condiciones:**

**• La central siempre comienza su ejecución tomando una señal del proceso 1; luego toma aleatoriamente señales de cualquiera de los dos indefinidamente. Al recibir una señal de proceso 2, recibe señales del mismo proceso durante 3 minutos.**

**• Los procesos periféricos envían señales continuamente a la central. La señal del proceso 1 será considerada vieja (se deshecha) si en 2 minutos no fue recibida. Si la señal del proceso 2 no puede ser recibida inmediatamente, entonces espera 1 minuto y vuelve a mandarla (no se deshecha).**

```ada
Procedue Sistema is
	
	Task Central is
		Entry RecibirProceso1 (s: IN señal)
		Entry RecibirProceso2 (s: IN señal)
	end Central;
	
	Task Proceso1;
	Task Proceso2;
	Task Timer is
		Entry EmpezarTiempo;
	end Timer;
	
	Task Body Central is
		solo2: boolean;
		sAux: señal;
	begin
		solo2 := false; 
		accept RecibirProceso1 (s: IN señal) do
			ProcesarSeñal (s);
		end RecibirProceso1;
		loop
			select
				when (solo2 = false) => accept RecibirProceso1 (s: IN señal)
					sAux := s; -- Para que no se quede trabado
				end RecibirProceso1;
				ProcesarSeñal(sAux);
			or 
				when (FinTimer'count = 0) accept RecibirSeñal2 (s: IN señal) do
					sAux := s;
				end RecibirSeñal2;
				if (not solo2) then 
					Timer.IniciarTimer;
					solo2 := true;
				end if;
				ProcesarSeñal(sAux)
			or
				accept FinTimer;
				solo2 := false;
			end select;
		end loop;
	end Central;
	
	Task Body Proceso1 is
		s: señal
	begin
		loop
			s = generarSeñal()
			select
				Central.RecibirProceso1(s)
			or delay 120.0
				null;
			end select;
		end loop;
	end Proceso1;
	
	Task Body Timer is
	begin
		loop
			accept IniciarTimer do
				null;
			end IniciarTimer;
			delay 180.0;
			Central.FinTimer
		end loop;
	end Timer;
	
	Task Body Proceso2 is
	begin
		s = generarSeñal();
		loop
			select
				Central.RecibirProceso2(s);
				s = generarSeñal();
			else
				delay 60.0;
			end select
		end loop;
	end Proceso2

Begin
	null;
End Sistema;
```

---
