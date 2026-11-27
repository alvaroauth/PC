# Primera Fecha 7-10-24

> **1.** Se debe simular el uso de un sistema virtual de venta de entradas para un evento musical. El sistema cuenta con C cajeros virtuales que atienden indefinidamente. Sin embargo, como la venta de entradas comienza a una hora determinada, sólo atienden a partir del aviso de un Timer. Una vez que reciben dicho aviso, los cajeros atienden de acuerdo con el orden de llegada de los compradores. La atención consiste en recibir la solicitud del comprador (datos para el pago) y responderle si pudo comprar (o no) junto al comprobante de la operación. Para este evento se cuenta con E entradas y N compradores, donde cada comprador puede solicitar a lo sumo una entrada. Resuelva usando **SEMÁFOROS**.

>**2.** Existen N personas que desean acceder a un mirador al borde del lago Nahuel Huapi en Bariloche. Como el mirador es angosto, sólo puede ser usado por una persona a la vez. Resuelva con **MONITORES** los dos casos siguientes:
   **a.** El acceso al mirador es por orden de llegada
> **b.** El acceso al mirador es por orden de llegada, pero dando prioridad a los mayores de 60 años.

1)
```
sem barrera = 0;
cantEntradas = E;
sem mutexEnt = 1;
Cola c;
sem mutexC = 1;
sem esperando = 0;
text comprobantes[N];
bool pudo[N]
sem listo[N] = ([N] 0);

Process Timer{
	for i := 1 to C do{
		V(barrera);
	}
}

Process Cajero[id:0..C-1]{
	text datos = ...; bool ok; text comp;
	P(barrera);
	while(true){
		P(esperando);
		P(mutexC);
		pop(c, idC, datos);
		V(mutexC);
		P(mutexEnt);
		if (cantEntradas > 0){
			cantEntradas--;
			ok = true;
		} else {
			ok = false;
		}
		V(mutexEnt)
		pudo[idC] = ok;
		if (ok){
			comp = generarComprobante(datos);
			comprobante[idC] = comp;
		}
		V(listo[idC]);
	}
}

Process Cliente[id:0..N-1]{
	text datos = ...; bool pude; text com;
	P(mutexC);
	push(c, id, datos);
	V(mutexC);
	V(esperando);
	P(listo[id]);
	pude = pudo[id];
	if (pude) com = comprobante[id];
}
```

2)a)
```
Monitor Mirador{
	bool libre = true;
	int esperando = 0;
	cond espera;
	
	procedure entrar(){
		if (libre) libre = false;
		else{
			esperando++;
			wait(espera);
		}
	}
	
	procedure salir(){
		if (esperando == 0) libre = true;
		else{
			esperando--;
			signal(espera);
		}
	}
}

Process Persona[id:0..N-1]{
	Mirador.entrar();
	// Usar el mirador
	Mirador.salir(); 
}
```

2)b)
```
Monitor Mirador{
	bool libre = true;
	int esperando60 = 0;
	int esperandoNormal = 0;
	cond esperaMayor;
	cond esperaNormal;
	
	procedure entrar(edad: in int){
		if (libre) libre = false;
		else{
			if (edad >= 60){
				esperando60++;
				wait(esperaMayor);
			} else {
				esperandoNormal++;
				wait(esperaormal);
			}
		}
	}
	
	procedure salir(){
		if (esperando60 > 0){
			esperando60--;
			signal(esperaMayor);
		} else if (esperandoNormal > 0) {
			esperandoNormal--;
			signal(esperaNormal);
		} else {
			libre = true;
		}
	}
}

Process Persona[id:0..N-1]{
	int edad = ...;
	Mirador.entrar(edad);
	// Usar el mirador
	Mirador.salir(); 
}
```
