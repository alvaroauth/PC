**Primera Fecha – 18/06/2025 Tema 1**

**Programación Concurrente - Primera fecha de MD - 18/06/2025 - Tema 1**

**1. Resolver con PASAJE DE MENSAJES ASINCRÓNICOS (PMA) el siguiente problema. Hay _E estudiantes_ que rinden un examen final y _un profesor_ que cuando todos los estudiantes han llegado les entrega el enunciado. Luego el profesor va corrigiendo los exámenes y enviando la nota de acuerdo con orden en que se van entregando. Cada alumno realiza el examen, lo entrega y espera a que el profesor le indique la nota. _Nota:_ maximizar la concurrencia; no realizar _busy waiting_; todos los procesos deben terminar.**

**2. Resolver con PASAJE DE MENSAJES SINCRÓNICOS (PMS) el siguiente problema. En un consultorio hay _un médico_ para atender a _15 pacientes_ de acuerdo con el orden de llegada. Cada paciente al llegar espera a que el médico lo atiende y le indique su tratamiento. _Nota:_ existe la función _atender()_ que simula que el médico está atendiendo a un paciente; todos los procesos deben terminar.**

**3. Resolver con ADA el siguiente problema. En una competencia de programadores hay _P participantes_ y _UN coordinador_. El coordinador entrega el problema a resolver a los participantes y recibe las resoluciones para corregir. Cada participante debe conocer el resultado de su trabajo y el orden en que entregó su resolución. _Nota:_ maximizar la concurrencia.**

1.
```
chan barrera (int);
chan enunciado (texto);
chan correccion[0..N-1] (int);
chan entrega (int, texto);

Process Alumno[id:0..N-1]{
	texto enun, res;
	int nota;
	send barrera(1);
	receive enunciado(enun);
	
	res = resolver(enun);
	
	send entrega(id, res);
	receive correccion[id](nota);
}

Process Profesor {
	int aux; texto enun;
	int id, nota; texto res;
	for i := 0 to N-1 do {
		receive barrera(aux);
	}
	for i := 0 to N-1 do {
		enun = generarEnunciado();
		send enunciado(enun);
	}
	for i := 0 to N-1 do {
		receive entrega(id, res);
		nota = corregir(res);
		send correccion[id](nota);
	}
}
```

2.
```
Process Paciente[id:0..14] {
	text consulta, tratamiento;
	consulta = generarConsulta();
	Coordinador!recibirConsulta(id, consulta);
	Medico?pasar();
	Medico?recibirTratamiento(tratamiento);
}

Process Coordinador {
	text con; int idP;
	int cant; Cola c; int aux;
	cant = 0;
	do cant < 15 ; Paciente[*]?recibirConsulta(idP, con) ->
		push(c, idP, con);
		cant++;
	[] not empty(c) ; Medico?puedoAtender() ->
		pop(c, idP, con);
		Medico!consultaNueva(idP, con);
	od
}

Process Medico {
	text con, tratamiento; int idP;
	for i := 1 to 15 do {
		Coordinador!puedoAtender();
		Coordinador?consultaNueva(idP, con);
		Paciente[idP]!pasar();
		atender(idP);
		tratamiento = diagnosticar(con);
		Paciente[idP]!recibirTratamiento(tratamiento);
	}
}
```

3.
```
Procedure Competencia is
	
	Task Coordinador is
		Entry PedirProblema(p: OUT text);
		Entry Resultado(r: IN texto; orden: OUT integer; nota: OUT integer);
	end Coordinador;
	
	Task Type Participante;
	
	vParticipantes: array(1..P) of Participante;
	
	Task Body Coordinador is
		actual: integer := 1;
		pro: texto;
	begin
		pro := generarProblema();
		for i in 1..2*P loop
			select
				accept PedirProblema(p: OUT text) do
					p := pro;
				end PedirProblema;
			or
				accept Resultado(r: IN text; orden: OUT integer; nota: OUT integer) do
					orden := actual;
					nota = generarNota(r);
				end Resultado;
				actual := actual + 1;
			end select
		end loop
	end Coordinador
	
	Task Body Participante is
		orden, nota: integer;
		p, r: texto;
	begin
		Coordinador.PedirProblema(p)
		r := resolver(p);
		Coordinador.Resultado(r, orden, nota);
	end;

Begin
	null;
End Competencia;
```