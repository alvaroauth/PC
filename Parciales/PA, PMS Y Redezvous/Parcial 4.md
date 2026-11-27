**Parcial – 09/12/2024**

**1. Existe _un médico_ que debe auditar los estudios médicos de _15 pacientes_ que tienen un turno asignado con él. Los pacientes son atendidos de a uno por vez (nunca hay dos pacientes al mismo tiempo en el consultorio) y el orden de atención lo define su ID (1..15). El proceso de atención consiste en que el paciente entrega el estudio y el médico le responde con el resultado luego de revisarlo. Implemente un programa que permita resolver el problema anterior usando PMS. _Notas:_ la función _obtenerEstudio()_ retorna el estudio a revisar para el paciente que la invoca; la función _revisarEstudio(estudio)_ retorna el resultado de revisar el estudio recibido como entrada.**

**2. La UNLP está organizando su maratón anual y _P personas_ que deben pasar a retirar su remera y chip antes de la carrera. Para ello, los corredores deben dirigirse al edificio de Rectorado, donde habrá _un organizador_ que los atenderá. Los corredores son atendidos de acuerdo con el orden de llegada, teniendo prioridad los corredores ancianos sobre los jóvenes y adultos. Adicionalmente, los corredores con discapacidad tienen prioridad sobre todos los anteriores. Para ser atendidos, los corredores entregan su DNI al organizador, quien como respuesta les entrega la remera oficial y el chip asociado. Implemente un programa que permita resolver el problema anterior usando ADA. _Notas:_ para conocer su prioridad, cada corredor puede llamar a la función _obtenerPrioridad()_, la cual retorna 0 si la persona tiene alguna discapacidad, 1 si es anciana, o 2 en otro caso; las funciones _obtenerRemera(dni)_ y _obtenerChip(dni)_ retornan la remera y el chip asociado para el DNI recibido como entrada, respectivamente; la función _obtenerDNI()_ retorna el DNI para el corredor que la invoca; todas las tareas deben terminar.**

1.
```
Process Paciente [id:1..15] {
	text estudio = obtenerEstudio();
	text res;
	Medico!atencion(estudio);
	Medico?resultados(res);
}

Process Medico {
	text estudio, res;
	for i := 1 to 15 {
		Paciente[i]?atencion(estudio);
		res = revisarEstudio(estudio);
		Paciente[i]!resultados(res);
	}
}
```

2.
```
Procedure Maraton is
	
	Task Organizador is
		Entry ObtenerElementosD(dni: IN integer; r: OUT remera; c: OUT chip);
		Entry ObtenerElementosA(dni: IN integer; r: OUT remera; c: OUT chip);
		Entry ObtenerElementosJ(dni: IN integer; r: OUT remera; c: OUT chip);
	end Organizador;
	
	Task Type Persona;
	
	vPersonas: array (1..P) of Persona;
	
	Task Body Organizador is
	begin
		for i in 1..P loop
			select
				accept ObtenerElementosD(dni: IN integer; r: OUT remera; c: OUT chip) do
					r := obtenerRemera(dni);
					c := obtenerChip(dni);
				end ObtenerElementosD;
			or
				when (ObtenerElementosD'count = 0) =>
					accept ObtenerElementosA(dni: IN integer; r: OUT remera; c: OUT chip) do
						r := obtenerRemera(dni);
						c := obtenerChip(dni);
					end ObtenerElementosA;
			or
				when (ObtenerElementosD'count = 0 and ObtenerElementosA'count = 0) =>
					accept ObtenerElementosJ(dni: IN integer; r: OUT remera; c: OUT chip) do
						r := obtenerRemera(dni);
						c := obtenerChip(dni);
					end ObtenerElementosJ;
			end select;
		end loop;
	end Organizador;
	
	Task Body Persona is
		c: chip;
		r: remera;
		dni: integer;
		prio: integer;
	begin
		dni := obtenerDNI();
		prio := obtenerPrioridad();
		if (prio = 0) then
			Organizador.ObtenerElementosD(dni, r, c);
		elsif (prio = 1) then
			Organizador.ObtenerElementosA(dni, r, c);
		else
			Organizador.ObtenerElementosJ(dni, r, c);
		end if;
	end Persona;
	
Begin
	null;
End Maraton;
```