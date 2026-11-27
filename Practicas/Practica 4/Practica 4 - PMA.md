**1. Suponga que N clientes llegan a la cola de un banco y que serán atendidos por sus empleados. Analice el problema y defina qué procesos, recursos y canales/comunicaciones serán necesarios/convenientes para resolverlo. Luego, resuelva considerando las siguientes situaciones:

**a. Existe un único empleado, el cual atiende por orden de llegada.**

**b. Ídem a) pero considerando que hay 2 empleados para atender, ¿qué debe**
**modificarse en la solución anterior?**

**c. Ídem b) pero considerando que, si no hay clientes para atender, los empleados realizan tareas administrativas durante 15 minutos. ¿Se puede resolver sin usar procesos adicionales? ¿Qué consecuencias implicaría?**

a)
```
chan cola(int, text);
chan termine[0..N-1](text);
Process Cliente[id: 0..N-1]
{
	text consulta, res;
	send cola(id, consulta);
	receive termine[id](res);
}

Process Empleado
{
	text consulta, res;
	int idC;
	while (true){
		receive cola(idc, consulta);
		res = atender(consulta);
		send termine[idc](res);
	}
}
```

b)
```
chan cola(int, text);
chan termine[0..N-1](text);
Process Cliente[id: 0..N-1]
{
	text consulta, res;
	send cola(id, consulta);
	receive termine[id](res);
}

Process Empleado[id:0..1]
{
	text consulta, res;
	int idC;
	while (true){
		receive cola(idc, consulta);
		res = atender(consulta);
		send termine[idc](res);
	}
}
```

c)
```
chan cola(int, text);
chan termine[0..N-1](text);
chan solicitud(int)
chan siguiente[0..1](int ,text)
Process Cliente[id: 0..N-1]
{
	text consulta, res;
	send cola(id, consulta);
	receive termine[id](res);
}

Process Coordinador
{
	int idE, idC;
	text consulta;
	while (true){
		receive solicitud(idE)
		if (empty(cola)){
			idC = -1;
			consulta = "";
		} else {
			receive cola(idC, consulta)
		}
		send siguiente[idE](idC, consulta);
	}
}

Process Empleado[id:0..1]
{
	text consulta, res;
	int idC;
	while (true){
		send solicitud(id)
		receive siguiente[id](idC, consulta)
		if (idC != -1){
			res = atender(consulta);
			send termine[idC](res);
		} else {
			delay (15*60);
		}
	}
}
```

---
**2. Se desea modelar el funcionamiento de un banco en el cual existen 5 cajas para realizar
pagos. Existen P clientes que desean hacer un pago. Para esto, cada uno selecciona la caja
donde hay menos personas esperando; una vez seleccionada, espera a ser atendido. En cada
caja, los clientes son atendidos por orden de llegada por los cajeros. Luego del pago, se les
entrega un comprobante. Nota: maximizar la concurrencia.**

```
chan cola(bool, int);
chan asignada[0..N-1](int);
chan pagos[0..4](int, text);
chan respuesta[N](text);
	
Process Cliente[id:0..N-1]
{
	text pago, comp;
	int idCaja;
	while (true){
		pago = generarPago();
		send cola(true, id);
		receive asignada[id](idCaja);
		send pagos[idCaja] (id, pago);
		receive respuesta[id](comp);
	}
} 

Process Coordinador
{
	int tipo; bool operacion;
	int id, min, i;
    int cant[5] = ([5] 0);
	while(true){
		receive cola(operacion, id);
		if (operacion){
			min = 0;
			for i = 1 to 4 do{
				if (cant[i] < cant[min]) min = i;
			}
			cant[min]++;
			send asignada[id](min);
		} else {
			cant[id]--;
		}
	}
}

Process Caja[id:0..4]
{
	text pago, comp;
	int idCliente;
	while (true){
		receive pagos[id](idCliente, pago);
		comp = procesarPago(pago);
		send respuesta[idCliente](comp);
		send cola(false, id);
	}
}
```

---
**3. Se debe modelar el funcionamiento de una casa de comida rápida, en la cual trabajan 2
cocineros y 3 vendedores, y que debe atender a C clientes. El modelado debe considerar
que:

- **Cada cliente realiza un pedido y luego espera a que se lo entreguen.**

- **Los pedidos que hacen los clientes son tomados por cualquiera de los vendedores y se lo pasan a los cocineros para que realicen el plato. Cuando no hay pedidos para atender, los vendedores aprovechan para reponer un pack de bebidas de la heladera (tardan entre 1 y 3 minutos para hacer esto).**

- **Repetidamente cada cocinero toma un pedido pendiente dejado por los vendedores, lo cocina y se lo entrega directamente al cliente correspondiente.**

**Nota: maximizar la concurrencia.**

```
chan pedidos(int, text);
chan respuesta[0..C-1](text);
chan solicitud(int);
chan procesados[0..2](int, text);
chan cocina(int, text);

Process Cliente[id:0..C-1]{
	text pedido, devolucion;
	pedido = generarPedido();
	send pedidos(id, pedido);
	receive respuesta[id](devolucion);
}

Process Coordinador{
	int idV, idC; text p;
	while (true){
		receive solicitud(idV);
		if (empty(pedidos)){
			p = "";
			idC = -1;
		} else {
			receive pedidos(idC, p);
		}
		send procesados[idV](idC, p);
	}
}

Process Vendedor[id:0..2]{
	int idC; text pedido;
	while (true){
		send solicitud(id);
		receive procesados[id](idC, pedido);
		if (idC == -1){
			delay(random(60, 180)); // reponer pack de bebidas (1 a 3 min)
		} else {
			send cocina(idC, pedido);
		}
	}
}

Process Cocinero[id:0..1]{
	int idC;
	text pedido, devolucion;
	while (true){
		receive cocina(idC, pedido);
		devolucion = procesarPedido(pedido);
		send respuesta[idC](devolucion);
	}
}
```

---
**4. Simular la atención en un locutorio con 10 cabinas telefónicas, el cual tiene un empleado que se encarga de atender a N clientes. Al llegar, cada cliente espera hasta que el empleado le indique a qué cabina ir, la usa y luego se dirige al empleado para pagarle. El empleado atiende a los clientes en el orden en que hacen los pedidos. A cada cliente se le entrega un ticket factura por la operación.

**a) Implemente una solución para el problema descrito.**

**b) Modifique la solución implementada para que el empleado dé prioridad a los que terminaron de usar la cabina sobre los que están esperando para usarla.**

**Nota: maximizar la concurrencia; suponga que hay una función Cobrar() llamada por el**
**empleado que simula que el empleado le cobra al cliente.****

a)
```
chan peticion(int, int);
chan cabinaAsignada[N](int);
chan tickets[N](text);

Process Cliente[id:0..N-1]{
	int cabina; text ticket;
	send peticion(id, -1);
	receive cabinaAsignada[id](cabina);
	// usar cabina
	send peticion(id, cabina);
	receive tickets[id](ticket);
}

Process Empleado{
	int aux; int c; int idC; int i;
	text ticket;
	Cola clientesEsperando;
	Cola cabinasLibres;  // inicializado con cada cabina libre
	while (true){
		receive peticion(idC, c);
		if (c == -1){
			if (not empty(cabinasLibres)){
				pop(cabinasLibres, c);
				send cabinaAsignada[idC](c);
			} else {
				push(clientesEsperando, idC);
			}
		} else {
			ticket = Cobrar();
			send tickets[idC](ticket);
			if (not empty(clientesEsperando)){
				pop(clientesEsperando, idC);
				send cabinaAsignada[idC](c);
			} else {
				push(cabinasLibres, c);
			}
		}
	}
}
```

b) Solo le agrego que para procesar una entrada no tiene que haber salidas
```
chan entradas(int);
chan termine(int, int);
chan aviso(int);
chan cabinaAsignada[N](int);
chan tickets[N](text);

Process Cliente[id:0..N-1]{
	int cabina; text ticket;
	send entradas(id);
	send aviso(1);
	receive cabinaAsignada[id](cabina);
	// usar cabina
	send termine(id, cabina);
	send aviso(1);
	receive tickets[id](ticket);
}

Process Empleado{
	int aux; int c; int idC; int i;
	text ticket;
	Cola clientesEsperando;
	Cola cabinasLibres;   // inicializado con cada cabina libre
	while (true){
		receive aviso(aux);
		if ((not empty(entradas)) and (empty(termine))) ->
			receive entradas(idC);
			if (not empty(cabinasLibres)){
				pop(cabinasLibres, c);
				send cabinaAsignada[idC](c);
			} else {
				push(clientesEsperando, idC);
			}
		□ (not empty(termine)) ->
			receive termine(idC, c);
			ticket = Cobrar();
			send tickets[idC](ticket);
			if (not empty(clientesEsperando)){
				pop(clientesEsperando, idC);
				send cabinaAsignada[idC](c);
			} else {
				push(cabinasLibres, c);
			}
		fi
	}
}
```

---
**5. Resolver la administración de 3 impresoras de una oficina. Las impresoras son usadas por N administrativos, los cuales están continuamente trabajando y cada tanto envían documentos a imprimir. Cada impresora, cuando está libre, toma un documento y lo imprime, de acuerdo con el orden de llegada.

**a) Implemente una solución para el problema descrito.**

**b) Modifique la solución implementada para que considere la presencia de un director de oficina que también usa las impresoras, el cual tiene prioridad sobre los administrativos.**

**c) Modifique la solución (a) considerando que cada administrativo imprime 10 trabajos y que todos los procesos deben terminar su ejecución.**

**d) Modifique la solución (b) considerando que tanto el director como cada administrativo imprimen 10 trabajos y que todos los procesos deben terminar su ejecución.**

**e) Si la solución al ítem d) implica realizar Busy Waiting, modifíquela para evitarlo.**

**Nota: ni los administrativos ni el director deben esperar a que se imprima el documento.**

a)
```
chan colaImpresion(text);

Process Administrativo[id:0..N-1]{
	text doc;
	while (true){
		doc = buscarDocumento();
		send colaImpresion(doc);
	}
}

Process Impresora[id:0..2]{
	text doc;
	while (true){
		receive colaImpresion(doc);
		imprimir(doc);
	}
}
```

b)
```
chan aviso(int);
chan colaDirector(text);
chan colaAdmin(text);

Process Impresora[id:0..N-1]{
	text doc; int aux;
	while (true){
		send quieroImprimir(id);
		receive asignado[id](doc)
		imprimir(doc)
	}
}

Process Coordinador{
	text doc; int imp; int aux;
	while (true){
		receive quieroImprimir(imp);
		receive aviso(aux);
		if (not empty(colaDirector)){
			receive colaDirector(doc);
		}
		else {
			receive colaAdmin(doc)
		}
		send asignado[imp](doc);
	}
}

Process Administrativo[id:0..N-1]{
	text doc;
	while (true){
		doc = generarDocumento();
		send colaAdmin(doc);
		send aviso(1);
	}
}

Process Director{
	text doc;
	while (true){
		doc = generarDocumento();
		send colaDirector(doc);
		send aviso(1);
	}
}
```

c)
```
chan colaImpresion(text);
chan aviso(int)

Process Administrativo[id:0..N-1]{
	text doc;
	while (true){
		doc = buscarDocumento();
		send colaImpresion(doc);
	}
	send aviso(1)
}

Process terminador{
	int aux;
	for i := 0 to N-1 do{
		receive aviso(aux);
	}
	for i := 0 to 2 do{
		send colaImpresion("FIN");
	}
}

Process Impresora[id:0..2]{
	text doc;
	receive colaImpresion(doc);
	while (doc != "FIN"){
		imprimir(doc);
		receive pedido(doc);
	}
}
```

d)
```
chan aviso(int);
chan colaDirector(text);
chan colaAdmin(text);
chan quieroImprimir(int);
chan asignado[3](text);

Process Impresora[id:0..2]{
	text doc;
	
	send quieroImprimir(id);
	receive asignado[id](doc);
	while (doc != "FIN"){
		imprimir(doc);
		send quieroImprimir(id);
		receive asignado[id](doc);
	}
}

Process Coordinador{
	text doc; int imp; int aux;
	for i := 1 to (N+1)*10 do{        // N admin y el direc
		receive quieroImprimir(imp);
		receive aviso(aux);
		if (not empty(colaDirector)){
			receive colaDirector(doc);
		}
		else {
			receive colaAdmin(doc);
		}
		send asignado[imp](doc);
	}
	for i := 0 to 2 do{
		receive quieroImprimir(imp); 
		send asignado[imp]("FIN"); 
	}
}

Process Administrativo[id:0..N-1]{
	text doc;
	for i := 1 to 10 do{
		doc = generarDocumento();
		send colaAdmin(doc);
		send aviso(1);
	}
}

Process Director{
	text doc;
	for i := 1 to 10 do{
		doc = generarDocumento();
		send colaDirector(doc);
		send aviso(1);
	}
}
```

e)
No se produce busy waiting