# Programación Concurrente ATIC y Redictado – Primera Fecha – 06/05/2026

> 1. Resolver con SEMÁFOROS el siguiente problema. Se debe simular una carrera de F1. Cuando los 22 autos están ubicados en la grilla, el comisario deportivo larga la carrera. Cada auto da 50 vueltas al circuito, y al terminar debe esperar a que el comisario deportivo revise el auto (de acuerdo con el orden en que terminaron) para determinar si está todo correcto, y si es así le indique el puesto en el que terminó, o en caso contrario que quedó descalificado.
> 
> Nota: suponga que existen las funciones `UBICARSE()` y `DAR_VUELTA()` que simulan cuando un auto se ubica en la grilla y cuando da una vuelta al circuito respectivamente; suponga que existe una función `REVISAR(id_auto)` que simula que el comisario deportivo revisa el auto `id_auto`.

> 2. Resolver con MONITORES el siguiente problema. La FIA tiene 3 circuitos diferentes para probar 50 autos de las categorías F1 y F2 (22 de F1 y 28 de F2). Cada auto conoce en qué circuito debe hacer sus pruebas; cuando lo tiene a su disposición lo usa durante 3 hs. En cada circuito no puede haber más de un auto a la vez haciendo sus pruebas, y para usarlos tienen prioridad los de F1 por sobre los de F2 (entre los autos de la misma categoría se respeta el orden de llegada).
> 
> Nota: maximizar la concurrencia; los únicos procesos que se pueden usar son los que representan a los autos; suponga que existe la función `USAR()` que simula el uso del circuito por parte de un auto.

1)
```
sem largar = 0;
sem llegue = 0;
int puesto[22];
sem terminaron = 0;
sem mutex = 1;
sem turno[22] = ([22] 0);
sem revisado[22] = ([22] 0);
Cola c;

Process Auto[id:0..21]{
	int puesto;
	UBICARSE();
	V(llegue);
	P(largar);
	for i := 1 to 50 do{
		DAR_VUELTA();
	}
	
	P(mutex);
	push(c, id);
	V(mutex);
	V(terminado);
	P(revisado[id]);
	puesto = puesto[id];
}

Process Comisario{
	int puesto = 1;
	int sig;
	for i := 0 to 21{
		P(llegue);
	}
	for i := 0 to 21{
		V(largar);
	}
	for i := 0 to 21 do{
		P(terminaron);
		P(mutex);
		pop(c, sig);
		V(mutex);
		if (REVISAR(sig) == false){
			puesto[sig] = -1;
		} else {
			puesto[sig] = puesto;
			puesto++;
		}
		
	 	V(revisado[sig]);
	}
}
```

2)
```
Monitor Circuito[0..2]{
	cond normal;
	cond especial;
	bool libre = true;
	ColaEspecial c;
	
	procedure llegar(id: in int; cate: in int){
		if (libre) libre = false;
		else{
			push(c, id, cate);
			if (cate == 1) wait(especial);
			else wait(noraml);
		}
	}
	
	procedure salir(){
		int sig; int cate;
		if (empty(c)) libre = true;
		else{
			pop(c, sig, cate);
			if (cate == 1) signal(especial)
			else signal(normal)
		}
	}
}

Process Auto[id:0..49]{
	int circ = ...; int cate = ...;
	Circuito[circ].llegar(id, cate);
	USAR();
	Circuito[circ].salir();
}
```
