# Programación Concurrente – Segunda Fecha – 25/11/2024

> 1. Resolver con SEMÁFOROS el siguiente problema. La Clave Única de Identificación Tributaria (CUIT) es una clave que se utiliza en el sistema tributario de la República Argentina para poder identificar correctamente a las personas físicas o jurídicas. Consta de un total de once (11) cifras numéricas, siendo la última un dígito verificador (del 0 al 9). Una empresa cuenta con una lista de CUITs que debe procesar, debiendo informar la cantidad de CUITs por dígito verificador. Para ello, dispone de un software que emplea 5 workers, los cuales trabajan colaborativamente procesando de a una CUIT por vez cada uno. Al finalizar el procesamiento, el último worker en terminar debe informar los resultados del procesamiento.
>
> Notas: la función `obtenerDV(CUIT)` retorna el dígito verificador para la CUIT recibida como entrada. La lista de CUITs se almacena como una cola global y la solución debe maximizar la concurrencia.

> 2. Resolver con MONITORES la siguiente situación. En un negocio hay UN empleado que diseña tarjetas digitales. El empleado debe atender los pedidos de C clientes, de acuerdo con el orden en que se hacen los pedidos. El cliente envía las indicaciones, y el empleado en base a eso diseña la tarjeta y se la envía al cliente.
>
> Notas: maximizar la concurrencia; existe una función `HacerTarjeta(indicaciones)` que simula el armado de la tarjeta por parte del empleado; todos los procesos deben terminar su ejecución.

1)
```
sem mutex = 1;
Cola c;   // CUITs
int total[10] = ([10]) 0);
sem mutexT[10] = ([10] 1);
int terminaron = 0;
sem mutexTT = 1;

Process Worker[id:0..4]{
	int cant[10] = ([10]) 0)
	int act; int dv;
	
	P(mutex);
	while(!c.empty()){
		pop(c, act);
		V(Mutex);
		dv = obtenerDV(act);
		cant[dv]++;
		P(mutex);
	}
	V(mutex);
	
	for i := o to 9 do{
		P(mutexT[i]);
		total[i] += cant[i];
		V(mutexT[i]);
	}
	P(mutexTT);
	terminaron++;
	if (terminaron == 5){
		for i := 0 to 9 do Informar(total[i]);
	}
	V(mutexTT)
}
```

2)
```
Monitor Negocio{
	cond espera;
	Cola c;
	cond hayGente;
	Tarjeta tar[C];
	
	procedure llegar(id: in int; indi: in text; tarjeta: out Tarjeta){
		push(c, id, indi);
		signal(hayGente);
		wait(espera);
		tarjeta = tar[id];
	}
	
	procedure atenderCliente(id in int; indi: out text){
		if (empty(c)) wait(hayGente);
		pop(c, id, indi);
	}
	
	procedure resolverPedido(id: in int; t: in Tarjeta){
		tar[id] = t;
		signal(espera);
	}
}

Process Cliente[id:0..C-1]{
	text indi = ...; Tarjeta t;
	Negocio.llegar(id, indi, t);
}

Process Empleado{
	int act; text indi; Tarjeta t;
	for i := 1 to C do{
		Negocio.atenderCliente(act, indi);
		t = HacerTarjeta(indicaciones);
		Negocio.resolverPedido(act, t);
	}
}
```

```
// VERSION 2

Monitor Fila{
	Cola c;
	cond turno[C];
	cond hayGente;
	
	procedure llegar(id: in int; indi: in text){
		push(c, id, indi);
		signal(hayGente);
	}
	
	procedure atender(id: out int; indi: out text){
		if (empty(c)) wait(hayGente);
		pop(c, id, indi);
	}
}

Monitor Negocio(){
	cond espera;
	Tarjeta tar[C];
	bool terminado[C] = ([C] false);
	
	procedure esperarTarjeta(id: in int; t: out Tarjeta){
		if (!terminado[id]) wait(espera[id]);
		t = tar[id];
	}
	
	proceudre entregarTarjeta(id: in int; t: in Tarjeta){
		terminado[id] = true;
		tar[id] = t;
		signal(espera[id]);
	}
}
```