# Programación Concurrente ATIC y Redictado – Primera Fecha – 14/05/2025

> **1.** Resolver con **SEMÁFOROS** el siguiente problema. Se tiene un vector A de 1.000.000 de caracteres, del cual se debe obtener la cantidad de veces que aparecen los caracteres "F" y "C", utilizando 4 procesos Worker. Al terminar todos los procesos deben imprimir la cantidad de veces que aparece cada una de esas dos letras (F y C).
> **Nota:** maximizar concurrencia; únicamente se pueden usar los 4 procesos Worker.

> **2.** Resolver con **SEMÁFOROS** el siguiente problema. Existen B barcos areneros que deben descargar su contenido en una playa. Los barcos se descargan de a uno por vez, y de acuerdo con orden de llegada. Una vez que el barco llegó, espera a que le llegue su turno para comenzar a descargar su contenido, y luego se retira.
> **Nota:** sólo se pueden usar los procesos que representen a los barcos; cada barco descarga sólo una vez; suponga que existe la función `DESCARGAR()` que simula que el barco está descargando su contenido en la playa.

> **3.** Resolver con **MONITORES** el siguiente problema. En una acopiadora de cereales hay 2 empleados, uno para atender a los camiones de maíz y otro para los de girasol. Hay 30 camiones que llegan para descargar su carga (15 de maíz y 15 de girasol); cuando el camión llega, espera hasta que el empleado correspondiente le avise que puede descargar el cereal. Cada empleado hace descargar los camiones que le corresponden de a uno a la vez y de acuerdo con orden de llegada.
> **Nota:** maximizar concurrencia; el camión sabe qué tipo de cereal lleva; todos los procesos deben terminar.

1)
```
char caracteres[1000000];
int divisiones = 1000000 DIV 4;
int totalF = 0, totalC = 0;
sem mutexC = 1;
sem mutexF = 1;
sem mutexT = 1;
int terminaron = 0;
sem informar = 0;

Process Worker[id:0..3]::
	int c = 0, f = 0;
	int ini = divisiones * id;
	int fin = ini + divisiones - 1;
	
	for i := ini to fin do{
		if (caracteres[i] == 'C') c++;
		else f++;
	}
	
	P(mutexF);
	totalF += f;
	V(mutexF);
	P(mutexC);
	totalC += c;
	V(mutexC);
	P(mutexT);
	terminaron++;
	if (terminaron == 4){
		for i := 0 to 3 do V(imprimir);
	}
	V(mutexT);
	P(imprimir);
	Imprimir(totalC, totalF);
```

2)
```
sem mutex = 1;
Cola c;
sem turno[B] = ([B] 0);
bool libre = true;

Process Barco[id:0..B-1]::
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
	else{
		pop(c, sig);
		V(turno[sig]);
	}
	V(mutex);
```

3)
```
Monitor Acopiadora[id:0..1]
	cond entrar;
	cond empleado;
	cond termine;
	int esperando = 0;
	
	procedure pasar(){
		esperando++;
		signal(empleado);
		wait(entrar);
	}
	
	procedure proximo(){
		if (esperando == 0) wait(empleado);
		esperando--;
		signal(entrar);
		wait(termine);
	}
	
	procedure terminar(){
		signal(termine);
	}
End Monitor

Process Camion[id:0..29]::
	text tipo = ...;
	int idA;
	if (tipo == "Maiz") idA = 0;
	else idA = 1;
	Acopiadora[idA].pasar();
	Descargar();
	Acopiadora[idA].terminar();

Process Empleado[id:0..1]::
	for i := 1 to 15 do{
		Acopiadora[id].proximo();
	}
```