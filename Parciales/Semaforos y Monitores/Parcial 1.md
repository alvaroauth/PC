# Programación Concurrente ATIC y Redictado – Primera Fecha – 14/05/2025

> **1.** Resolver con **SEMÁFOROS** el siguiente problema. Se tiene un vector A de 1.000.000 de números, del cual se debe obtener el promedio de sus valores utilizando 10 procesos Worker. Al terminar todos los procesos deben imprimir el resultado.
> **Nota:** maximizar concurrencia; únicamente se pueden usar los 10 procesos Worker.

// PREGUNTAR: Aca si o si hace falta dividirlo? o se puede hacer como lo hice

> **2.** Resolver con **SEMÁFOROS** la siguiente situación. A una acopiadora de cereales llegan 20 camiones que deben descargar su cereal. Los camiones se descargan de a uno por vez, y de acuerdo con orden de llegada. Una vez que el camión llegó, espera a que llegue su turno para comenzar a descargar su cereal.
> **Nota:** sólo se pueden usar procesos que representen a los camiones; cada camión descarga sólo una vez; la descarga del camión se simula por medio de la función `DESCARGAR()` llamada por el camión.

> **3.** Resolver con **MONITORES** el siguiente problema. En una cátedra hay un profesor, un auxiliar y 100 alumnos. Cada alumno continuamente hace consultas que pueden ser de dos tipos: TEÓRICAS o PRÁCTICAS; cada vez que tiene una consulta para hacer se la envía por mail al docente correspondiente, y espera a que este le envíe la respuesta. El profesor sólo atiende consultas TEÓRICAS y el auxiliar sólo consultas PRÁCTICAS; cada uno resuelve sus consultas de acuerdo con orden de llegada.
> **Nota:** maximizar concurrencia; el alumno sabe de qué tipo es cada consulta; los procesos NO deben terminar.

1)
```
int total = 0;
sem mutexT = 1;
int numeros[1000000];
int sig = 0;
sem mutexS = 1;
int terminaron = 0;
sem impri = 0;
double promedio;

Process Worker[id:0..9]::
	int parcial = 0;
	int act;
	P(mutexS);
	while (sig < 1000000){
		act = sig;
		sig++;
		V(mutexS);
		parcial += numeros[act];
		P(mutexS)
	}
	V(mutexS);
	P(mutexT);
	total += parcial;
	terminaron++;
	if (terminaron == 10){
		promedio = total / 1000000;
		for i := 0 to 9 V(impri);
	}
	V(mutexT);
	P(impri);
	Imprimir(promedio)
```

2)
```
bool libre = true;
sem turno[20] = ([20] 0);
sem mutex = 1;
Cola c;

Process Camion[id:0..19]::
	int sig;
	P(mutex);
	if (libre){
		libre = false;
		V(mutex);
	} else {
		push(c, id);
		V(mutex);
		P(turno[id]);
	}
	
	DESCARGAR();
	
	P(mutex);
	if (c.empty()) libre = true;
	else {
		pop(c, sig);
		V(turno[sig]);
	}
	V(mutex);
```

3)
```
Monitor Docente[id:0..1]
	cond fila;
	Cola c;
	cond hayConsulta;
	text respuesta[100];
	
	procedure pedirConsulta(id: in int; con: in text; res: out text){
		push(c, id, con);
		signal(hayConsulta);
		wait(espera);
		res = res[id];
	}
	
	procedure atenderConsulta(id: out int; con: out text){
		if (cola.empty()) wait(hayConsulta);
		pop(c, id, con);
	}
	
	procedure responderConsulta(id: in int; res: in text){
		respuesta[id] = res;
		signal(espera);
	}
End Monitor

Process Docente[id:0..1]::
	text con, res;
	int idAlumno;
	while (true){
		Docente[id].atenderConsulta(id, con);
		res = Responder(con);
		Docente[id].responderConsulta(id, res);
	}
	
Process Alumno[id:0..N-1]::
	text con, res;
	int idDocente;
	while(true){
		con = generarConsulta();
		if (con == "Teorica") Docente[0].pedirConsulta(id, con, res);
		else Docente[1].pedirConsulta(id, con, res);
	}
```