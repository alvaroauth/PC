**1. Existen N personas que deben ser chequeadas por un detector de metales antes de poder ingresar al avión. 
a. Analice el problema y defina qué procesos, recursos y semáforos/sincronizaciones serán necesarios/convenientes para resolverlo. 
b. Implemente una solución que modele el acceso de las personas a un detector (es decir, si el detector está libre la persona lo puede utilizar; en caso contrario, debe esperar). 
c. Modifique su solución para el caso que haya tres detectores. 
d. Modifique la solución anterior para el caso en que cada persona pueda pasar más de una vez, siendo aleatoria esa cantidad de veces.**
a)
El problema en este caso seria la posibilidad de que dos personas quieran usar el detector a la vez. Los recursos necesarios son el detector de metales mismo. El semaforo seria para sincronizar el uso del detector. Antes de entrar se bloquea y despues de slair se desbloquea. Los procesos son las personas, los detectores son recursos que no tienen comportamiento

b)
```
sem mutex = 1;

Process Persona[id: 0..N-1]::
	P(mutex);
	// pasar por el detector
	V(mutex);
```

c)
```
sem detectores = 3;

Process Persona[id: 0..N-1]::
	P(detectores);
	// pasar por el detector
	V(detectores);
```

d)
```
sem detectores = 3;

Process Persona[id: 0..N-1]::
	int cant = rand(k-1) + 1;
	for i = 1 to cant{
		P(detectores);
		// pasar por el detector
		V(detectores);	
	}
```

---
**2. Un sistema de control cuenta con 4 procesos que realizan chequeos en forma colaborativa. Para ello, reciben el historial de fallos del día anterior (por simplicidad, de tamaño N). De cada fallo, se conoce su número de identificación (ID) y su nivel de gravedad (0=bajo, 1=intermedio, 2=alto, 3=crítico). Resuelva considerando las siguientes situaciones: 
a) Se debe imprimir en pantalla los ID de todos los errores críticos (no importa el orden). 
b) Se debe calcular la cantidad de fallos por nivel de gravedad, debiendo quedar los resultados en un vector global. 
c) Ídem b) pero cada proceso debe ocuparse de contar los fallos de un nivel de gravedad determinado.**
```
Fallo fallos[0..N-1];
int siguiente = 0;
sem mutexS = 1;
sem mutexI = 1;
int cantF[0..3] = ([4] 0);
sem vsem [0..3] = ([4] 1);

Process proceso[id: 0..3]::
	int contLocal [0..3] = ([4] 0);
	int act;
	P(mutexS);
	while (siguiente != N){
		act = siguiente;
		siguiente++;
		V(mutexS);
		if (fallos[act].gravedad == 3){
			P(mutexI);
			imprimir(fallos[act].ID);
			V(mutexI);
		}
		contLocal[fallos[act].gravedad]++;
		P(vsem[fallos[act].gravedad]);
		cantF[fallos[act].gravedad]++;
		V(vsem[fallos[act].gravedad]);
		P(mutexS);
	}
	V(mutexS);
```

---
**3. Un sistema operativo mantiene 5 instancias de un recurso almacenadas en una cola. Además, existen P procesos que necesitan usar una instancia del recurso. Para eso, deben sacar la instancia de la cola antes de usarla. Una vez usada, la instancia debe ser encolada nuevamente para su reúso.**
```
Cola c;
sem mutex = 1;
sem recursos = 5;

Process proceso[id: 0..P-1]::
	Recurso r;
	while (true){
		P(recursos);
		P(mutex);
		r = desencolar(c);
		V(mutex);
		r.usar();
		P(mutex);
		encolar(c, r);
		V(mutex);
		V(recursos);
	}
```

---
**4. Suponga que existe una BD que puede ser accedida por 6 usuarios como máximo al mismo tiempo. Además, los usuarios se clasifican como usuarios de prioridad alta y usuarios de prioridad baja. Por último, la BD tiene la siguiente restricción: 
• no puede haber más de 4 usuarios con prioridad alta al mismo tiempo usando la BD. 
• no puede haber más de 5 usuarios con prioridad baja al mismo tiempo usando la BD. Indique si la solución presentada es la más adecuada. Justifique la respuesta.**

```
Var
	total: sem := 6;
	alta: sem := 4;
	baja: sem := 5;

Process Usuario-Alta [I:1..L]::
{
	P(total);
	P(alta);
	//usa la BD
	V(total);
	V(alta);
}

Process Usuario-Baja [I:1..K]::
{
	P(total);
	P(baja);
	//usa la BD
	V(total);
	V(baja);
}
```

P(Total) y P(alta)/P(baja) deberian ir al reves

---
**5. En una empresa de logística de paquetes existe una sala de contenedores donde se preparan las entregas. Cada contenedor puede almacenar un paquete y la sala cuenta con capacidad para N contenedores. Resuelva considerando las siguientes situaciones: 
a) La empresa cuenta con 2 empleados: un empleado Preparador que se ocupa de preparar los paquetes y dejarlos en los contenedores; un empleado Entregador que se ocupa de tomar los paquetes de los contenedores y realizar las entregas. Tanto el Preparador como el Entregador trabajan de a un paquete por vez. 
b) Modifique la solución a) para el caso en que haya P empleados Preparadores. 
c) Modifique la solución a) para el caso en que haya E empleados Entregadores. 
d) Modifique la solución a) para el caso en que haya P empleados Preparadores y E empleados Entregadores.**

a)
```
sem cant = 0;
sem libres = N;
int ult = 0;
int pri = 0;
int[] Buffer = int[N];

Process Preparador::
	while (true){
		// Preparar Paquete
		P(libres);
		Buffer[ult] = elem;
		ult = (ult + 1) mod N;
		V(cant);
	}
	
Process Entregador::
	Elemento e;
	while (true){
		P(cant);
		e = Buffer[pri]
		pri = (pri + 1) mod N;
		V(libres);
		// Usar elemento
	}
```

b)
```
sem cant = 0;
sem libres = N;
sem mutex = 1;
int ult = 0;
int pri = 0;
int[] Buffer = int[N];

Process Preparador[id: 0..P-1]::
	while (true){
		// Preparar Paquete
		P(libres);
		P(mutex);
		Buffer[ult] = elem;
		ult = (ult + 1) mod N;
		V(mutex);
		V(cant);
	}
	
Process Entregador::
	Elemento e;
	while (true){
		P(cant);
		e = Buffer[pri]
		pri = (pri + 1) mod N;
		V(libres);
		// Usar elemento
	}
```

c)
```
sem cant = 0;
sem libres = N;
sem mutex = 1;
int ult = 0;
int pri = 0;
int[] Buffer = int[N];

Process Preparador::
	while (true){
		// Preparar Paquete
		P(libres);
		Buffer[ult] = elem;
		ult = (ult + 1) mod N;
		V(cant);
	}
	
Process Entregador[id: 0..E-1]::
	Elemento e;
	while (true){
		P(cant);
		P(mutex);
		e = Buffer[pri]
		pri = (pri + 1) mod N;
		V(mutex)
		V(libres);
		// Usar elemento
	}
```

d)
```
sem cant = 0;
sem libres = N;
sem mutexP = 1, mutexE = 1;
int ult = 0;
int pri = 0;
int[] Buffer = int[N];

Process Preparador[id: 0..P-1]::
	while (true){
		// Preparar Paquete
		P(libres);
		P(mutexP);
		Buffer[ult] = elem;
		ult = (ult + 1) mod N;
		V(mutexP);
		V(cant);
	}
	
Process Entregador[id: 0..E-1]::
	Elemento e;
	while (true){
		P(cant);
		P(mutexE);
		e = Buffer[pri]
		pri = (pri + 1) mod N;
		P(mutexE)
		V(libres);
		// Usar elemento
	}
```

---
**6. Existen N personas que deben imprimir un trabajo cada una. Resolver cada ítem usando semáforos: 
a) Implemente una solución suponiendo que existe una única impresora compartida por todas las personas, y las mismas la deben usar de a una persona a la vez, sin importar el orden. Existe una función Imprimir(documento) llamada por la persona que simula el uso de la impresora. Sólo se deben usar los procesos que representan a las Personas. 
b) Modifique la solución de (a) para el caso en que se deba respetar el orden de llegada. 
c) Modifique la solución de (a) para el caso en que se deba respetar estrictamente el orden dado por el identificador del proceso (la persona X no puede usar la impresora hasta que no haya terminado de usarla la persona X-1). 
d) Modifique la solución de (b) para el caso en que además hay un proceso Coordinador que le indica a cada persona que es su turno de usar la impresora. 
e) Modificar la solución (d) para el caso en que sean 5 impresoras. El coordinador le indica a la persona cuándo puede usar una impresora, y cual debe usar.**

a)
```
sem mutex = 1;

Process Persona[id: 0..P-1]::
	P(mutex);
	Imprimir(documento);
	V(mutex);
```

b)
```
Cola c;
sem mutex = 1;
sem[] turno = ([N] 0);
bool libre = true;

Process Persona[id: 0..N-1]::
	P(mutex);
	if (libre){
		libre = false;
		V(mutex);
	} 
	else{
		c.encolar(id);
		V(mutex);
		P(turno[id]);
	}
	Imprimir(documento);
	P(mutex)
	if (!cola.empty()){
		sig = c.desencolar()
		V(turnos[sig]);
	}
	else{
		libre = true;
	}
	V(mutex);
```

c)
```
sem turno[N] = ([N] 1, 0, 0, ...);

Process Persona[id: 0..N-1]::
	P(turno[id]);
	Imprimir(documento);
	if (id != N-1) V(turnos[id+1]);
```

d)
```
sem termine = 0;
sem cant = 0;
sem turno[N] = ([N] 0);
Cola c;
sem mutexC = 1;

Process Persona[id: 0..N-1]::
	P(mutexC);
	c.encolar(id);
	V(mutexC);
	V(cant);
	P(turno[id]);
	Imprimir(documento);
	V(termine);
	
Process Coordinador::
	int id;
	for i = 0 to N-1{
		P(cant);
		P(mutexC);
		id = c.desencolar();
		V(mutexC);
		V(turno[id]);
		P(termine);
	}
```

e)
```
Cola c;
Cola imp;    // Usar buffer circular
sem turno[N] = ([N] 0);
int impAsignada[N];
sem mutexC = 1;
sem mutexI = 1;
sem cant = 0;
sem cantI = 5;

Process Persona[id: 0..N-1]::
	int im;
	P(mutexC);
	c.encolar(id);
	V(mutexC);
	V(cant);
	P(turno[id]);
	im = impAsignada[id];
	Imprimir(documento, im);
	P(mutexI);
	imp.encolar(im);
	V(cantI);
	V(mutexI);
	
Process Coordinador::
	int id;
	int im;
	for i = 0 to N-1{
		P(cant);
		P(mutexC);
		id = c.desencolar();
		V(mutexC);
		P(cantI);
		P(mutexI);
		im = imp.desencolar();
		V(mutexI);
		impAsingada[id] = im;
		V(turno[id]);
	}
```

---
**7. Suponga que se tiene un curso con 50 alumnos. Cada alumno debe realizar una tarea y existen 10 enunciados posibles. Una vez que todos los alumnos eligieron su tarea, comienzan a realizarla. Cada vez que un alumno termina su tarea, le avisa al profesor y se queda esperando el puntaje del grupo (depende de todos aquellos que comparten el mismo enunciado). Cuando un grupo termina, el profesor les otorga un puntaje que representa el orden en que se terminó esa tarea de las 10 posibles.**
***Nota:** Para elegir la tarea, suponga que existe una función elegir que le asigna una tarea a un alumno (esta función asignará 10 tareas diferentes entre 50 alumnos, es decir, que 5 alumnos tendrán la tarea 1, otros 5 la tarea 2 y así sucesivamente para las 10 tareas).*

```
int cant = 0;
sem mutexI = 1;
sem mutexC = 1;
sem empezar = 0;
sem termine = 0;
int nota[10];
sem corregido[10] = ([10] 0);
Cola c;

Process Alumno[id: 0..49]::
	int tarea;
	int miNota;
	tarea = elegir();
	P(mutexI);
	cant++;
	if (cant == 50){
		for i = 0 to 49{
			V(empezar);
		}
	}
	V(mutexI);
	P(empezar);
	// Realizar tarea
	P(mutexC);
	c.encolar(tarea);
	V(mutexC);
	V(termine);
	P(corregido[tarea]);
	miNota = nota[tarea];
	
Process Profesor::
	int p = 10;
	int terminaron[10] = ([10] 0);
	for i = 0 to 49{
		P(termine);
		P(mutexC);
		tarea = c.desencolar();
		V(mutexC);
		terminaron[tarea]++;
		if (terminaron[tarea] == 5){
			nota[tarea] = p--;
			for j = 0 to 4
				V(corregido[tarea]);
		}
	}
```

---
**8. Una fábrica de piezas metálicas debe producir T piezas por día. Para eso, cuenta con E empleados que se ocupan de producir las piezas de a una por vez. La fábrica empieza a producir una vez que todos los empleados llegan. Mientras haya piezas por fabricar, los empleados tomarán una y la realizarán. Cada empleado puede tardar distinto tiempo en fabricar una pieza. Al finalizar el día, se debe conocer cuál es el empleado que más piezas fabricó. 
a) Implemente una solución asumiendo que T > E. 
b) Implemente una solución que contemple cualquier valor de T y E**

```
sem empezar = 0;
sem mutexC = 1;
int T;
int cant = 0;
sem mutexT = 1;
int ult = 0;
Piezas[] piezas;
sem mutexM = 1;
int max = -1;
int empleadoMax;

Process Empleado[id:0..E-1]::
	int actual;
	int cantPiezas = 0;
	P(mutexC);
	cant++;
	if (cant == E){
		for(int i = 0; i < E-1; i++){
			V(empezar);
		}
		V(mutexC);
	} else {
		V(mutexC);
		P(empezar);
	}
	
	P(mutexT);
	while (ult != T){
		int actual = ult++;
		V(mutexT);
		//Procesar Pieza
		cantPiezas++;
		P(mutexT);
	}
	V(mutexT);
	
	P(mutexM);
	if (cantPiezas > max){
		max = cantPiezas;
		empleadoMax = id;
	}
	V(mutexM);
```

---
**9. Resolver el funcionamiento en una fábrica de ventanas con 7 empleados (4 carpinteros, 1 vidriero y 2 armadores) que trabajan de la siguiente manera: 
• Los carpinteros continuamente hacen marcos (cada marco es armado por un único carpintero) y los dejan en un depósito con capacidad de almacenar 30 marcos. 
• El vidriero continuamente hace vidrios y los deja en otro depósito con capacidad para 50 vidrios. 
• Los armadores continuamente toman un marco y un vidrio (en ese orden) de los depósitos correspondientes y arman la ventana (cada ventana es armada por un único armador).**

```
sem espacioM = 30;
int ultm = 0;
int prim = 0;
sem MutexM = 1;
sem MutexAM = 1;
sem cantM = 0;
Marco[] marcos = ([30]);

sem espacioV = 50;
int ultv = 0;
int priv = 0;
sem cantV = 0;
sem mutexAV = 1;
Vidrio[] vidrios = ([50]);

Process Carpinteros[id:0..3]::
	while (true){
		// Hacer marco
		P(espacioM);
		P(MutexM);
		marcos[ultm] = marcoFabricado;  // Se podria hacer una cola?
		ultm = (ultm + 1) mod 30;
		V(mutexM);
		V(cantM);
	}
	
Process Vidriero::
	while (true){
		// Hacer vidrio
		P(espacioV);
		vidrios[ultv] = vidrio;   // Hace falta mutex?
		ultv = (ultv + 1) mod 50;
		V(cantV);
	}
	
Process Armador[id:0..1]::
	while (true){
		P(cantM);
		P(mutexAM);
		mact = marcos[prim];
		V(espacioM);
		prim = (prim + 1) mod 30;
		V(mutexAM)
		P(cantV);
		P(mutexAV);
		vact = vidrios[priv];
		V(espacioV);
		priv = (priv + 1) mod 50;
		V(mutexAV);
		// Armar ventana
	}
```

---
