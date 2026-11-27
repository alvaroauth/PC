**1) Resolver los problemas siguientes: 
a) En una estación de trenes, asisten P personas que deben realizar una carga de su tarjeta SUBE en la terminal disponible. La terminal es utilizada en forma exclusiva por cada persona de acuerdo con el orden de llegada. Implemente una solución utilizando únicamente procesos Persona. Nota: la función UsarTerminal() le permite cargar la SUBE en la terminal disponible. 
b) Resuelva el mismo problema anterior pero ahora considerando que hay T terminales disponibles. Las personas realizan una única fila y la carga la realizan en la primera terminal que se libera. Recuerde que sólo debe emplear procesos Persona. 
Nota: la función UsarTerminal(t) le permite cargar la SUBE en la terminal t.**

a)
```
sem mutex = 1;
bool libre = true;
sem turno[N] = ([N] 0);
Cola c;

Process Persona[id:0..N]::
	int sig;
	P(mutex);
	if (libre == true){
		libre = false;
		V(mutex);
	} else {
		c.encolar(id);
		V(mutex);
		P(turno[id]);
	}
	UsarTerminal();
	P(mutexC);
	if (c.empty()) libre = true;
	else{
		sig = c.desencolar();
		V(turno[sig]);
	}
```

b)
```
sem mutexT = 1;
sem mutexC = 1;
sem turno[N] = ([N] 0);
Cola c;
Cola tDisponibles; // Todas las terminales
Terminal asignada[N];

Process Persona[id:0..id]::
	Terminal tt;
	int sig;
	P(mutexT);
	
	if (!tDisponibles.empty()){
		pop(tDisponibles, tt);
		V(mutexT);
	} else {
		V(mutexT);
		P(mutexC);
		push(c, id);
		V(mutexC);
		P(turno[id]);
		tt = asignada[id];
	}
	
	UsarTerminal(tt);
	
	P(mutexC);
	if (c.empty()){
		push(tDisponibles, tt);
		V(mutexC);
	} else {
		pop(c, sig);
		V(mutexC);
		asignada[sig] = tt;
		V(turno[sig]);
	}
```

---
**2) Implemente una solución para el siguiente problema. Un sistema debe validar un conjunto de 10000 transacciones que se encuentran disponibles en una estructura de datos. Para ello, el sistema dispone de 7 workers, los cuales trabajan colaborativamente validando de a 1 transacción por vez cada uno. Cada validación puede tomar un tiempo diferente y para realizarla los workers disponen de la función Validar(t), la cual retorna como resultado un número entero entre 0 al 9. Al finalizar el procesamiento, el último worker en terminar debe informar la cantidad de transacciones por cada resultado de la función de validación. Nota: maximizar la concurrencia.**

```
Transaccion tran[10000]; // Vector de transacciones
int sig = 0;
sem mutexS = 1;
sem mutexT = 1;
int terminaron = 0;
sem libre[10] = ([10] 1);
int cantidad[10] = ([10] 0);

Process Empleado[id:0..6]::
	int act;
	int res;
	Transaccion t;
	P(mutexS);
	while(sig < 10000){
		act = sig;
		sig++;
		V(mutexS);
		t = tran[act];
		res = Validar(t);
		P(libre[res]);
		cantidad[res]++;
		V(libre[res]);
		P(mutexS)
	}
	V(mutexS);
	P(mutexT);
	terminaron++;
	if (terminaron == 7){
		for i := 0 to 9 do
			Informar(cantidad[i]);
	}
	V(mutexT);
```

---
**3) Implemente una solución para el siguiente problema. Se debe simular el uso de una máquina expendedora de gaseosas con capacidad para 100 latas por parte de U usuarios. Además, existe un repositor encargado de reponer las latas de la máquina. Los usuarios usan la máquina según el orden de llegada. Cuando les toca usarla, sacan una lata y luego se retiran. En el caso de que la máquina se quede sin latas, entonces le debe avisar al repositor para que cargue nuevamente la máquina en forma completa. Luego de la recarga, saca una botella y se retira.
Nota: maximizar la concurrencia; mientras se reponen las latas se debe permitir que otros usuarios puedan agregarse a la fila**

```
Lata buffer[100];
int ult = 0;
int cant = 0;
sem mutexM = 1;
sem necesito = 0;
sem repuse = 0;
Cola c;
sem turno[U] = ([U] 0);
sem mutexC = 1;
bool libre = true;

Process Usuario[id:0..U-1]::
	Lata l;
	int sig;
	P(mutexC);
	if (libre == true){
		libre = false;
		V(mutexC);
	} else {
		push(c, id);
		V(mutexC);
		P(turno[id]);
	}
	if (cant == 0){
		V(necesito);
		P(repuse);
		l = buffer[ult];
		ult++;
		cant--;
	} else {
		l = buffer[ult];
		ult++;
		cant--;
	}
	P(mutexC);
	if (c.empty()){
		libre = true;
	} else {
		pop(c, sig);
		V(turno[sig]);
	}
	V(mutexC);
	
Process Repositor::
	while (true){
		P(necesito);
		cant = 100;
		ult = 0;
		V(repuse);
	}
```