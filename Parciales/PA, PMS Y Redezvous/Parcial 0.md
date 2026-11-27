**Primera Fecha – 10/06/2026 – Tema 2**

**1. Resolver con PASAJE DE MENSAJES ASINCRÓNICOS (PMA) el siguiente problema. Existe un servidor que resuelve pedidos de análisis de similitud de secuencias de ADN de C clientes diferentes. Cada cliente realiza sucesivos pedidos (enviando 2 strings con las secuencias a analizar) y esperando el resultado, los pedidos pueden ser de diferentes prioridades (ALTA, MEDIA o BAJA). El servidor atiende los pedidos de acuerdo con la prioridad (y entre pedidos de una misma prioridad sigue el orden de llegada), devolviendo el resultado al cliente correspondiente (un número que indica el grado de similitud de las 2 secuencias); cada vez que no hay pedidos para resolver el servidor se duerme por 10 minutos. Nota: suponga que existe una función Analizar(sec1, sec2) que retorna un entero con el resultado del análisis; el cliente determina la prioridad de cada pedido.**

**2. Resolver con ADA el siguiente problema. Existen 3 docentes que atienden consultas online de E estudiantes diferentes. Cada estudiante realiza sucesivos pedidos para ser atendido por algún docente, enviando un texto con la consulta y esperando la respuesta. Los docentes atienden los pedidos de acuerdo con el orden en que se realizaron las consultas, devolviendo la respuesta al estudiante correspondiente. Nota: suponga que existe una función AtenderConsulta(cons) que retorna un texto con la respuesta a la consulta; cada consulta cuando le llegue su turno debe ser atendida por el primer docente que esté disponible.**

1.
```
chan alta  (int, string);
chan media (int, string);
chan baja  (int, string);
chan resultado[C](int);

Process Cliente[id:0..C-1]{
	int prio, res;
	string sec;
	prio = obtenerPrioridad();
	sec = obtenerSecuencia;
	if (prio == 0)
		send alta(id, sec);
	else if (prio == 1)
		send media(id, sec);
	else 
		send baja(id, sec);
	receive resultado[id](res);
}

Process Servidor {
	string[C] visto(C, "VACIO");
	int idC, string sec;
	int res;
	while (true) {
		if (not empty(alta)) ->
			receive alta(idC, sec1, sec2);
			res = Analizar(sec1, sec2);
			send resultados[idC](res);
		[] (empty(alta) and not empty(media)) ->
			receive media(idC, sec1, sec2);
			res = Analizar(sec1, sec2);
			send resultados[idC](res);
		[] (empty(alta) and empty(media) and not empty(baja)) ->
			receive baja(idC, sec1, sec2);
			res = Analizar(sec1, sec2);
			send resultados[idC](res);
		[] (empty(alta) and empty(media) and empty(baja)) ->
			delay (600);
		}
	}
}
```

2.
```
Procedure Consultas is

	Task Coordinador is
		Entry DocenteLibre(idE: OUT integer; c: OUT texto);
		Entry Consulta(id: IN integer; con: IN texto)
	End Coordinador;
	
	Task Type Docente;
	
	Task Type Estudiante is
		Entry Identificar(miId: IN integer);
		Entry Respuesta(res: IN texto);
	End Estudiante;
	
	vEstudiantes: array (1..E) of Estudiante;
	vDocentes: array (1..5) of Docente;
	
	Task Body Estudiante is
		con, r: texto;
		id: integer;
		c: Cola;
	begin
		accept Identificar(miId: IN integer) do
			id := miId;
		end Identificar;
		loop
			con := generarConsulta();
			Coordinador.Consulta(id, con);
			accept Respuesta (res: IN texto) do
				r := res;
			end Respuesta;
			push(c, r);
		end loop;
	end Estudiante;
	
	Task Body Coordinador is
	begin
		loop
			accept DocenteLibre(idE: OUT integer; c: OUT texto) do
				accept Consulta(id: IN integer; con: IN texto) do
					idE := id;
					c := con;
				end Consulta;
			end DocenteLibre;
		end loop;
	end Coordinador;
	
	Task Body Docente is
		idE: integer;
		con, res: texto;
	begin
		loop
			Coordinador.DocenteLibre(idE, con);
			res := AtenderConsulta(con);
			vEstudiantes(idE).Respuesta(res);
		end loop;
	end Docente;
	
Begin
	for i in 1..E loop
		vEstudiantes(i).Identificar(i);
	end loop;
End Consultas;